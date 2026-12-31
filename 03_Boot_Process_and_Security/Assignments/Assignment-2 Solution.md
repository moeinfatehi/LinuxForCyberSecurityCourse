### Implementing Full Disk Encryption with LUKS

#### Start with the module 02 solution, then come back here

This assignment overlaps almost entirely with **Assignment 2 of module 02**, which is already solved in this repository: [02_System_Installation_and_Architecture/Assignments/Assignment-2 Solution.md](../../02_System_Installation_and_Architecture/Assignments/Assignment-2%20Solution.md). That write-up walks through a Kali installation with encrypted LVM selected in the installer, screenshot by screenshot, and it answers instructions 1 through 4 of this assignment directly: install a distribution that supports LUKS, choose encryption during installation, document the process, and reboot to demonstrate unlocking.

Repeating it here would add nothing. So this solution does the thing that write-up could not: it opens the header, explains what is actually inside it, and covers the parts of LUKS a 2027 system administrator needs that an installer checkbox does not teach.

If you have not done the installer walkthrough, do that first. Everything below assumes an encrypted system exists.

**A note on what I could run.** The machine I wrote this on has no LUKS volume and does not have `cryptsetup` installed, and the assignment's constraints meant I was not going to encrypt a real disk to produce a transcript. The commands below are given with exact syntax from the cryptsetup documentation for version 2.8, which is the version Ubuntu 26.04 ships, and I have said explicitly at the end which claims are documentation rather than execution. Where I state what output looks like, treat it as a description of the format, not a captured transcript.

```bash
apt-cache policy cryptsetup
```

On Ubuntu 26.04 this reports candidate version `2:2.8.4-1ubuntu4.1` from the main archive. Install it with `sudo apt install cryptsetup` if your system does not already have it — any system installed with encryption will.

#### What LUKS actually is

LUKS is not an encryption algorithm. It is a **header format** that sits at the start of an encrypted block device and describes how to get at the key. The actual encryption is done by the kernel's `dm-crypt` subsystem.

The important consequence of that separation: the data on the disk is encrypted with a **master key** that never changes for the life of the volume and is never derived from your passphrase. Your passphrase unlocks a **keyslot**, which contains the master key encrypted under a key derived from that passphrase. This design is why you can have several passphrases for one volume, change a passphrase without re-encrypting terabytes of data, and revoke one person's access without affecting anyone else's.

It is also why the header is catastrophically important, which is the next section.

#### Step 1 — Inspect the header

Find the encrypted device first:

```bash
lsblk -f
```

The encrypted partition shows `crypto_LUKS` in the FSTYPE column, with the unlocked mapper device nested beneath it. On my machine this command reports no `crypto_LUKS` devices at all, which is the expected result on an unencrypted install.

Then dump the header:

```bash
sudo cryptsetup luksDump /dev/nvme0n1p3
```

The documentation describes this as "Dump the header information of a LUKS device." For a LUKS2 volume the output is organized into sections, and each one is worth recognizing:

- **Version** — `2` on any current install. LUKS1 appears only on volumes created years ago or forced with `--type luks1`.
- **Data segments** — where the encrypted data starts, the cipher in use, and the sector size. The offset matters because it tells you how much space the header occupies before user data begins.
- **Keyslots** — one entry per enrolled passphrase or key. Each shows its key derivation function and that function's cost parameters. An empty volume has one; a well-managed one usually has two or three.
- **Digests** — used to check that a candidate master key, recovered from a keyslot, is the right one.
- **Tokens** — LUKS2 only, and the reason TPM and FIDO2 unlocking works. A token is metadata describing an alternative unlocking method, stored in the header itself.

LUKS2 has been the default format for some time; the man page states plainly that "The default format is LUKS2." You get it without asking. The practical reasons it matters: LUKS2 stores its critical metadata twice and places it further into the device, so it is more resilient to partial corruption than LUKS1; it supports memory-hard key derivation, which LUKS1 cannot; and the token mechanism is what makes hardware-backed unlocking possible at all.

