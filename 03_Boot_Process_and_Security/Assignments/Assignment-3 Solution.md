### GRUB Password Setup

#### What this protects against, before we touch anything

It is worth knowing what you are buying before you configure it, because GRUB passwords are routinely oversold.

By default, anyone standing at the boot menu can press `e`, edit a kernel command line, append `init=/bin/bash`, and boot straight to a root shell — no password, no logging, full access to an unencrypted filesystem. They can also press `c` for a GRUB command prompt. That is the hole a GRUB password closes, and it is a real one: it is the reason "I forgot the root password" is a solved problem on most Linux machines, and the reason that same procedure is an attack when someone else performs it.

The GNU GRUB manual is refreshingly honest about the scope. It opens its authentication chapter by saying that boot loader access is open by default and that "For most systems, this is reasonable since anyone with direct physical access has a variety of other ways to gain full access, and requiring authentication at the boot loader level would only serve to make it difficult to recover broken systems." It names kiosks as the environment where locking it down is appropriate.

Take that seriously. A GRUB password is one control in a stack, and on its own it is close to decorative. The threat model section at the end of this file spells out what it does not stop.

#### Step 1 — Generate the hash

The utility is `grub-mkpasswd-pbkdf2`, which ships on Ubuntu at `/usr/bin/grub-mkpasswd-pbkdf2`:

```bash
grub-mkpasswd-pbkdf2
```

It prompts twice and prints the hash:

```
Enter password:
Reenter password:
PBKDF2 hash of your password is grub.pbkdf2.sha512.10000.EF5947C3BBEB266A...962679B.8224E1422832875BAF...8138FCC6
```

(Truncated here. Yours will be far longer and must not be copied from anywhere — generate your own.)

The format decomposes as `grub.pbkdf2.sha512.<iterations>.<salt>.<hash>`, all hex.

**Note the iteration count: 10000 by default.** That is low by modern standards — it is the figure GRUB has used for years, and it has not kept pace with hardware. Since the hash ends up in a world-readable file (see Step 4), it is worth raising:

```bash
grub-mkpasswd-pbkdf2 -c 200000
```

I ran both forms on the machine described below and confirmed the iteration field in the output changes from `10000` to `200000` accordingly. `--help` documents three options: `-c/--iteration-count`, `-l/--buflen` for hash length, and `-s/--salt` for salt length. Raising the count costs a brief delay at the GRUB prompt, which is unnoticeable in practice.

Why PBKDF2 at all, rather than storing the password directly? GRUB also supports a plain `password` directive that takes the password in clear text. The manual notes that this requires `grub.cfg` to be secure, whereas `password_pbkdf2` "sets the password hashed using the Password-Based Key Derivation Function (RFC 2898)". There is no good reason to use the plaintext form.

#### Step 2 — Put the hash in `/etc/grub.d/`, not in `grub.cfg`

This is the step most tutorials get wrong, and getting it wrong means your configuration silently disappears.

**Do not edit `/boot/grub/grub.cfg` directly.** That file is generated. The header of `/etc/default/grub` on any Ubuntu system says so: "If you change this file or any /etc/default/grub.d/*.cfg file, run 'update-grub' afterwards to update /boot/grub/grub.cfg." Every `update-grub` — which runs automatically on every kernel update — regenerates `grub.cfg` from the scripts in `/etc/grub.d/` and discards anything you hand-edited. A GRUB password added directly to `grub.cfg` will survive until the next kernel upgrade and then vanish without warning, which is the worst possible failure mode: you believe the machine is protected and it is not.

The correct location is a script under `/etc/grub.d/`, conventionally **`40_custom`**. The GRUB manual recommends exactly this: "You can use '/etc/grub.d/40_custom' to add simple superuser authentication, by adding 'set superusers=' and 'password' or 'password_pbkdf2' commands."

Here is what `40_custom` looks like on a stock Ubuntu 26.04 system, unmodified:

```sh
#!/bin/sh
exec tail -n +3 $0
# This file provides an easy way to add custom menu entries.  Simply type the
# menu entries you want to add after this comment.  Be careful not to change
# the 'exec tail' line above.
```

