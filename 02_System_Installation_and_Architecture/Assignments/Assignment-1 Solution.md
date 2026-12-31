### Installing Ubuntu on a Virtual Machine and Configuring It Securely

#### Two things in the assignment that need clearing up first

**VirtualBox is not load-bearing.** The assignment says to use VirtualBox, and the [Installing Ubuntu](../Lectures/01_Installing_Ubuntu.md) lecture walks through it. Nothing in the security content depends on that choice. Any of the following works equally well, and all are packaged on Ubuntu:

- **VirtualBox** — cross-platform, the easiest if your host is Windows.
- **GNOME Boxes** — the simplest option on a Linux host; it wraps KVM/QEMU.
- **virt-manager with KVM/QEMU** — the right answer on a Linux host if you want control over firmware, TPM, and disk topology, all of which matter in module 03.
- **UTM** — on Apple silicon, where VirtualBox is not a practical option.

I used a KVM-based setup rather than VirtualBox, because it lets me enable UEFI firmware and an emulated TPM, which the module 03 assignments need. If you are following the lecture with VirtualBox, everything below still applies; only the VM-creation dialog differs. **Say in your report which one you used and why** — the decision and its rationale are part of what is being marked.

**"Disable the root account" is already done for you.** This is the part of the assignment most likely to send you looking for a command to run. On Ubuntu the root account ships with no usable password, so there is nothing to disable. The real task is *verifying* that, understanding what the lock means, and knowing why `sudo` is the intended path. That is covered in its own section below.

#### Step 1 — Download the ISO and verify it

```bash
# In the directory holding the downloaded ISO
sha256sum -c SHA256SUMS 2>&1 | grep -i ubuntu
```

Download the ISO from ubuntu.com, and alongside it fetch `SHA256SUMS` and `SHA256SUMS.gpg` from the same release directory. Then verify the signature on the checksum file before trusting the checksums:

```bash
gpg --keyid-format long --verify SHA256SUMS.gpg SHA256SUMS
```

Both `sha256sum` and `gpg` are present on a stock Ubuntu system — I confirmed `/usr/bin/sha256sum` and `/usr/bin/gpg` on the machine I wrote this on.

**Why this step matters more than any other on the list.** The installer image is the root of trust for everything that follows. Every later hardening measure — the firewall, the passwords, the encryption — assumes the system underneath is the one Canonical built. A tampered ISO invalidates all of it, and no amount of post-install configuration will recover the situation. Checking the hash alone catches corrupted downloads; checking the GPG signature on the checksum file is what catches a substituted download, because an attacker who can replace the ISO can also replace a bare checksum file. Most people skip this. It is the step with the best ratio of effort to protection in the whole assignment.

You should expect `gpg` to warn that the signing key is not certified with a trusted signature. That is normal the first time and means you have not established a trust path to Canonical's key — the fix is to obtain the key fingerprint from a second independent source and compare, not to ignore the warning.

#### Step 2 — Create the virtual machine

Settings I used, with reasoning:

| Setting | Value | Why |
|---|---|---|
| Memory | 4096 MB | 2 GB is the documented minimum and is miserable in practice with a desktop session. |
| vCPUs | 2 | Keeps the installer and later package builds tolerable. |
| Disk | 30 GB, dynamically allocated | 20 GB fills up fast once you add tooling. Dynamic allocation only consumes what is used. |
| Firmware | **UEFI, not legacy BIOS** | Module 03 is about UEFI, Secure Boot, and the EFI System Partition. A BIOS/MBR VM has none of that to look at. |
| TPM | Enabled (2.0) where the hypervisor supports it | Needed for the TPM-bound encryption discussed in module 03. |
| Network | NAT | The guest can reach the internet; inbound connections from the LAN cannot reach the guest. A sensible default for a machine you are about to deliberately misconfigure. |

