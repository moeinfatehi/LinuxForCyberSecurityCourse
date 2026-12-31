#### Filesystem and Data Encryption

Three tasks: encrypt a partition with LUKS, encrypt swap, and write a script that compresses and
encrypts a backup directory with `gpg`. All three are about the same threat — **data at rest in the
hands of someone who has the disk** — and the distinctions between them are about *when* the key is
available and *who* holds it.

That framing is worth getting straight before any commands, because it determines what each measure
actually buys you:

- **Full-disk or partition encryption protects a powered-off machine.** A stolen laptop, a decommissioned
  server that went to the recycler with its drives in it, a disk pulled from a rack, a cloud volume
  snapshot restored by someone who should not have it. It does **nothing** against an attacker who has a
  shell on the running system, because the running system has the key in memory and the filesystem
  mounted. People regularly over-claim here.
- **Encrypted swap closes the hole that partition encryption leaves if only `/home` is encrypted.** Swap
  is where the kernel writes pages of memory it needs to evict, and those pages contain whatever your
  processes were holding — decryption keys, passphrases, private keys, the plaintext of the document you
  were editing.
- **Encrypted backups protect data that is deliberately leaving the machine.** This is the one that is
  actually exercised most often, because backups go to other people's storage by design.

Worked through on Ubuntu 26.04 LTS ("Resolute Raccoon").

---

### What this machine actually looks like

I checked before writing anything, because the right answer for swap depends on it:

```bash
lsblk -o NAME,FSTYPE,SIZE,MOUNTPOINT
swapon --show
cat /etc/fstab
```

The result: root is a plain `ext4` filesystem directly on an NVMe partition — **no LUKS anywhere**, no
`crypt` device in `lsblk`. Swap is an 8 GiB **swap file** at `/swap.img`, which is the Ubuntu installer's
default, with this line in `/etc/fstab`:

```
/swap.img	none	swap	sw	0	0
```

So on this host: swap is not encrypted, and because the root filesystem it sits on is not encrypted
either, nothing is protecting it. That is the honest starting point and it changes the advice for task 2
substantially, as I set out below.

`cryptsetup` is also not installed here (`cryptsetup`, `cryptsetup-bin` and `cryptsetup-initramfs` all
report `Installed: (none)`), so **everything in task 1 is reasoned from documentation and from the
`cryptsetup(8)`/`crypttab(5)` references, not executed.** I was asked to keep this read-only and not to
run `cryptsetup` against a real device, and I have not. `systemd-cryptenroll` *is* present at
`/usr/bin/systemd-cryptenroll` and I read its option list directly.

---

### Task 1 — Encrypt a partition with LUKS

#### Practice on a file, not on a disk

Before I give the real recipe: the way to learn this without destroying anything is a loopback file.
`cryptsetup luksFormat` is an irreversible operation that overwrites the start of whatever you point it
at, and the classic way to lose a weekend is to type `/dev/sda` when you meant `/dev/sdb1`. A file
behaves identically from `cryptsetup`'s point of view:

```bash
# A 512 MiB sparse file standing in for a disk.
fallocate -l 512M ~/luks-lab.img
sudo losetup --find --show ~/luks-lab.img      # prints e.g. /dev/loop20
# ... do the whole exercise against that loop device ...
sudo losetup -d /dev/loop20 && rm ~/luks-lab.img
```

Do the exercise there first, every time, until the commands are muscle memory. I did not run even this
on the machine I was working on, because `cryptsetup` is not installed and I was asked not to install it.

#### Formatting

```bash
sudo apt-get install cryptsetup

# Confirm you have the right device. Twice. luksFormat is destructive and there
# is no undo.
lsblk -o NAME,SIZE,TYPE,MOUNTPOINT,FSTYPE
sudo wipefs -n /dev/sdX1          # -n: show what signatures are there, change nothing

sudo cryptsetup luksFormat --type luks2 /dev/sdX1
```