The mechanism is worth understanding rather than just obeying. `update-grub` *executes* each file in `/etc/grub.d/` and captures its standard output into `grub.cfg`. The `exec tail -n +3 $0` line makes the script print its own contents from line 3 onward. So everything you add below that line is emitted verbatim into `grub.cfg`. Do not disturb the `exec tail` line, and keep the file executable — a non-executable script in `/etc/grub.d/` is skipped silently.

Append to the end of the file:

```sh
set superusers="bootadmin"
password_pbkdf2 bootadmin grub.pbkdf2.sha512.200000.YOURSALT.YOURHASH
```

Use your own generated hash on one line. A few points:

- The username is arbitrary and has **nothing to do with Linux user accounts**. GRUB runs before any filesystem with users on it is mounted; it maintains its own notion of identity. Do not name it `root` — that invites the belief that it is somehow the system root account.
- `superusers` accepts a list, separated by "spaces, commas, semicolons, pipes, or ampersands" per the manual, with a `password_pbkdf2` line for each name.
- Setting `superusers` to an empty string, the manual notes, "effectively disables both access to CLI and editing of menu entries" — a lockdown with no authorized user at all.

#### Step 3 — Understand what `superusers` does to every other menu entry

This is the detail that turns a hardening exercise into an outage, so read it before running `update-grub`.

From the manual: "Superusers are permitted to use the GRUB command line, edit menu entries, and execute any menu entry. If 'superusers' is set, then use of the command line and editing of menu entries are automatically restricted to superusers."

That first part is the goal. But there is a second consequence: "If the '--users' option is not used for a menu entry, then that only superusers are able to use it."

In other words, **setting `superusers` does not just protect editing — it locks booting itself.** Every menu entry now demands a username and password before it will start. An unattended reboot, a remote reboot on a server, or a power-cycle recovery will hang at a login prompt with nobody there to answer it. On a headless machine this is indistinguishable from a dead box.

The manual gives three access levels per entry:

- **`--unrestricted`** — "If the '--unrestricted' option is used for a menu entry, then that entry is unrestricted." Anyone may boot it, without authentication.
- **`--users <list>`** — the named users, plus superusers, may boot it.
- **No option, or `--users ""`** — superusers only.

The manual's own example is worth reproducing because it shows all three together:

```sh
set superusers="root"
password_pbkdf2 root grub.pbkdf2.sha512.10000.biglongstring
password user1 insecure

menuentry "May be run by any user" --unrestricted {
	set root=(hd0,1)
	linux /vmlinuz
}

menuentry "Superusers only" --users "" {
	set root=(hd0,1)
	linux /vmlinuz single
}

menuentry "May be run by user1 or a superuser" --users user1 {
	set root=(hd0,2)
	chainloader +1
}
```

**The configuration you almost certainly want** is: the normal boot entry marked `--unrestricted`, so the machine still boots unattended, while editing entries and the GRUB command line remain superuser-only. That gets you protection against someone appending `init=/bin/bash` without sacrificing the ability to reboot the machine remotely.

**The awkward part on Ubuntu**, which you should know before you start: GRUB's own config generator does not help you here. The manual states that "The 'grub-mkconfig' program does not yet have built-in support for generating configuration files with authentication." The normal Ubuntu kernel entries are produced by `/etc/grub.d/10_linux`, which emits no `--unrestricted` flag, and there is no `/etc/default/grub` variable to add one — I checked `/etc/grub.d/00_header` and `10_linux` on this machine and neither contains any `superusers`, `password`, or `unrestricted` handling at all.

That leaves two honest options:

1. **Accept that distro entries require a password.** Correct for a kiosk, a laptop, or any machine with a human present at boot. Simplest and most robust across upgrades.
2. **Patch `10_linux` to emit `--unrestricted` on generated entries.** Works, but it is a distribution-owned file: a `grub-common` package upgrade may replace it and silently revert your change. If you take this route, treat "re-verify the GRUB configuration" as a mandatory post-upgrade check, and confirm by grepping the regenerated `grub.cfg` rather than assuming.

