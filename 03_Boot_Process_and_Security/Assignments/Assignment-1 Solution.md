### Secure Boot Configuration

#### Being honest about what this assignment can and cannot be

The assignment asks you to enable and configure Secure Boot in your system's UEFI settings and document the steps. There is a problem with writing that up as a step-by-step walkthrough, and it is better to state it than to paper over it:

1. **Enabling Secure Boot is a firmware-menu action that cannot be scripted.** There is no command that turns it on from inside a running Linux system. It happens in a vendor's setup utility, before any operating system is loaded, and it is deliberately out of reach of software — if the OS could enable or disable Secure Boot, Secure Boot would be worthless.
2. **The menu differs on every machine.** The key to enter setup, the name of the menu ("Boot", "Security", "Authentication"), and whether the option is even exposed all vary by vendor and model.
3. **Most virtual machines cannot do it.** If you are working in the VirtualBox VM from module 02, there may be no Secure Boot option at all.

So a fabricated BIOS walkthrough would be worth nothing. What follows instead is: what you can genuinely verify from inside a running Ubuntu system, how Ubuntu's signature chain actually works, the firmware steps described honestly as documentation rather than as something I executed, and — the part the lectures do not cover — what Secure Boot does *not* protect against.

#### Step 1 — Find out whether Secure Boot is on

The tool is `mokutil`, which ships on Ubuntu by default (version 0.7.2 on the machine I used):

```bash
mokutil --sb-state
```

On my machine this prints:

```
SecureBoot disabled
```

On a machine with it enabled you get `SecureBoot enabled`. If the system was booted in legacy BIOS mode, or the firmware exposes no Secure Boot support, you instead get an error about EFI variables being unavailable — which is itself the answer: there is no Secure Boot to report on.

First, confirm you booted via UEFI at all, because on a BIOS/MBR system none of the rest applies:

```bash
ls /sys/firmware/efi
```

If that directory exists you booted in UEFI mode. If it does not, you booted legacy, and no Secure Boot configuration is possible until you reinstall in UEFI mode. You can also check the firmware's bit width:

```bash
cat /sys/firmware/efi/fw_platform_size
```

which reads `64` on my machine.

#### Step 2 — Read the EFI variable directly

`mokutil` is a convenience wrapper. The authoritative source is the firmware variable itself, and reading it directly is worth doing once so you know where the answer actually lives:

```bash
ls /sys/firmware/efi/efivars/ | grep -E 'SecureBoot|SetupMode'
```

```
SecureBoot-8be4df61-93ca-11d2-aa0d-00e098032b8c
SetupMode-8be4df61-93ca-11d2-aa0d-00e098032b8c
```

That trailing UUID is the EFI global variable GUID and is the same on every machine. Read the value:

```bash
od -An -t u1 /sys/firmware/efi/efivars/SecureBoot-8be4df61-93ca-11d2-aa0d-00e098032b8c
```

On my machine:

```
   6   0   0   0   0
```

Read that carefully, because the layout trips people up. The **first four bytes are EFI variable attributes**, not data. The **fifth byte is the value**: `0` means Secure Boot is off, `1` means on. Here the attributes are `6 0 0 0` (non-volatile and runtime-accessible flags) and the value is `0` — consistent with what `mokutil` reported.

`SetupMode` is the companion variable and also reads `0` here. `SetupMode` is `1` when the firmware's key hierarchy has been cleared and it will accept new keys without authentication; `0` means it is in user mode with a Platform Key installed. If you ever intend to enroll your own keys, `SetupMode` is the variable that tells you whether the firmware will currently let you.

While you are in that directory, the rest of the key hierarchy is visible too:

```bash
ls /sys/firmware/efi/efivars/ | grep -E '^(PK|KEK|db|dbx)-'
```

which shows `PK-`, `KEK-`, `db-`, and `dbx-` variables. Those four are the whole trust model, and the next section explains them.

#### Step 3 — Understand the chain you are turning on

This is the part that makes the assignment worth doing, and the [BIOS and UEFI](../Lectures/01_BIOS_and_UEFI.md) and [Security in the Boot Process](../Lectures/04_Security_in_the_Boot_Process.md) lectures introduce it without showing the mechanics.

**The firmware key hierarchy.** Four variable sets, in descending authority:

- **PK (Platform Key)** — the root. One key, held by the hardware vendor. It authorizes changes to KEK.
- **KEK (Key Exchange Key)** — keys permitted to update the signature databases. Typically contains the vendor's key and Microsoft's.
- **db (signature database)** — the allow-list. An EFI binary may run if it is signed by a key in `db` or if its hash is listed there.
- **dbx (forbidden signature database)** — the deny-list, and the part people forget. Revocation lives here. When a signed bootloader turns out to be vulnerable, it is not unsigned — its hash is added to `dbx` so firmware refuses it.