`--type luks2` is the important flag. LUKS2 is the default in current `cryptsetup`, but naming it is
worth the keystrokes because the difference is real: LUKS2 stores metadata in JSON with a redundant
secondary copy (a corrupted header is recoverable), supports Argon2id as the key-derivation function
instead of PBKDF2, and supports token/plugin unlocking, which is what `systemd-cryptenroll` uses for TPM
and FIDO2.

Argon2id is the substantive security upgrade. PBKDF2 is cheap to attack with a GPU farm because it needs
almost no memory; Argon2id is memory-hard by design, so an attacker's hardware advantage over your CPU
shrinks by orders of magnitude. Against a passphrase of human-chosen entropy — which is every real
passphrase — that difference is the whole defense. Check what you got:

```bash
sudo cryptsetup luksDump /dev/sdX1
```

Look for `PBKDF: argon2id`, the `Memory:` and `Iterations:` costs, and `cipher: aes-xts-plain64` with
`Key: 512 bits`. The 512 bits there is not AES-512 — XTS splits its key in half and uses the two halves
for two different purposes, so a 512-bit XTS key is AES-256. This confuses people constantly.

#### Opening, formatting, mounting

```bash
sudo cryptsetup open /dev/sdX1 securedata
#   -> creates /dev/mapper/securedata

sudo mkfs.ext4 -L securedata /dev/mapper/securedata

sudo mkdir -p /srv/secure
sudo mount -o nodev,nosuid /dev/mapper/securedata /srv/secure
```

`cryptsetup open` is the current spelling; `luksOpen` (as in the lecture) still works as a legacy alias.
Similarly `close` supersedes `luksClose`.

`nodev,nosuid` on the mount is not about encryption, it is about what a data volume should be allowed to
contain. If this volume only holds data, nothing on it should be able to become a device node or a
setuid binary, so say so. Add `noexec` too if nothing on the volume is ever executed — but check first,
because `noexec` on a volume holding scripts or application code is a confusing outage later.

#### Unlocking at boot: `/etc/crypttab` and `/etc/fstab`

```bash
# Always reference the device by UUID, never by /dev/sdX.
sudo blkid /dev/sdX1          # -> UUID="11111111-2222-3333-4444-555555555555"
```

```
# /etc/crypttab
# <name>      <device>                                        <key file>            <options>
securedata    UUID=11111111-2222-3333-4444-555555555555        /etc/luks-keys/securedata.key   luks,discard
```

```
# /etc/fstab
/dev/mapper/securedata   /srv/secure   ext4   defaults,nodev,nosuid   0  2
```

The UUID point deserves emphasis, because `/dev/sdX` naming is not stable. Kernel device names are
assigned in discovery order; add a disk, change a controller, move the volume to another machine, or just
boot on a day when the SATA probe completes in a different order, and `/dev/sdb1` is now `/dev/sdc1`.
If `crypttab` names `/dev/sdb1`, the machine will at best fail to unlock and drop to an emergency shell,
and at worst — if some *other* device is now at that name — you have pointed a destructive operation at
the wrong disk. `UUID=` follows the data.

A keyfile avoids typing a passphrase on every boot for a secondary data volume. It has to be treated as
the secret it is:

```bash
sudo install -d -m 0700 /etc/luks-keys
sudo dd if=/dev/urandom of=/etc/luks-keys/securedata.key bs=512 count=1
sudo chmod 0400 /etc/luks-keys/securedata.key
sudo cryptsetup luksAddKey /dev/sdX1 /etc/luks-keys/securedata.key
```

Be clear-eyed about what this is: if the keyfile lives on the unencrypted root filesystem, anyone who
can read the root filesystem can unlock the data volume, and stealing the whole machine gets both. It is
genuinely useful when the *root* filesystem is itself LUKS-encrypted and you type one passphrase at boot
to unlock it, after which the keyfile inside it unlocks the data volumes. It is security theater if root
is plaintext. Know which situation you are in.

Also note `discard` in the options: it passes TRIM through to the SSD, which is good for performance and
drive longevity, but it leaks the *pattern of which blocks are in use* to anyone inspecting the raw
device. That is a real, if modest, information leak about how full the volume is and where data sits.
Leave it off if that matters; the `cryptsetup` man page is explicit about the trade-off.