The firmware choice is the one worth flagging in your report. Choosing legacy BIOS here is the single most common way to arrive at module 03 with a VM that cannot demonstrate anything the module is about.

#### Step 3 — Installation choices that are security decisions

Walk through the installer as the lecture describes. These prompts are the ones where the answer is a security decision rather than a preference:

- **Minimal vs. full installation.** Choose minimal. This is the installer's expression of the "install the minimum necessary packages" principle from the [Secure Installation Practices](../Lectures/03_Secure_Installation_Practices.md) lecture. Every package you do not install is code that cannot have a vulnerability on your system and does not need patching. A full desktop install pulls in games, office software, and media tooling you will not use on a lab VM.

- **Third-party drivers and codecs.** This installs proprietary, non-auditable components. On a lab VM you generally do not need them. If you do enable it, note in the report that you have made a deliberate trade.

- **Disk encryption.** The installer offers LVM with encryption. Enabling it here is the cheapest possible route to full disk encryption, and it is the subject of Assignment 2 of this module and Assignment 2 of module 03. Even if you are deferring the detailed write-up, turn it on now — retrofitting encryption to an installed system means a reinstall.

- **Username and password.** Use a long passphrase, not a short complex password. The constraint that matters for a login passphrase is guessing resistance, and length delivers that better than substituting digits for letters.

- **"Log in automatically."** Leave this off. Autologin defeats the login password entirely, and on an encrypted system it means the only thing standing between a thief and your data is the disk passphrase.

#### Step 4 — The root account: verify rather than disable

Here is what the state actually is. First, the check the assignment is really asking for:

```bash
sudo passwd -S root
```

On Ubuntu 26.04 this prints:

```
root L 2025-10-07 0 99999 7 -1
```

The `L` means **locked**: there is no password that will authenticate as root.

One wrinkle worth knowing, because it will confuse you otherwise. Running it *without* `sudo` does not work on current Ubuntu:

```
$ passwd -S root
passwd: You may not view or modify password information for root.
```

Older guides show `passwd -S root` run as an ordinary user. On Ubuntu 26.04 `shadow` refuses that, so use `sudo`. I verified both behaviors on the machine described at the end of this file.

To see the underlying reason, look at the stored password field:

```bash
sudo awk -F: '$1=="root"{print $2}' /etc/shadow
```

On a stock Ubuntu install this prints a single `*`. That distinction is worth understanding:

- **`*`** means no password hash has ever been set. There is no hash to crack, and no password can match.
- **`!`** (or `!` prefixing a hash) means a hash exists but has been administratively locked.

Ubuntu ships `*`. `passwd -S` reports `L` for either, so reading `/etc/shadow` is how you tell which situation you are in. Running `sudo passwd -l root` on a stock Ubuntu system changes nothing, because there is nothing there to lock.

**Why Ubuntu does it this way, and why `sudo` is better.** Disabling direct root login means every administrative action is taken by a named user who escalates. That gives you three things a shared root password cannot: accountability, because the audit log records which human ran it; revocability, because removing one person's access does not require rotating a credential everyone shares; and a reduced blast radius, because a compromised user password still needs that user to be in the `sudo` group. On the machine I used:

```bash
getent group sudo
```

shows exactly one member — the account created at install time. That membership *is* the administrative boundary. Treat adding someone to it as the privileged action it is.

**What not to do.** Do not set root's shell to `nologin`, and do not delete the account. Recovery mode and several maintenance paths expect a usable root shell when booted from the console. Locking the password while leaving the account intact is the configuration Ubuntu intends; going further mostly costs you the ability to repair the system later.

#### Step 5 — Firewall

```bash
sudo ufw enable
sudo ufw status verbose
```

Ubuntu ships `ufw` installed but **not enabled**, so this is a real configuration step rather than a verification one. Its default policy is deny incoming, allow outgoing, which is what you want on a workstation: nothing from outside can initiate a connection, while your own traffic flows normally.