**Where Ubuntu fits.** Ubuntu's chain exists because almost no consumer machine ships with Canonical's key in `db`; what it ships with is Microsoft's. So Ubuntu uses a **shim**:

1. Firmware verifies **shim** against `db`. Shim is signed by the Microsoft third-party UEFI CA, which is why it runs on hardware that has never heard of Ubuntu.
2. Shim carries Canonical's certificate internally and verifies **GRUB** against it.
3. GRUB verifies the **kernel**.
4. The kernel verifies **kernel modules** against its built-in and MOK-held keys.

You can confirm the pieces are installed:

```bash
dpkg -l | grep -E 'shim-signed|grub-efi-amd64-signed|secureboot-db'
```

On my machine: `shim-signed 1.59+15.8-0ubuntu2`, `grub-efi-amd64-signed 1.215+2.14-2ubuntu1`, and `secureboot-db 1.9build2`. The `-signed` suffix is the point — these are builds Canonical has signed, as opposed to the plain `grub-efi-amd64` package, which is not.

The kernel's end of the chain is visible in the boot log:

```bash
sudo dmesg | grep -i 'secure boot'
```

which on my machine shows a series of lines like:

```
Loaded X.509 cert 'Canonical Ltd. Secure Boot Signing: 61482aa2...'
```

Those are the certificates the running kernel will accept module signatures against. They are loaded whether or not Secure Boot is currently enabled; enabling it is what makes the kernel *enforce* them.

**The MOK, and why it exists.** The chain above has an obvious problem for real users: if only Canonical-signed modules load, then VirtualBox's kernel modules, NVIDIA's proprietary driver, and anything else built locally by DKMS will not work. The answer is the **Machine Owner Key** — a locally generated key you enroll into shim's own key list, so shim trusts your signatures in addition to Canonical's. Those are the `MokList` variables visible in `efivars`.

```bash
mokutil --list-enrolled
mokutil --import /path/to/MOK.der
```

Enrolling is deliberately awkward, and the awkwardness is the security property. `mokutil --import` does not enroll the key; it stages a request and asks for a one-time password. On the next boot, shim hands control to **MokManager**, which asks a physically present human to confirm the enrollment and type that password. Software alone cannot complete it. That is precisely the protection — malware that gains root cannot quietly add its own signing key, because the final confirmation requires someone at the keyboard.

`mokutil --help` lists the rest of the surface, including `--list-new`, `--delete`, `--test-key`, and `--disable-validation`.

#### Step 4 — Enabling it in firmware (from documentation, not executed)

I did not perform these steps while writing this file: the machine I used boots a dual-boot configuration I am not willing to reset the key hierarchy on, and in any case the menu layout would only describe one vendor's firmware. Described generically:

1. **Confirm the OS is installed in UEFI mode first** (`ls /sys/firmware/efi`). Enabling Secure Boot on a machine whose Linux was installed in legacy BIOS mode will produce an unbootable system, because there is no signed EFI bootloader to verify.
2. **Reboot and enter firmware setup.** The key is vendor-specific — commonly `F2`, `Del`, `F10`, or `Esc`, shown briefly during POST. From Ubuntu you can also request it directly: `systemctl reboot --firmware-setup`.
3. **Find the Secure Boot option**, usually under Boot, Security, or Authentication. If it is greyed out, it is almost always because the firmware is in legacy/CSM mode — switch to pure UEFI first.
4. **If keys were previously cleared**, restore factory keys. A machine in Setup Mode with no PK cannot enforce anything.
5. **Set Secure Boot to Enabled**, save, and exit.
6. **Set a firmware administrator password** in the same session. Without it, anyone who can reach this menu can simply switch Secure Boot back off, and everything you just configured is undone in thirty seconds. This step is not optional in any real threat model.
7. **Disable booting from external media**, or at least move it below the internal disk and require the admin password to override. Secure Boot verifies what boots; it does not stop a different signed OS from booting.
8. **Reboot into Ubuntu and verify** with `mokutil --sb-state`, which should now say `SecureBoot enabled`.

On a practice VM, the realistic route is QEMU/KVM with an OVMF firmware image built with Secure Boot support and a writable per-VM variable store. VirtualBox's support is more limited, which is a reason to prefer a KVM-based VM for this module — as noted in the module 02 Assignment 1 solution.

#### Step 5 — The effect you can observe afterwards

One consequence worth checking, because it demonstrates that Secure Boot changes the running kernel's behavior rather than only the boot sequence:

```bash
cat /sys/kernel/security/lockdown
```

On my machine, with Secure Boot disabled, this reads:

```
[none] integrity confidentiality
```