#### Key management, and the mistake that loses the data

```bash
sudo cryptsetup luksAddKey /dev/sdX1              # add a second passphrase
sudo cryptsetup luksChangeKey /dev/sdX1 -S 0      # change the one in slot 0
sudo cryptsetup luksKillSlot /dev/sdX1 1          # revoke slot 1
sudo cryptsetup luksDump /dev/sdX1                # see which slots are in use
```

And the one command most people skip until the day they need it:

```bash
sudo cryptsetup luksHeaderBackup /dev/sdX1 --header-backup-file /secure/offline/sdX1-luks-header.img
```

The LUKS header holds the key slots, which hold the master key encrypted under each passphrase. The
master key itself exists nowhere else. **Corrupt or overwrite the header and the data is gone** — not
"hard to recover", gone, in the same sense that encrypted data with a destroyed key is gone. A stray
`dd`, a bootloader installer writing to the wrong device, a partition table rewrite: a few kilobytes at
the start of the device and everything behind it is noise. Back the header up, store the backup
somewhere else, and remember it is equivalent to the volume's keys — anyone with the header backup *and*
any one of its passphrases can open the volume even after you have revoked that passphrase on the live
device.

Always add a second key slot before you need it. A single passphrase and a single point of human memory
is not a plan.

#### Unlocking with a TPM, and its limits

`systemd-cryptenroll` can bind the volume to the machine's TPM so it unlocks without a typed passphrase:

```bash
sudo systemd-cryptenroll --tpm2-device=auto --tpm2-pcrs=7+11 /dev/sdX1
sudo systemd-cryptenroll --recovery-key /dev/sdX1          # print and store OFFLINE
```

I confirmed `--tpm2-device`, `--recovery-key`, `--fido2-device`, `--password` and `--wipe-slot` are all
in `systemd-cryptenroll --help` on this machine (systemd 259).

What it protects against and what it does not: TPM unlocking defends the *disk* — pull the drive and put
it in another machine and it will not open. It does not defend the *machine*. If the box boots to a login
prompt without human input, then anyone who can power it on has an unlocked disk, and an attacker with
physical access and patience is in the "evil maid" business. That is what the PCR policy is for: binding
to PCR 7 (Secure Boot state) and PCR 11 (the kernel and initrd measurements) means a tampered boot chain
produces different measurements and the TPM refuses to release the key. Add `--tpm2-with-pin=yes` if you
want a PIN as well, which gets you two factors.

Always enroll a recovery key before you rely on TPM unlocking. A firmware update changes PCR values, the
measurements no longer match, and the TPM correctly refuses — which is the system working as designed and
is also, without a recovery key, an unbootable machine.

---

### Task 2 — Encrypted swap

#### First, check whether you already have it

The modern answer is usually "you already do, and you should not add a second mechanism."

```bash
swapon --show
lsblk -o NAME,FSTYPE,SIZE,MOUNTPOINT,TYPE
```

If the output of `lsblk` shows your root filesystem sitting on a `crypt` device — which is what the
Ubuntu installer's "Encrypt the new Ubuntu installation for security" option produces — then the
swapfile at `/swap.img` is a file *inside* that encrypted filesystem, and it is already encrypted with
the same master key. There is nothing to do, and layering a second encryption on top would cost CPU for
no gain.

On the machine I checked, that is not the case: root is plain `ext4` and `/swap.img` is 8 GiB of
unencrypted swap on it. So the exposure is real here — anyone with this disk can read pages that were
evicted from memory.

#### The important caveat nobody mentions: a swap *file* cannot use the random-key recipe

The `crypttab` recipe below operates on a **block device**. It reformats that device as swap on every
boot. You cannot point it at `/swap.img`, because `/swap.img` is a file inside a filesystem that is not
mounted yet at the time `crypttab` is processed. People try, and it fails confusingly.

So for a swapfile there are exactly two honest options:

1. **Encrypt the filesystem the swapfile lives on.** This is the right answer and the one Ubuntu's own
   installer implements. On an existing unencrypted install it means a reinstall or a full-disk
   migration — there is no supported in-place conversion of a mounted root to LUKS.
2. **Replace the swapfile with a swap partition** and use the recipe below.

#### The standalone recipe, for a swap partition

```bash
# Identify the partition. Get this wrong and you destroy a filesystem.
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT
ls -l /dev/disk/by-partuuid/

sudo swapoff -a
```

```
# /etc/crypttab
# <name>     <device>                                                 <key file>      <options>
cryptswap    /dev/disk/by-partuuid/aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee   /dev/urandom    swap,cipher=aes-xts-plain64,size=512,hash=sha512,discard
```

```
# /etc/fstab
/dev/mapper/cryptswap   none   swap   sw   0  0
```

```bash
sudo systemctl daemon-reload
sudo swapon -a
swapon --show      # should now show /dev/mapper/cryptswap
```

Point by point, because every field here is load-bearing:

- **`/dev/urandom` as the key file** means a fresh random key is generated at every boot and is never
  written down anywhere. `crypttab(5)` documents this directly: *"For swap encryption, `/dev/urandom`
  may be used as key file, resulting in a randomized key."* The key exists only in kernel memory, so when
  the machine powers off, the swap contents become unrecoverable noise. For swap — which has no value
  across a reboot — that is exactly right, and it is strictly better than a LUKS passphrase, because
  there is no key to steal, guess, or compel.
- **`swap` option.** `crypttab(5)` says this *"will be used as a swap device, and will be formatted
  accordingly"*, that it *"implies `plain`"* (no LUKS header — there is nothing to store, since the key
  is random), and — the warning worth tattooing on your wrist — that *"using the `swap` option will
  destroy the contents of the named partition during every boot"*, so *"make sure the underlying block
  device is specified correctly."* Name the wrong device here and you reformat it, silently, on every
  boot.
- **`by-partuuid`, not `by-uuid`.** This is the trap that catches people who do everything else right.
  Because the `swap` option reformats the device at every boot, the *filesystem* UUID — which
  `by-uuid` indexes — is regenerated each time and therefore changes. A `crypttab` line referencing
  `UUID=` will work exactly once and then fail to find its device. `by-partuuid` (from the partition
  table) and `by-id` (from the hardware) are stable across reformatting. Use one of those.
- **`size=512` with `aes-xts-plain64`.** As with LUKS, XTS consumes two keys, so 512 bits of key material
  is AES-256. The lecture's `size=256` gives you AES-128, which is fine but is probably not what the
  reader thinks it is asking for.
- **`hash=sha512`** is ignored in the random-key case (there is no passphrase to hash) but is harmless,
  and is required if you ever switch the key source.

#### The caveat that actually bites: hibernation stops working

A random key per boot means there is, by construction, nothing that can decrypt the previous boot's swap.
Hibernation works by writing a memory image to swap and reading it back on the *next* boot. Those two
requirements are mutually exclusive. With random-key swap, hibernation does not merely degrade — it
cannot work, and `resume` will fail to find a valid image.

For a server that is the correct trade (servers do not hibernate, and the security property is strictly
better). For a laptop it is often not, because hibernation is how you avoid leaving a suspended machine
with keys in RAM sitting in a bag. If you need hibernation, the answer is a **LUKS-encrypted swap
partition with a persistent key** — formatted once with `luksFormat`, with its passphrase or keyfile
available in the initramfs — and the `resume=` parameter pointing at the mapped device:

```
# /etc/initramfs-tools/conf.d/resume
RESUME=/dev/mapper/cryptswap
```

followed by `sudo update-initramfs -u -k all`. That gives you working hibernation with encrypted swap,
at the cost of a key that persists and must be protected.

Either way, test it. "Encrypted swap" that stops the machine booting is not a security improvement.

#### Checking that swap is genuinely encrypted

```bash
swapon --show
sudo cryptsetup status cryptswap
sudo dmsetup table cryptswap     # should show a crypt target
```