To inspect the current defaults on your own build — they are compile-time settings rather than documented constants:

```bash
cryptsetup --help
```

The tail of that output lists the default cipher, key size, hash, and PBKDF for both LUKS1 and LUKS2. Reading it on your own system is the authoritative answer; quoting a number from a tutorial is not.

#### Step 2 — Back up the header, and understand why

This is the single most important operational fact about LUKS, and installer-based walkthroughs never mention it.

```bash
sudo cryptsetup luksHeaderBackup /dev/nvme0n1p3 --header-backup-file /path/to/header.img
```

To restore:

```bash
sudo cryptsetup luksHeaderRestore /dev/nvme0n1p3 --header-backup-file /path/to/header.img
```

The cryptsetup man page is blunt about the stakes: "If the header of a LUKS volume gets damaged, all data is permanently lost unless you have a header backup. If a keyslot is damaged, it can only be restored from a header backup or if another active keyslot with a known passphrase is undamaged."

Understand what that means mechanically. The master key exists in exactly one place — the header. It is not derived from your passphrase, so knowing the passphrase does not let you reconstruct it. Overwrite the first few megabytes of the partition and every byte of data behind it becomes permanently unreadable, by you and by everyone else, forever. There is no recovery service and no vendor backdoor. A stray `dd`, a partition table rewrite by another OS's installer, or a bad flash of a disk image will do it. The cryptsetup FAQ's own advice is to "make sure you have a current header backup before doing any potentially dangerous operations."

**Two things about the backup that are easy to get wrong:**

**It is as sensitive as the disk.** The backup contains the keyslots. Anyone who holds it and knows any one of the enrolled passphrases can recover the master key and decrypt the volume — they do not need the disk's header at all. Store it encrypted, offline, and off the machine it protects. Putting it in the home directory of the encrypted system is useless; putting it on an unencrypted USB stick in the same bag is worse than useless.

**A stale backup re-enables revoked passphrases.** This one surprises people. If you remove a compromised passphrase with `luksKillSlot` and later restore an older header, that keyslot comes back, and the passphrase you thought you had revoked works again. Restoring a header rolls back keyslot state along with everything else. So re-take the backup after any change to the enrolled keys, and destroy the old one.

#### Step 3 — Key derivation, and why Argon2 matters

A keyslot is protected by a key derivation function applied to your passphrase. The `--pbkdf` option selects it, and the documented accepted values are `pbkdf2` (PBKDF2 per RFC 2898), `argon2i`, and `argon2id`.

The split between formats is clear in the documentation: "LUKS1 supports the PBKDF2 algorithm only, while LUKS2 also supports memory-hard Argon2." For LUKS1, "only PBKDF2 is accepted (no need to use this option)." For LUKS2, the documentation states that the default "is set during compilation time and is available in the `cryptsetup --help` output" — which is why the previous section tells you to read it there. On Debian and Ubuntu builds that default is Argon2id; I state that as the expected value rather than a verified one, because I could not run `cryptsetup --help` on this machine to confirm it, and it is a build-time setting that can in principle differ.

**Why memory-hardness is the point.** PBKDF2 is expensive in CPU time only. An attacker can therefore parallelize guessing massively on GPUs or custom hardware, where thousands of cores each cost very little. Argon2 is deliberately *memory*-hard: each guess requires a configured quantity of RAM, not just cycles. That destroys the economics of the attack, because memory is the expensive thing to replicate thousands of times over. For a credential whose only protection against an attacker holding the disk is guessing resistance, this is the difference that counts.

Cost parameters are benchmarked rather than fixed. The documentation explains that "Cryptsetup uses PBKDF benchmarking to calculate optimal costs based on the computer where the new passphrase is being initialized," targeting roughly one to two seconds of work. Note the implication: a passphrase enrolled on a fast desktop and then used on a slow machine will unlock slowly, which `--iter-time` exists to adjust.

To see what your CPU can do:

```bash
cryptsetup benchmark
```

#### Step 4 — Manage the keyslots

A single passphrase is a single point of failure. Add a second:

```bash
sudo cryptsetup luksAddKey /dev/nvme0n1p3
```

You authenticate with an existing passphrase and supply the new one — the documentation describes it as "Adds a new passphrase using an existing passphrase." You can target a specific slot with `--key-slot`. Remove one with `luksKillSlot`, and re-dump the header afterwards to confirm the change.

The operational habit worth forming: enroll a long, randomly generated recovery passphrase, write it on paper, store it somewhere physically secure, and keep it enrolled. Then the day-to-day passphrase can be rotated or revoked freely without any risk of locking yourself out. `systemd-cryptenroll --recovery-key` will generate one for you.

One command to know and avoid: `cryptsetup erase` will "Erase all keyslots and make the LUKS container permanently inaccessible." It is a legitimate and fast way to destroy a disk's contents on decommissioning — destroying the keys is far quicker than overwriting the data, and just as final. It is also exactly what you do not want to run by accident.

#### Step 5 — Bind to the TPM for unattended boot

A passphrase typed at every boot is secure and impractical for a server that must come back up by itself. The current answer is to seal the key to the TPM. The tooling ships with systemd and is present on a stock Ubuntu 26.04 — I confirmed `/usr/bin/systemd-cryptenroll` exists, that its help output documents the TPM2 options used below, and that this machine exposes `/dev/tpm0` and `/dev/tpmrm0` with a `tpm0` device under `/sys/class/tpm/`.

```bash
sudo systemd-cryptenroll --tpm2-device=auto /dev/nvme0n1p3
```

Listing the available devices first is a good habit:

```bash
systemd-cryptenroll --tpm2-device=list
```

**What this does.** It stores a new random key in a LUKS2 token and seals it to the TPM, bound to a policy over **PCRs** — Platform Configuration Registers, which hold measurements of what actually booted. The TPM will release the key only when the current measurements match the policy. Booting a modified kernel or a tampered bootloader changes the measurements, the policy fails, and the TPM refuses. The disk stays locked.

This is the piece Assignment 1 identified as missing from Secure Boot. Secure Boot *verifies* signatures; the TPM *measures* and attests to what ran. Together they give you a disk that unlocks automatically but only into a boot state you approved.

Select PCRs with `--tpm2-pcrs`; PCR 7, which covers Secure Boot state and the keys in use, is the common choice.

**The trade-off, stated plainly.** The tighter the PCR policy, the more often a legitimate change breaks it. Binding to PCRs that cover the kernel or initramfs means **every kernel update invalidates the policy** and the machine will not unlock unattended afterwards. This is the most common way people lock themselves out of a TPM-bound system. Mitigations, all documented in `systemd-cryptenroll --help`:

- **Always enroll a recovery key first**, before adding any TPM enrollment. Do it in this order, not the other way around.
- `--tpm2-public-key` and `--tpm2-public-key-pcrs` enroll a *signed* policy, so the vendor can authorize future expected measurements without re-enrolling on every update.
- `--tpm2-pcrlock` uses a pcrlock policy, which handles predictable changes more gracefully.
- `--tpm2-with-pin` requires a PIN alongside the TPM, which restores protection against someone who simply steals the whole machine — because a TPM-only unlock will happily decrypt the disk for a thief who powers the laptop on.

That last point deserves emphasis: TPM binding protects against the disk being removed and read elsewhere, and against the boot chain being tampered with. On its own it does *not* protect against theft of the intact machine, because the TPM releases the key to whoever presses the power button. TPM plus PIN is the configuration that covers both.

#### Step 6 — The `/boot` problem, and what closes it

Look at what the classic installer layout actually leaves unprotected:

```bash
ls /boot
findmnt /boot/efi
```

On the machine I used, `/boot` contains `vmlinuz-7.0.0-48-generic`, `initrd.img-7.0.0-48-generic`, `System.map`, `config`, and the `grub` directory — all in plaintext — and `/boot/efi` is a FAT32 EFI System Partition on `/dev/nvme0n1p1`. FAT has no concept of encryption. In the standard encrypted-LVM layout, the root filesystem and swap are inside the LUKS container, but the kernel, the initramfs, and GRUB are not. They cannot be: something has to be readable before the passphrase is entered, in order to ask for the passphrase.