I would default to option 1 unless the machine genuinely must reboot unattended, and if it must, I would be clear in the documentation that the protection depends on a patched distro file that needs re-checking after every GRUB update.

#### Step 4 — Regenerate and verify

```bash
sudo update-grub
```

This runs `grub-mkconfig` and writes `/boot/grub/grub.cfg`. Then **verify that your directives actually landed** — do not assume:

```bash
sudo grep -E 'superusers|password_pbkdf2' /boot/grub/grub.cfg
```

You should see both lines. If you see nothing, the usual causes are that `40_custom` lost its executable bit, or that the lines went in above the `exec tail -n +3 $0` line instead of below it. On the machine I used, that grep returns nothing, because no GRUB password is configured there — that is the "before" state.

**Harden the permissions on the generated file.** The hash now sits in `grub.cfg`, which is world-readable by default:

```bash
sudo chmod 600 /boot/grub/grub.cfg
```

PBKDF2 is not reversible, but a world-readable hash is an offline cracking target available to any local user — and the whole point of the password is to resist someone who already has some access. Be aware that `update-grub` may reset the mode when it rewrites the file, so re-check after kernel updates.

**One Ubuntu-specific trap.** Look at `/etc/default/grub` before you test. On the machine I used it contains:

```
GRUB_TIMEOUT_STYLE=hidden
GRUB_TIMEOUT=0
```

With those settings the menu is never displayed — GRUB boots the default entry immediately. Your password is configured and working, but you will never see a prompt, and it is easy to conclude the configuration failed. To test, set `GRUB_TIMEOUT_STYLE=menu` and `GRUB_TIMEOUT=5`, run `update-grub` again, and reboot. (Holding `Shift`, or pressing `Esc`, during boot also forces the menu on most systems.)

#### Step 5 — Test it

The assignment asks you to test by attempting to edit the GRUB menu without the password. Reboot, and at the menu:

1. Press `e` to edit the highlighted entry. You should be prompted for a username and password instead of getting the editor.
2. Press `Esc`, then `c` for a command line. Same prompt.
3. Enter a wrong password — you should be refused and returned to the menu.
4. Enter the correct username and password, and confirm the editor opens.
5. If you marked the default entry `--unrestricted`, confirm that simply pressing Enter still boots without any prompt. This is the check people skip, and it is the one that catches the locked-out-server mistake.

Capture the prompt for your report. A photograph of the screen is legitimate evidence here — this is one of the few things in this module that genuinely cannot be captured as terminal output, because it happens before any terminal exists.

**Keep a recovery path open while testing.** Have a live USB available, or take a VM snapshot first. A mistyped hash or a malformed `40_custom` can leave you unable to boot or unable to authenticate, and recovery then means booting external media and editing the file from there.

#### The threat model, stated honestly

A GRUB password **does** stop:

- Editing kernel command lines at boot — `init=/bin/bash`, `systemd.unit=rescue.target`, and the rest of the family.
- Dropping to the GRUB command prompt to chainload or inspect devices.
- Booting a recovery or single-user entry, if that entry is left superuser-only.

A GRUB password **does not** stop:

- **Booting other media.** A live USB bypasses GRUB entirely. Only a firmware password plus a locked boot order addresses this — see Assignment 1.
- **Reading an unencrypted disk.** Remove the drive, connect it elsewhere, read everything. GRUB is not running and is irrelevant. Only full disk encryption addresses this — see Assignment 2.
- **Firmware-level reset.** Many machines will clear firmware settings when the CMOS battery is removed or a jumper is shorted. GRUB's configuration survives, but the firmware protections around it may not.
- **Modification of `grub.cfg` itself.** On the classic layout `/boot` is unencrypted, so an attacker who can write to that partition — by booting other media — can simply delete your `password_pbkdf2` line. The GRUB password protects the menu at runtime; it does not protect its own configuration at rest.
- **Anything after boot.** Once the system is up, GRUB has no further role.