And the empirical check, on a lab machine only: write a distinctive string to memory, force it out to
swap, and grep the raw partition for it. On unencrypted swap you will find it. That demonstration is
worth doing once, because it turns "swap might contain secrets" from a claim into something you have
seen.

---

### Task 3 — Encrypted backups with `gpg`

#### Symmetric or public key? They solve different problems

The lecture shows `gpg --symmetric`. That is one of two right answers and the assignment should say
which one it wants, because the choice is about *who needs to be able to read the backup* and *where the
key has to live*.

**Symmetric (`--symmetric`)** encrypts under a passphrase. One secret does both jobs: whoever can make a
backup can read every backup.

- Right when: a single administrator, the passphrase lives in a password manager or a vault, and
  backups are made interactively or restored by the same person who made them.
- Wrong when: the backup job is unattended. A cron job cannot type a passphrase, so the passphrase ends
  up in a file on the backup host or — worse — on the command line where it is visible in `ps`. An
  attacker who roots the backup host then has the key to every backup ever made, including the ones
  already shipped off-site. That is the opposite of what backups are for.

**Public key (`--encrypt --recipient`)** encrypts under a recipient's public key. The public key is not a
secret; only the matching private key can decrypt.

- Right when: anything automated. Put **only the public key** on the server being backed up. The private
  key lives on a different machine, or on a hardware token, or in a vault, and never touches the host
  that writes the backups. Now compromising the backup host lets an attacker *write* backups — which is
  a problem, but a smaller one — and does not let them read a single existing backup.
- This is the property worth having, and it is why I would use public-key encryption for the assignment's
  "automated script" even though the lecture demonstrates symmetric.

You can also sign: `--sign` proves the backup came from this host and has not been tampered with, which
is what tells you a restored archive is genuine rather than something an attacker substituted.

I use public key in the script below, and show the symmetric form too, because the assignment asks for
`gpg` and a reader should be able to do both.

#### What GnuPG actually does by default

I checked rather than trusted the lecture here. GnuPG 2.4.8 on this machine, encrypting symmetrically
with no algorithm flags, then inspecting the result:

```bash
gpg --batch --passphrase "<test>" --symmetric --output t.gpg t.txt
gpg --list-packets --batch --passphrase "<test>" t.gpg
#   :symkey enc packet: version 4, cipher 9, aead 0, s2k 3, hash 10
```

Cipher 9 is AES-256, s2k mode 3 is iterated-and-salted, hash 10 is SHA-512. So **AES-256 is already the
default** on this version; `--cipher-algo AES256` is explicit rather than corrective. I still write it
out, because the same script may one day run against an older GnuPG where the default was CAST5, and
because a backup script should state its own crypto rather than inherit it.

```bash
gpg --symmetric \
    --cipher-algo AES256 \
    --digest-algo SHA512 \
    --s2k-digest-algo SHA512 \
    --s2k-mode 3 \
    --s2k-count 65011712 \
    ...
```

`--s2k-count` is the iteration count protecting the passphrase. The maximum, 65011712, costs a fraction
of a second once per backup and multiplies an offline guessing attack's cost by the same factor. It is
free security for a batch job.

#### The actual point of the exercise: `tar | gpg`

The lecture's script does this:

```bash
tar -czvf /backup/backup.tar.gz /path/to/data
gpg --output /backup/backup.tar.gz.gpg --symmetric /backup/backup.tar.gz
rm /backup/backup.tar.gz
```

That writes the entire backup to disk **in plaintext**, encrypts it, and then deletes the plaintext. The
window between step one and step three is a window in which the whole dataset is sitting unencrypted on
the filesystem — and `rm` does not erase it. `rm` unlinks. The blocks stay on the device until they are
reallocated, and on an SSD with wear leveling and an FTL you cannot reliably overwrite them at all;
`shred` is honest about this and says so in its own man page. So the plaintext may persist on the device
indefinitely, recoverable by anyone who later gets the disk — which is the exact threat the encryption
was supposed to address.

Stream it instead, so plaintext never touches storage:

```bash
tar -czf - /path/to/data \
  | gpg --encrypt --recipient backup@example.com --output /backup/backup.tar.gz.gpg
```