The brackets mark the active mode. With Secure Boot enabled, Ubuntu's kernel automatically moves into `integrity` lockdown, which blocks the mechanisms by which root could otherwise modify the running kernel — unsigned module loading, writes to `/dev/mem`, certain kexec paths, and tracing interfaces that could patch kernel memory. The reasoning is that verifying the kernel at boot is pointless if root can rewrite it immediately afterwards. I observed the `none` state here directly; the transition to `integrity` under Secure Boot is from Ubuntu's documented behavior, not something I could demonstrate on this machine without enabling Secure Boot.

#### How Secure Boot prevents unauthorized modification — and what it misses

The assignment's third instruction asks specifically how Secure Boot prevents unauthorized modifications to the boot process. The accurate answer has both halves.

**What it genuinely stops.** Every executable in the boot chain is verified against a key the firmware trusts before it is given control. An attacker who replaces GRUB on disk with a modified copy, or swaps the kernel for a patched one, or installs a bootkit in the EFI System Partition, produces a binary that no longer matches a trusted signature — and the firmware refuses to run it. The machine fails to boot instead of silently booting compromised. This specifically defeats the classic bootkit, which works by inserting itself *below* the operating system so that every defense the OS later deploys is already running inside an environment the attacker controls. Secure Boot moves the first trust decision down into firmware, where malware with mere root access cannot reach it.

**What it does not do, and these matter:**

- **It is not encryption.** Secure Boot verifies integrity, never confidentiality. Every byte on an unencrypted disk is readable by anyone who removes it, whether or not Secure Boot is enabled. It is complementary to full disk encryption, not a substitute — see Assignment 2.
- **It stops at the point the kernel hands off.** Once userspace is running, Secure Boot has no further say. A vulnerable web service or a malicious package is entirely outside its scope.
- **Anyone who reaches the firmware menu can disable it.** Hence the firmware password. Without one, Secure Boot is an inconvenience measured in seconds for anyone holding the machine.
- **It does not stop someone booting a different trusted OS.** A signed Windows installer or any signed live image passes verification perfectly well. If that image can read your disk, Secure Boot has not helped. Boot-order restrictions and disk encryption are what address this.
- **The trust anchor is a third party.** Most machines trust Microsoft's CA, and the reason Ubuntu boots at all is that Microsoft signed its shim. You are inheriting someone else's judgment about what is trustworthy.
- **Signed software can still be vulnerable.** This is the most important caveat. In 2020, the GRUB vulnerability known as **BootHole** (CVE-2020-10713) allowed arbitrary code execution through a buffer overflow in GRUB's parsing of its own configuration file — in a *correctly signed* GRUB. The signature was valid; the code was flawed. The remedy was mass revocation via `dbx` plus reissued binaries, which is why the `secureboot-db` package exists and why firmware revocation updates delivered through `fwupdmgr` are part of keeping Secure Boot meaningful. A revocation database that is never updated degrades quietly over time.
- **Measurement is a separate thing from verification.** Secure Boot answers "is this signed by someone I trust?" It does not record *what* booted. Attesting to the actual boot state requires TPM measured boot, with the PCR values that Assignment 2 uses for TPM-bound disk encryption.

The honest summary: Secure Boot raises the cost of a persistent pre-OS implant considerably, and it is worth enabling. It is one layer, it depends on a firmware password to mean anything against a physical attacker, and it needs full disk encryption beside it to protect data rather than just code.

#### What to document in your submission

State plainly whether your hardware or hypervisor supports Secure Boot, and if it does not, say so rather than inventing a walkthrough — that is a legitimate finding about your environment. Include the real output of `mokutil --sb-state`, the `efivars` listing, and the raw variable read, with the five-byte layout explained. Describe Ubuntu's shim chain and name the signed packages present on your system with their versions. Explain the MOK enrollment flow and why physical presence is required. Then close with the limitations section above, because it is what distinguishes understanding Secure Boot from having clicked an option.

---

Checked on Ubuntu 26.04 LTS (kernel 7.0.0-48-generic, mokutil 0.7.2, shim-signed 1.59+15.8-0ubuntu2, grub-efi-amd64-signed 1.215+2.14-2ubuntu1) in January 2027, on real UEFI hardware with Secure Boot currently **disabled**. Verified by execution: `mokutil --sb-state`, the presence and contents of `/sys/firmware/efi` and the `SecureBoot`, `SetupMode`, `PK`, `KEK`, `db`, and `dbx` EFI variables, the raw five-byte variable read, the installed signed-package versions, the Canonical certificate lines in `dmesg`, the available `mokutil` options, and the `[none] integrity confidentiality` lockdown state. Taken from documentation rather than executed: the firmware-menu steps, the MOK enrollment and MokManager prompt, the kernel's transition to `integrity` lockdown when Secure Boot is enabled, and the BootHole/`dbx` revocation account. `bootctl status` is referenced in some guides for this check but is not available on a stock Ubuntu GRUB system — it ships in the `systemd-boot` package, which is not installed here.