So the control is only meaningful **alongside full disk encryption and a firmware password.** FDE stops the disk being read directly; the firmware password stops the boot order being changed to sidestep GRUB; the GRUB password stops the one remaining path, which is editing the legitimate boot entry. Any one of the three on its own is largely theater. This is also why the GRUB manual's framing — that physical access generally means game over, and this is for kiosks — is the right starting assumption rather than pessimism.

#### What to document

Include: the generated hash format with the iteration count you chose and why you raised it; the exact content you added to `40_custom` with the hash redacted; an explanation of why it goes there and not in `grub.cfg`; your decision on `--unrestricted` and the reasoning about unattended boot; the `update-grub` output and the verification grep; the test results for all five checks above; and the threat model section in your own words. The last item is what demonstrates understanding rather than transcription.

---

## Quiz: Boot Process Security

#### Question 1 — What is the purpose of Secure Boot in the UEFI firmware settings?

Secure Boot makes the firmware verify a cryptographic signature on each piece of software in the boot chain before transferring control to it. The firmware holds a hierarchy of keys — the Platform Key, the Key Exchange Keys, an allow-list database (`db`) and a revocation database (`dbx`) — and will execute a bootloader only if it is signed by a trusted key or its hash is explicitly listed. That bootloader in turn verifies the kernel, and the kernel verifies its modules, so trust is chained from firmware up into the running system.

Its purpose is to defeat **bootkits and rootkits that install themselves below the operating system.** Such malware is otherwise extremely powerful, because it runs before any of the OS's defenses exist and therefore controls the environment those defenses run in. By moving the first trust decision into firmware — where software running on the OS cannot reach it — Secure Boot ensures that a tampered bootloader or kernel fails to start at all, rather than booting silently compromised.

On Ubuntu this works through a **shim** signed by the Microsoft third-party UEFI CA, which is present in `db` on virtually all consumer hardware; the shim carries Canonical's certificate and verifies GRUB, which verifies the kernel. Enabling Secure Boot also causes Ubuntu's kernel to enter `integrity` lockdown, which blocks the routes by which even root could modify the running kernel — because verifying a kernel at boot is pointless if it can be rewritten a second later.

Two limits belong in a complete answer. Secure Boot provides **integrity, not confidentiality** — it does not encrypt anything, and an unencrypted disk remains fully readable to anyone who removes it. And a validly signed component can still be vulnerable: the 2020 BootHole flaw (CVE-2020-10713) was arbitrary code execution in a correctly signed GRUB, and the remedy was mass revocation through `dbx`, which is why keeping firmware revocation lists updated is part of making Secure Boot mean anything.

#### Question 2 — Describe the benefits of Full Disk Encryption.

Full Disk Encryption protects **data at rest**. Every block on the encrypted volume — the operating system, configuration, logs, credentials, and user data — is unreadable without the key, so possession of the hardware does not confer access to its contents.

The concrete benefits:

- **It defeats physical theft and disk removal.** This is the main one. An attacker who steals a laptop, pulls a drive, or recovers a disk from a skip gets ciphertext. Every file permission and access control the OS enforces is irrelevant once someone can read the disk directly without booting it, and FDE is the only thing that covers that gap.
- **It makes decommissioning tractable.** Securely erasing a modern SSD is genuinely difficult because of wear levelling and over-provisioning — overwriting logical blocks does not reliably reach every physical cell. If the disk was encrypted from the start, destroying the key makes the data unrecoverable without touching the data at all. With LUKS this is what `cryptsetup erase` does, and it takes seconds rather than hours.
- **It covers everything, not just selected files.** Per-file encryption always leaks: temporary files, swap, hibernation images, logs, thumbnails, and database scratch space all tend to contain fragments of the data you meant to protect. Encrypting the whole volume removes the need to guess where those copies are.
- **It is transparent once unlocked.** Decryption happens in the kernel's `dm-crypt` layer, so applications are unaffected and no user behavior has to change. A control nobody has to remember to use is a control that keeps working.
- **It supports regulatory and contractual obligations**, which commonly treat the loss of an encrypted device differently from the loss of an unencrypted one.
- **With LUKS specifically**, the design separates the master key from your passphrase: the master key is stored in the header, encrypted under keys derived from one or more passphrases held in keyslots. This is what allows multiple passphrases per volume, passphrase changes without re-encrypting the data, and revoking one credential without disturbing others.