`tar -czf -` writes the archive to stdout, `gpg` reads stdin, and the only thing that lands on disk is
ciphertext. It is also faster (one pass, not three) and needs no scratch space, which matters when the
dataset is larger than the free space on the backup host.

I verified the full round trip on this machine:

```bash
tar -czf - data | gpg --batch --symmetric --cipher-algo AES256 -o stream.tar.gz.gpg
gpg --batch -d stream.tar.gz.gpg | tar -tzf -
#   data/
#   data/f
```

#### Integrity, and testing the restore

Encryption gives confidentiality. Integrity needs a little more:

- GnuPG attaches a modification detection code, so `gpg -d` fails rather than returning corrupted
  plaintext if the ciphertext was altered. Do not suppress that failure.
- Record a checksum of the ciphertext too, so you can detect bit rot on the storage medium before you
  need the backup: `sha256sum backup.tar.gz.gpg > backup.tar.gz.gpg.sha256`.
- `--sign` as well as `--encrypt` gets you authenticity: proof of *who* made the archive, not just that
  it is intact.

And the only test that counts:

```bash
gpg --decrypt /backup/backup.tar.gz.gpg | tar -tzf - | head
```

A backup that has never been restored is a hypothesis. Listing the archive contents is cheap, catches a
wrong recipient key or a truncated upload, and should run as part of every backup job — not once a
quarter when you remember.

---

### The submission script