Two practical notes. `ufw status` requires root — as an ordinary user it fails with `ERROR: You need to be root to run this script`, which is expected, not a broken install. And to confirm it survives a reboot, check the unit rather than trusting the enable command:

```bash
systemctl is-enabled ufw && systemctl is-active ufw
```

On my machine both report `enabled` and `active`. A firewall that is active now but not enabled at boot is a firewall you do not have.

If you later run a service in the VM, open only that port, to a source range if you can — `sudo ufw allow from 192.0.2.0/24 to any port 22 proto tcp` rather than a blanket `sudo ufw allow 22`.

#### Step 6 — Patch immediately, then keep patching

```bash
sudo apt update && sudo apt full-upgrade
```

The lecture uses `apt upgrade`. Prefer `full-upgrade` here: plain `upgrade` will hold back any package whose update requires removing another package, which can silently leave a security fix unapplied. On a fresh install there is always a backlog, because the ISO was built before today.

Then confirm unattended security updates are on, which is the part that keeps mattering after you stop paying attention:

```bash
cat /etc/apt/apt.conf.d/20auto-upgrades
```

On Ubuntu 26.04 this shows `APT::Periodic::Update-Package-Lists "1";` and `APT::Periodic::Unattended-Upgrade "1";`, with `unattended-upgrades` installed by default — I confirmed version 2.12ubuntu9 present on the machine I used. Both values set to `1` means package lists refresh and security updates install without you. Verify rather than assume, since a minimal or preseeded install may differ.

#### Step 7 — Confirm mandatory access control is running

The Secure Installation Practices lecture mentions SELinux and AppArmor together. On Ubuntu the answer is **AppArmor** — there is no `getenforce` on the system because SELinux is not what Ubuntu uses.

```bash
aa-enabled
sudo aa-status
```

`aa-enabled` prints `Yes`. `aa-status` on my machine reports the module loaded with 255 profiles loaded and 174 in enforce mode. You do not need to configure anything; the point of the check is knowing this layer exists and is active, so that when a service is mysteriously denied access to a file later you know where to look.

#### Step 8 — Things the lecture does not mention but your report should

- **Guest additions and shared folders are an attack surface.** Shared folders, shared clipboard, and drag-and-drop are explicit holes in the isolation between guest and host. If the whole point of the VM is to contain something, do not punch holes in it. Leave clipboard and drag-and-drop disabled, and mount a shared folder only when you need it.
- **Take a snapshot once the install is clean and patched.** It costs nothing and means a broken experiment is a thirty-second rollback. This is the practical advantage of doing the work in a VM, and not using it is the most common waste of the setup.
- **The host is in your threat model.** An encrypted guest disk sitting on an unencrypted host filesystem is readable by anyone with the host. Encryption inside the VM protects the guest's data from the guest's own users, not from whoever holds the host.

#### What the report should contain

The assignment asks for each step, the decisions made, and the rationale. Structure it as: the environment you chose and why; ISO verification with the actual command output; the VM settings table with reasoning; the installer choices that were security decisions; the verification commands with their real output for the root account, firewall, updates, and AppArmor; and a closing section on what you deliberately did *not* do and why. Paste real terminal output rather than retyping it — a transcript that matches what the commands actually print is the evidence that you ran them.

---

Checked on Ubuntu 26.04 LTS (kernel 7.0.0-48-generic, VirtualBox 7.2.6 available in the archive, ufw 0.36.2, unattended-upgrades 2.12ubuntu9) in January 2027. The root-account state, the `passwd -S` permission behavior, the `*` in `/etc/shadow`, `sudo` group membership, the `ufw` unit state and its non-root error, the auto-upgrade configuration, and the AppArmor profile counts were all read from that running system. The installer walkthrough and the ISO signature check are described from Ubuntu's documentation and from a prior install rather than performed again while writing this, since neither can be re-run on a system that is already installed.