The limits that a good answer states. FDE protects data **at rest only** — once the system is booted and the volume unlocked, files are as readable as on any unencrypted machine, so it does nothing against malware or a logged-in attacker. In the classic layout `/boot` and the EFI System Partition remain unencrypted, which leaves the "evil maid" route open: an attacker with brief physical access can modify the initramfs to capture the passphrase, which is closed by combining FDE with Secure Boot, a signed unified kernel image, and TPM measured boot. And the **LUKS header is a single point of failure** — if it is destroyed, all data is permanently lost with no recovery whatsoever, which makes `cryptsetup luksHeaderBackup` an operational necessity rather than a nicety.

#### Question 3 — How does setting a password on GRUB enhance system security?

It closes the gap between the firmware handing over control and the operating system's own authentication starting. Without it, the boot menu is an unauthenticated root shell waiting to happen: anyone at the console can press `e`, append `init=/bin/bash` or `systemd.unit=rescue.target` to the kernel command line, and boot directly to a root prompt with no password requested and no login recorded. Pressing `c` gives a GRUB command prompt with comparable power.

Setting `superusers` in `/etc/grub.d/40_custom`, with a `password_pbkdf2` hash generated by `grub-mkpasswd-pbkdf2`, restricts menu editing, the GRUB command line, and single-user or recovery entries to an authenticated GRUB user. The password is stored as a PBKDF2 hash rather than in clear text, and the configuration goes in `/etc/grub.d/` rather than `grub.cfg` because the latter is regenerated by `update-grub` on every kernel update.

So the enhancement is specific: it prevents an attacker with console access from using the bootloader's legitimate features to obtain privileged access while bypassing the operating system entirely.

But the honest answer has to include the scope, because this control is widely overestimated. A GRUB password **does not** prevent booting from a USB stick or other external media, which bypasses GRUB altogether. It does not prevent removing the disk and reading it on another machine. It does not protect its own configuration file, since `/boot` is unencrypted in the classic layout and an attacker who boots other media can simply delete the password line. And on many machines, firmware settings can be reset physically.

It is therefore only meaningful as part of a layered configuration: **full disk encryption** so the disk cannot be read directly, a **firmware password with a locked boot order** so external media cannot be used to sidestep GRUB, and then the **GRUB password** to close the remaining path of editing the legitimate boot entry. The GRUB manual itself makes this point, observing that for most systems anyone with physical access "has a variety of other ways to gain full access" and positioning bootloader authentication as appropriate for kiosk-style deployments. Any one of these three controls deployed alone provides very little; together they make console access substantially harder to turn into data access.

---

Checked on Ubuntu 26.04 LTS (kernel 7.0.0-48-generic, GRUB 2.14-2ubuntu2) in January 2027. Verified by execution: `grub-mkpasswd-pbkdf2` and its real output format and option list, that the default iteration count is 10000 and that `-c` changes it, the unmodified contents of `/etc/grub.d/40_custom`, the absence of any `superusers`, `password`, or `unrestricted` handling in `/etc/grub.d/00_header` and `10_linux`, the absence of those directives in the current `/boot/grub/grub.cfg`, and the `GRUB_TIMEOUT_STYLE=hidden` / `GRUB_TIMEOUT=0` settings in `/etc/default/grub`. The `superusers`, `password_pbkdf2`, `--unrestricted`, and `--users` semantics and the quoted passages are taken verbatim from the GNU GRUB manual installed on this system (`info -f grub -n 'Authentication and authorisation'`). **Not executed:** `update-grub` was not run and no GRUB password was installed on this machine, since that modifies boot configuration on a working dual-boot system; the reboot-time prompts in Step 5 are described from the manual's documented behavior.