```bash
#!/usr/bin/env bash
# filesystem_encryption.sh - encrypted data volume, encrypted swap, encrypted backups.
#
# The LUKS and swap sections are DESTRUCTIVE and are gated behind an explicit
# device argument and a typed confirmation. There is no undo for luksFormat and
# no undo for a crypttab "swap" entry pointing at the wrong partition - the
# latter reformats its target on every boot.
#
# Usage:
#   ./filesystem_encryption.sh volume /dev/sdX1        # LUKS data volume
#   ./filesystem_encryption.sh swap   /dev/sdX2        # random-key encrypted swap
#   ./filesystem_encryption.sh backup /path/to/data    # encrypted backup (safe)

set -euo pipefail

MAPPER_NAME=securedata
MOUNTPOINT=/srv/secure
SWAP_NAME=cryptswap
BACKUP_DIR=/backup
BACKUP_RECIPIENT="${BACKUP_RECIPIENT:-backup@example.com}"

confirm_device() {
    local dev=$1
    [[ -b $dev ]] || { echo "$dev is not a block device." >&2; exit 1; }
    lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT "$dev"
    read -rp "This will DESTROY all data on $dev. Type the device path again to confirm: " again
    [[ $again == "$dev" ]] || { echo 'Mismatch, aborting.' >&2; exit 1; }
}

# --- 1. LUKS2 data volume --------------------------------------------------
do_volume() {
    local dev=$1
    confirm_device "$dev"

    # LUKS2 for Argon2id key derivation (memory-hard, so a GPU farm's advantage
    # over your CPU largely evaporates) and for the redundant JSON header.
    cryptsetup luksFormat --type luks2 --pbkdf argon2id "$dev"

    # Back the header up BEFORE anything else. The master key lives only in the
    # header; overwrite it and the data is unrecoverable, not merely difficult.
    # Treat this file as equivalent to the volume's keys.
    mkdir -p /root/luks-headers
    cryptsetup luksHeaderBackup "$dev" \
        --header-backup-file "/root/luks-headers/$(basename "$dev")-header.img"
    chmod 0400 "/root/luks-headers/$(basename "$dev")-header.img"
    echo "Header backed up. MOVE IT OFF THIS MACHINE."

    cryptsetup open "$dev" "$MAPPER_NAME"
    mkfs.ext4 -L "$MAPPER_NAME" "/dev/mapper/$MAPPER_NAME"
    mkdir -p "$MOUNTPOINT"

    # nodev,nosuid: nothing on a data volume should become a device node or a
    # setuid binary, so do not let it.
    mount -o nodev,nosuid "/dev/mapper/$MAPPER_NAME" "$MOUNTPOINT"

    # By UUID, never /dev/sdX. Kernel names are assigned in discovery order and
    # move when hardware changes; UUIDs follow the data.
    local uuid; uuid=$(blkid -s UUID -o value "$dev")
    printf '%s UUID=%s none luks,discard\n' "$MAPPER_NAME" "$uuid" >> /etc/crypttab
    printf '/dev/mapper/%s %s ext4 defaults,nodev,nosuid 0 2\n' "$MAPPER_NAME" "$MOUNTPOINT" >> /etc/fstab

    cryptsetup luksDump "$dev"   # confirm argon2id and aes-xts-plain64, 512-bit key
}

# --- 2. Random-key encrypted swap ------------------------------------------
do_swap() {
    local dev=$1
    confirm_device "$dev"

    # Note: this works on a PARTITION only. A swapfile (/swap.img, the Ubuntu
    # installer's default) cannot use this recipe, because crypttab is processed
    # before the filesystem holding the file is mounted. For a swapfile, encrypt
    # the filesystem it sits on instead.
    swapoff -a

    # by-partuuid, NOT by-uuid: the "swap" option reformats the device at every
    # boot, which regenerates the filesystem UUID. A by-uuid reference works
    # exactly once and then cannot find its device.
    local partuuid; partuuid=$(blkid -s PARTUUID -o value "$dev")
    [[ -n $partuuid ]] || { echo 'No PARTUUID; use /dev/disk/by-id instead.' >&2; exit 1; }

    # /dev/urandom as the key source: a fresh key per boot that is never written
    # anywhere, so powered-off swap is unrecoverable noise. size=512 with
    # aes-xts-plain64 is AES-256, because XTS consumes two keys.
    #
    # TRADE-OFF: this breaks hibernation, permanently and by construction -
    # nothing can decrypt the previous boot's swap. If you need hibernation, use
    # a LUKS swap partition with a persistent key and set RESUME= in
    # /etc/initramfs-tools/conf.d/resume instead.
    printf '%s /dev/disk/by-partuuid/%s /dev/urandom swap,cipher=aes-xts-plain64,size=512,hash=sha512,discard\n' \
        "$SWAP_NAME" "$partuuid" >> /etc/crypttab
    printf '/dev/mapper/%s none swap sw 0 0\n' "$SWAP_NAME" >> /etc/fstab

    systemctl daemon-reload
    swapon -a
    swapon --show
    cryptsetup status "$SWAP_NAME"
}

# --- 3. Encrypted backup ---------------------------------------------------
do_backup() {
    local src=$1
    local stamp; stamp=$(date -u +%Y%m%dT%H%M%SZ)
    local out="$BACKUP_DIR/$(basename "$src")-$stamp.tar.gz.gpg"

    install -d -m 0700 "$BACKUP_DIR"
    umask 077

    # Streamed: tar writes to stdout, gpg reads stdin, and only ciphertext ever
    # touches the disk. Writing a plaintext .tar.gz first and deleting it after
    # is the common pattern and it is wrong - rm unlinks, it does not erase, and
    # on an SSD the blocks cannot be reliably overwritten at all, so the
    # plaintext may outlive the machine.
    #
    # Public key, not a passphrase: only the PUBLIC key lives on this host, so
    # compromising it does not expose a single existing backup. A symmetric
    # passphrase in a cron job has to be readable by that job, which means it is
    # readable by whoever takes the box.
    #
    # --sign gives authenticity as well as confidentiality: proof that a
    # restored archive is the one this host made.
    tar -czf - -C "$(dirname "$src")" "$(basename "$src")" \
      | gpg --batch --yes \
            --encrypt --sign \
            --recipient "$BACKUP_RECIPIENT" \
            --cipher-algo AES256 --digest-algo SHA512 \
            --compress-algo none \
            --output "$out"

    # Detect bit rot on the storage medium before you need the backup.
    sha256sum "$out" > "$out.sha256"

    # A backup that has never been restored is a hypothesis. Listing the archive
    # is cheap and catches a wrong recipient key or a truncated write.
    echo "Verifying restore path:"
    gpg --decrypt "$out" 2>/dev/null | tar -tzf - | head -n 5

    echo "Wrote $out"

    # The symmetric alternative, for interactive use by a single administrator
    # whose passphrase lives in a password manager:
    #
    #   tar -czf - "$src" | gpg --symmetric --cipher-algo AES256 \
    #       --s2k-digest-algo SHA512 --s2k-count 65011712 --output "$out"
}

case "${1:-}" in
    volume) do_volume "${2:?device required}" ;;
    swap)   do_swap   "${2:?device required}" ;;
    backup) do_backup "${2:?source directory required}" ;;
    *) echo "Usage: $0 {volume|swap} /dev/sdXN | $0 backup /path/to/data" >&2; exit 1 ;;
esac
```