**Why this is a real gap, not a technicality.** The initramfs is the code that prompts you for your passphrase. An attacker with brief physical access — the "evil maid" scenario — can modify it to capture that passphrase and write it somewhere, or to drop a persistent implant into the system it is about to unlock. You then boot the machine, type the passphrase into the attacker's code, and hand over the entire volume. The encryption was never broken; it was simply asked politely for the key.

**What closes it** is the combination the other two assignments in this module cover:

1. **Secure Boot** (Assignment 1), so firmware refuses to run a bootloader or kernel that is not validly signed.
2. **A signed unified kernel image (UKI)** — a single EFI binary bundling the kernel, initramfs, and command line, signed as one object. This is the part that matters here, because a conventionally signed kernel with a *separate* unsigned initramfs leaves the initramfs modifiable. Bundling them means the initramfs falls inside the signature, so tampering with it breaks verification and the machine refuses to boot.
3. **TPM measured boot** (Step 5), so even a validly signed but unexpected boot state fails to release the disk key.
4. **A firmware password** (Assignment 1), so none of the above can be switched off by whoever is holding the machine.
5. **A GRUB password** (Assignment 3), so the boot menu cannot be edited to append kernel parameters.

Ubuntu has been moving toward TPM-backed full disk encryption with unified kernel images as an installer option, though it has been offered as an experimental path rather than the default, and the classic encrypted-LVM layout described in the module 02 solution remains what most installs use. Check the installer on the release you are using rather than assuming either way.

#### Step 7 — Demonstrate that it works

The assignment's fourth instruction asks you to demonstrate access by restarting. Reboot, enter the passphrase at the prompt, and then verify from inside the running system:

```bash
lsblk -f
sudo cryptsetup status <mapper-name>
cat /etc/crypttab
sudo dmsetup status
```

`lsblk -f` shows the `crypto_LUKS` parent with the unlocked mapper device beneath it. `cryptsetup status` reports the cipher, key size, device, and mode for the active mapping. `/etc/crypttab` is the configuration that tells the initramfs which device to unlock and how — one line per encrypted volume, and the place to look when a volume unexpectedly does or does not prompt at boot.

For the report, capture that output rather than the boot-time prompt. A photograph of a passphrase prompt proves that something asked for a passphrase; `cryptsetup status` proves the volume is genuinely a LUKS mapping with the cipher you expect.

#### What to document

Reference the module 02 solution for the installation rather than redoing it. Then add: the `luksDump` output with each section explained, evidence that you took a header backup and where you stored it, your keyslot inventory and whether you enrolled a recovery key, whether you bound to the TPM and which PCRs you chose, and an honest paragraph on the `/boot` gap in your own layout. That last item is the one that shows you understand the limits of what the installer gave you.

---

Checked on Ubuntu 26.04 LTS (kernel 7.0.0-48-generic, systemd 259, `cryptsetup` available as `2:2.8.4-1ubuntu4.1`) in January 2027. Verified by execution: the absence of `crypto_LUKS` devices and of an installed `cryptsetup` on this machine, the archive version of the `cryptsetup` package, the presence of `/usr/bin/systemd-cryptenroll` and its documented TPM2 options (`--tpm2-device`, `--tpm2-pcrs`, `--tpm2-public-key`, `--tpm2-pcrlock`, `--recovery-key`), the presence of `/dev/tpm0` and `/dev/tpmrm0`, and the plaintext contents of `/boot` with `/boot/efi` mounted as FAT32. **Reasoned from documentation rather than executed:** every `cryptsetup` invocation in this file, the `luksDump` output structure, and the Argon2id default — this machine has no encrypted volume and no `cryptsetup` binary, and encrypting a real disk was outside what I was prepared to do. Syntax and the quoted warnings are from the cryptsetup 2.8 manual pages and FAQ.