`--compress-algo none` in the `gpg` call is deliberate: `tar -z` has already compressed the stream, and
compressing twice wastes CPU for nothing. It also sidesteps the general class of
compression-before-encryption side channels, where the size of the ciphertext leaks something about the
plaintext.

---

### What I would change in the assignment

- Task 2 should say which case it means. On a machine with an encrypted root, swap is already covered and
  the correct answer is "nothing to do"; on a machine with a swap *file*, the random-key `crypttab`
  recipe does not apply at all. As written, a learner with Ubuntu's default `/swap.img` layout will
  follow the lecture and get a configuration that cannot work.
- The lecture's `crypttab` swap example uses `/dev/sdX2` and `size=256`. It should use
  `/dev/disk/by-partuuid/...` — because the `swap` option reformats the device every boot and so changes
  its filesystem UUID — and `size=512` if AES-256 is intended.
- Both the lecture and the assignment should state the hibernation consequence. It is not a footnote; it
  is the reason to choose one of the two designs over the other.
- Task 3's `tar` then `gpg` then `rm` sequence should be replaced with a `tar | gpg` pipeline. Avoiding
  the plaintext intermediate is the actual security content of the exercise, and the current version
  teaches the opposite.
- The lecture's `eCryptfs` section is worth a note: `ecryptfs-utils` is still in the archive but
  per-user encrypted home directories have been deprecated in Ubuntu for several releases and the
  installer has not offered them for a long time. LUKS on the whole device, or `fscrypt` for per-directory
  encryption on `ext4`, is where that functionality went.

---

*Checked on Ubuntu 26.04 LTS "Resolute Raccoon", kernel 7.0.0-48-generic, systemd 259 (259.5-0ubuntu3.4)
with `systemd-cryptenroll` present, GnuPG 2.4.8 / libgcrypt 1.12.0, in January 2027.*

*Executed on this machine: `lsblk`, `swapon --show` and `cat /etc/fstab` (showing plain `ext4` root, no
LUKS, and an 8 GiB `/swap.img` swapfile); `apt-cache policy cryptsetup cryptsetup-bin
cryptsetup-initramfs` (all `Installed: (none)`); `systemd-cryptenroll --help` for the option names;
`gpg --version` for the supported algorithm list; and the full `gpg` work — the symmetric encrypt plus
`--list-packets` that showed `cipher 9, s2k 3, hash 10` (AES-256, iterated-and-salted, SHA-512) as the
default, and the `tar -czf - | gpg | tar -tzf -` streaming round trip, which succeeded, in a temporary
directory that was removed afterwards.*

*Reasoned from documentation and not executed: everything involving `cryptsetup`, since the package is not
installed and I was asked not to run it against a real device — the `luksFormat`/`luksDump`/`open`/
`luksAddKey`/`luksHeaderBackup` behavior is from `cryptsetup(8)`. The `crypttab` swap semantics are quoted
verbatim from systemd's `crypttab(5)`: the `swap` option "will be used as a swap device, and will be
formatted accordingly", "implies `plain`", and "will destroy the contents of the named partition during
every boot", and "for swap encryption, `/dev/urandom` may be used as key file, resulting in a randomized
key". No `crypttab` or `fstab` on this host was modified.*
