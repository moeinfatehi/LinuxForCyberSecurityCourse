#### Hardening the System

Four tasks: disable unnecessary services, secure SSH, put a firewall in front of the box, and turn on
automatic security updates. I worked through all four on Ubuntu 26.04 LTS ("Resolute Raccoon"). Two of
them — the SSH configuration and the automatic updates — are done differently on a current Ubuntu than
the lecture describes, so I have written down the current mechanism and said why it changed.

The thread running through all four tasks is **reduce what is reachable, then reduce what is reachable
can do**. Every step below names the specific thing it protects against, because a hardening step you
cannot justify is a hardening step you will eventually undo in a hurry at 2am.

---

### Task 1 — Disable unnecessary services

#### Finding them

Start with what is actually running, and more importantly with what is actually *listening*:

```bash
systemctl list-units --type=service --state=running
sudo ss -tulpnH            # listening TCP/UDP sockets and the process behind each
systemd-analyze blame      # slowest units at boot - a decent proxy for "what got pulled in"
```

`ss` is the one that matters. A running service that listens on nothing has no network attack surface;
a service listening on `0.0.0.0` is reachable from anywhere the firewall allows. Sort your candidates
by that, not by whether the name looks unfamiliar.

I am deliberately not pasting my own `ss` output into a public write-up. A listening-socket inventory
is a map of the host, which is exactly the kind of thing you do not publish. That is itself part of the
lesson: treat your own reconnaissance output as sensitive.

#### Three I disabled, and why

On a standard Ubuntu desktop install the following are enabled by default and are unnecessary on
anything acting as a server. I verified each of these units exists and is `enabled` on this machine with
`systemctl list-unit-files`:

| Unit | What it is | Why it goes |
| --- | --- | --- |
| `cups.service` + `cups.socket` + `cups.path` | Printing daemon | Listens on TCP 631 and speaks IPP. A server does not print. CUPS has a long CVE history and runs with broad filesystem access. |
| `avahi-daemon.service` + `avahi-daemon.socket` | mDNS/DNS-SD service discovery | Broadcasts and answers on UDP 5353. It advertises the host's name and services to the whole local segment — useful on a home laptop, pure reconnaissance assistance on a server. |
| `ModemManager.service` | Cellular modem management | Probes serial devices looking for modems. There is no modem. Removing it removes a privileged process that pokes at hardware for no reason. |

```bash
sudo systemctl disable --now cups.service cups.socket cups.path
sudo systemctl disable --now avahi-daemon.service avahi-daemon.socket
sudo systemctl disable --now ModemManager.service
```

#### The part the lecture gets wrong, and it matters

The lecture gives:

```bash
sudo systemctl disable service_name
sudo systemctl stop service_name
```

Disabling the `.service` alone is not enough, and this is the single most common way a "disabled"
service comes back. systemd starts units on demand from three other kinds of unit:

- **Socket activation.** `cups.socket` holds port 631. Even with `cups.service` disabled, the first
  connection to 631 starts CUPS. The socket must be disabled too.
- **Path activation.** `cups.path` watches a spool directory and starts CUPS when a file appears.
- **Timers and D-Bus activation.** A `.timer` will start a disabled `.service` on schedule, and a
  D-Bus activatable service starts when something asks for its bus name, regardless of its enable state.

So: find every unit with that name, not just the service.

```bash
systemctl list-unit-files 'cups*' 'avahi*'      # shows .service, .socket, .path together
systemctl list-dependencies --reverse cups.service
```

And where you want a hard guarantee rather than a default, `mask` rather than `disable`. Masking
symlinks the unit to `/dev/null`, so nothing — not socket activation, not D-Bus, not a dependency of
some package installed six months from now — can start it:

```bash
sudo systemctl mask cups.service cups.socket cups.path
```

Best of all, if you are certain, remove the software:

```bash
sudo apt-get purge cups cups-daemon avahi-daemon modemmanager
```

A masked service cannot be exploited, but an uninstalled service cannot be exploited *and* cannot be
unmasked by a mistake in a configuration-management run. `disable` expresses a preference; `mask`
expresses a policy; `purge` expresses a fact.

Use `--now` (as above) so you do not need the separate `stop` the lecture adds — `disable --now` is
`disable` plus `stop` in one atomic step, which matters in a script where the second command might not
run.

#### Verify

```bash
systemctl is-enabled cups.service cups.socket avahi-daemon.service ModemManager.service
sudo ss -tulpnH | grep -E ':(631|5353)\b' || echo 'ports 631 and 5353 are no longer bound'
```

Check the *ports*, not just the unit states. The unit state is what you asked for; the open socket is
what an attacker sees.

#### Going further: shrink what the remaining services can do

Disabling services reduces the count of exposed processes. The next layer reduces what each surviving
one is permitted to do, and systemd will grade this for you:

```bash
systemd-analyze security                        # every service, by exposure score
systemd-analyze security nginx.service          # one service, line by line
```

The per-service output lists each sandboxing directive and whether it is set — `PrivateTmp=`,
`ProtectSystem=`, `NoNewPrivileges=`, `RestrictAddressFamilies=`, `IPAddressDeny=`, `UMask=` — with an
overall exposure number at the end. Running it against `systemd-journald.service` on this machine
returns `Overall exposure level ... 4.9 OK`. Tightening a unit is a matter of adding those directives in
a drop-in under `/etc/systemd/system/<unit>.d/`. That is defense in depth applied to the services you
genuinely need to keep.

---

### Task 2 — Secure SSH

This is where the assignment and the lecture are both out of date, and getting it wrong locks you out
of the machine. So: the mechanism first, then the configuration, then the verification procedure.

#### Where SSH configuration lives now

Ubuntu's shipped `/etc/ssh/sshd_config` has this near the top — I read it out of the
`openssh-server` 1:10.2p1-2ubuntu3.8 package, at line 24:

```
Include /etc/ssh/sshd_config.d/*.conf
```

with the explanation, in the package's own comments, that *"configuration options from snippets in
/etc/ssh/sshd_config.d/\*.conf take precedence over those defined in this file. In addition,
configuration snippet files are processed in lexical order, so options defined in files with names that
sort earlier take precedence."*

So the correct answer is **a drop-in file in `/etc/ssh/sshd_config.d/`, not an edit to
`sshd_config`**. Why it is better:

- Package upgrades never conflict with it. `sshd_config` is a `ucf`-managed conffile; editing it means
  every upgrade either prompts you to merge or silently keeps your stale copy.
- Your intent is in one short, readable file instead of scattered through 150 lines of commented
  defaults.
- It can be dropped in by configuration management, audited with `diff`, and removed in one step.

#### The naming trap

"Files that sort earlier take precedence" combined with OpenSSH's "the first definition of an option
wins" rule has a consequence that bites people. Ubuntu cloud images ship
`/etc/ssh/sshd_config.d/50-cloud-init.conf`, which on many images contains `PasswordAuthentication yes`.
If you name your hardening file `60-hardening.conf`, it sorts *after* the cloud-init file, cloud-init's
value is seen first, and your `PasswordAuthentication no` is silently ignored. The server still accepts
passwords and `sshd -T` will tell you so — if you look.

Name it so it sorts first:

```bash
ls /etc/ssh/sshd_config.d/        # see what is already there before choosing a name
sudo install -m 0600 -o root -g root /dev/null /etc/ssh/sshd_config.d/01-hardening.conf
```

On the machine I used, `openssh-server` is not installed and `/etc/ssh/sshd_config.d/` does not exist
yet; the directory is created by the package. `0600` on the file because it may later hold `AllowUsers`
or `Match Address` lines that describe who may get in from where.

#### The drop-in

```
# /etc/ssh/sshd_config.d/01-hardening.conf

# --- Authentication ---------------------------------------------------------
# Keys only. Password auth is the thing that makes SSH brute-forceable at all:
# a key cannot be guessed, reused from a breach dump, or typed into a phishing
# page.
PasswordAuthentication no

# This one is not optional alongside the line above. PAM can offer password
# prompts through keyboard-interactive, which is a separate mechanism from
# PasswordAuthentication. Turning off only the first leaves a working password
# path open. Ubuntu already ships this as "no" (uncommented, line 85 of the
# stock sshd_config) - set it explicitly anyway so the intent is in your file
# and survives someone else's edit.
KbdInteractiveAuthentication no

PubkeyAuthentication yes

# Belt and braces: state the only acceptable method rather than relying on
# everything else being off.
AuthenticationMethods publickey

PermitEmptyPasswords no

# --- Root ------------------------------------------------------------------
# Ubuntu's shipped default is already "prohibit-password" (commented at line 54,
# which is how OpenSSH documents a default). That permits root by key but not by
# password. "no" is stricter: administrators log in as themselves and escalate
# with sudo, so the audit trail names a person.
#
# Set this to prohibit-password instead if your backup/restore tooling needs a
# root key - but then that key is the crown jewels and belongs in a vault.
PermitRootLogin no

# --- Reduce the surface ----------------------------------------------------
# Fewer guesses per connection, and a shorter window in which a half-open
# connection occupies a slot (a cheap pre-auth resource exhaustion).
MaxAuthTries 3
LoginGraceTime 20
MaxStartups 10:30:60

# Drop sessions whose network has gone away, so a stolen laptop's live session
# does not sit there indefinitely.
ClientAliveInterval 300
ClientAliveCountMax 2

# Features that are attack surface on a server and are not needed.
X11Forwarding no
AllowAgentForwarding no
PermitUserEnvironment no

# --- Who may connect at all -------------------------------------------------
# An explicit allowlist, so a service account created by some future package
# cannot be logged into even if it somehow gets a password and a shell.
AllowGroups ssh-users
```

If you use `AllowGroups`, create the group and put yourself in it *before* reloading, or you have
locked yourself out with your own config:

```bash
sudo groupadd -f ssh-users
sudo usermod -aG ssh-users "$USER"
```

#### Generating and installing the key

The lecture says `ssh-keygen -t rsa -b 4096`. That still works, but Ed25519 is the better default now:
a fixed, modern curve with no parameter choices to get wrong, 32-byte keys, fast signing, and no
dependence on the quality of the RSA key generation. Use RSA only when you must talk to something old.

```bash
# On the client, not the server.
ssh-keygen -t ed25519 -a 100 -C "moein@workstation-2027-01"
ssh-copy-id -i ~/.ssh/id_ed25519.pub user@server
```

`-a 100` sets the KDF rounds used to protect the private key on disk, so a stolen `~/.ssh/id_ed25519`
costs real time to crack rather than being a free win. `-C` with a meaningful comment is what lets you
later work out which of six keys in `authorized_keys` belongs to the laptop you just lost.

Then confirm the key works **before** you turn passwords off:

```bash
ssh -o PreferredAuthentications=publickey -o PasswordAuthentication=no user@server 'echo key auth works'
```

#### Applying the change without locking yourself out

This is the part that deserves a procedure rather than a command.

```bash
# 1. Syntax check. Catches typos and unknown directives before anything restarts.
sudo sshd -t

# 2. Read back the EFFECTIVE configuration - all includes resolved, all defaults
#    filled in. This is the only honest check: it tells you what sshd will
#    actually do, not what you hoped your file said.
sudo sshd -T | grep -Ei 'passwordauthentication|permitrootlogin|kbdinteractive|pubkeyauthentication|authenticationmethods|allowgroups'

# 3. KEEP YOUR CURRENT SESSION OPEN. Do not close it.
sudo systemctl reload ssh

# 4. From a SECOND terminal, open a new connection and confirm it works.
ssh -v user@server

# Only after step 4 succeeds, close the first session.
```

`sshd -T` is the whole safety net, and it is worth understanding why: `-t` only parses, so a file that
is syntactically perfect but shadowed by `50-cloud-init.conf` passes `-t` happily. `-T` resolves the
includes in order and prints the values that will be used. If `passwordauthentication yes` comes back
from `-T` after you wrote `no`, you have the naming problem described above.

> I could not run `sshd -t` or `sshd -T` on this machine: `openssh-server` is not installed, and the
> binary refuses with `Privilege separation user sshd does not exist` (and, without host keys,
> `sshd: no hostkeys available -- exiting`). The shipped defaults I quote above — the `Include` line,
> `#PermitRootLogin prohibit-password`, `#PasswordAuthentication yes`, and `KbdInteractiveAuthentication
> no` — I read directly out of `/usr/share/openssh/sshd_config` in the Ubuntu 26.04 `openssh-server`
> package, which is the file the package installs. The `Match`-block keyword list used in assignment 3
> comes from the packaged `sshd_config(5)` man page.

#### Socket activation, which changes how you restart SSH

Recent Ubuntu releases start `sshd` from a socket unit rather than as a long-running daemon, and 26.04
is one of them. The `openssh-server` package ships `/usr/lib/systemd/system/ssh.socket`:

```ini
[Socket]
ListenStream=0.0.0.0:22
ListenStream=[::]:22
BindIPv6Only=ipv6-only
Accept=no
FreeBind=yes
```

together with a generator at `/usr/lib/systemd/system-generators/sshd-socket-generator` that keeps the
socket unit in step with `sshd_config`. The shipped `sshd_config` spells out the consequence:

> *"When systemd socket activation is used (the default), the socket configuration must be
> re-generated after changing Port, AddressFamily, or ListenAddress. For changes to take effect, run:
> `systemctl daemon-reload`, `systemctl restart ssh.socket`"*

What this means in practice:

- **Changing `Port`, `ListenAddress` or `AddressFamily` requires `systemctl daemon-reload` followed by
  `systemctl restart ssh.socket`.** Reloading `ssh.service` alone does nothing, because the listening
  socket belongs to the socket unit, not to `sshd`. People lose an afternoon to this.
- **Every other directive** — everything in the drop-in above — is read by `sshd` per connection, so
  `systemctl reload ssh` is enough, and existing sessions are not disturbed.
- `systemctl restart ssh` while socket-activated does not drop the listener, which is part of why this
  arrangement is safer than the old daemon: a crash or a bad reload cannot take port 22 away from you.
- `ssh.service` carries `Alias=sshd.service`, so `systemctl reload sshd` also works. Its `ExecStartPre`
  is `/usr/sbin/sshd -t`, so systemd refuses to start a service with a broken config — another reason
  the box stays reachable.

On the machine I used there is no `ssh.socket` at all (`systemctl cat ssh.socket` returns `No files
found for ssh.socket`) because `openssh-server` is not installed. The unit contents above are read from
the package.

#### What this protects against, stated plainly

Password authentication over SSH is the single largest source of compromised Linux hosts, because it is
the only remotely exploitable thing on an otherwise-default install that an attacker can attack with
nothing but a word list. Turning it off does not make brute force harder; it makes it *impossible*,
because there is no secret of guessable entropy anywhere in the path. Everything else in this section —
`MaxAuthTries`, `LoginGraceTime`, `AllowGroups`, disabling root — reduces the blast radius and the noise;
`PasswordAuthentication no` plus `KbdInteractiveAuthentication no` is the control that removes the
attack.

---

### Task 3 — A firewall allowing only SSH, HTTP and HTTPS

I used `ufw`. On Ubuntu 26.04 it is `ufw` 0.36.2-9build1, and it is worth knowing what it is actually
writing: `iptables -V` on this machine reports `iptables v1.8.11 (nf_tables)`, so the `iptables`
commands `ufw` issues are the nftables-backed compatibility front end. The rules end up in the kernel's
nftables engine either way. `nft list tables` on this host shows the compatibility tables
(`table ip filter`, `table ip nat`, and so on) that this produces.

#### The order of operations is the whole thing

```bash
# 1. Default-deny inbound, allow outbound. State the policy before the exceptions,
#    so that a mistake in the exceptions fails closed.
sudo ufw default deny incoming
sudo ufw default allow outgoing

# 2. ALLOW SSH FIRST. This is not stylistic. "ufw enable" applies the default-deny
#    policy immediately, including to the session you are typing in.
sudo ufw limit 22/tcp comment 'SSH, rate limited'

# 3. The web ports.
sudo ufw allow 80/tcp  comment 'HTTP'
sudo ufw allow 443/tcp comment 'HTTPS'

# 4. Now enable.
sudo ufw enable

# 5. Read it back.
sudo ufw status verbose
sudo ufw status numbered
```

`ufw enable` does prompt with a warning that it may disrupt existing SSH connections, which is a mercy,
but do not rely on being asked — in a script with `--force` or over a serial console you will not be.

#### `limit` rather than `allow` for SSH

`ufw limit` adds a rate limit: six connection attempts from one source address in thirty seconds get
dropped. On a key-only server this is not a security boundary — there is nothing to brute force — but it
cuts the volume of internet background noise in your logs by an order of magnitude, which makes the real
events in assignment 4's `fail2ban` and in module 9's log analysis visible. It costs nothing. Note the
flip side: it is per-source-address, so it does nothing against a distributed attempt, and a NAT gateway
with many legitimate users behind it can trip it.

#### Better still: restrict by source

"Allow SSH from anywhere" is the assignment's requirement, and it is the wrong default for a real
server. If you know where administration comes from:

```bash
sudo ufw allow from 203.0.113.0/24 to any port 22 proto tcp comment 'SSH from office'
```

That is covered properly in assignment 3; I mention it here because a firewall whose SSH rule says
`Anywhere` is doing half a job.

#### The `nftables` equivalent

If you would rather write the rules directly — and on a server where `ufw`'s model gets in the way, you
should — this is the same policy in native nftables:

```
#!/usr/sbin/nft -f
# /etc/nftables.conf

flush ruleset

table inet filter {
    chain input {
        type filter hook input priority filter; policy drop;

        # Established traffic first: this is the single most important rule in
        # any stateful firewall, and putting it first also makes it the cheapest.
        ct state established,related accept
        ct state invalid drop

        iif lo accept

        # ICMP and ICMPv6. Dropping ICMPv6 entirely breaks IPv6 - path MTU
        # discovery and neighbor discovery both ride on it.
        ip protocol icmp icmp type { echo-request, destination-unreachable, time-exceeded } accept
        ip6 nexthdr icmpv6 accept

        tcp dport { 80, 443 } accept
        tcp dport 22 ct state new limit rate 6/minute accept

        # Everything else is dropped by the chain policy. Log a sample first so
        # that "the firewall is blocking something" is a diagnosable statement.
        limit rate 5/minute log prefix "nft-input-drop: " level info
    }

    chain forward { type filter hook forward priority filter; policy drop; }
    chain output  { type filter hook output  priority filter; policy accept; }
}
```

```bash
sudo nft -c -f /etc/nftables.conf     # -c checks without loading. Always.
sudo systemctl enable --now nftables
```

`nft -c` is the firewall equivalent of `sshd -t`, and for the same reason: the command that applies the
change is also the command that can cut you off. `nftables` v1.1.6 is what ships here.

Do not run `ufw` and a hand-written `nftables.conf` at the same time. Both will load rules, both will
appear to work, and which one decides a given packet becomes a question about hook priorities that you
do not want to be answering during an outage. Pick one.

#### What it protects against

Default-deny inbound is the control that makes task 1 survivable. Task 1 removed three services you knew
about; the firewall covers the ones you do not — the development server someone starts on port 8080, the
database that binds `0.0.0.0` after a package upgrade changes a default, the debug listener left running
after an incident. Service-by-service hardening is a list you maintain; default-deny is a property of the
system.

---

### Task 4 — Automatic security updates

#### What to install, and what is already there

`unattended-upgrades` is the mechanism. On this machine it is already installed, version 2.12ubuntu9,
and already switched on — it comes with the standard Ubuntu seed. Check before installing:

```bash
apt-cache policy unattended-upgrades
sudo apt-get install -y unattended-upgrades
```

The on/off switch is `/etc/apt/apt.conf.d/20auto-upgrades`. On this machine it reads, verbatim:

```
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

Two separate things: the first refreshes package lists daily, the second actually applies upgrades. Both
must be `"1"`. The interactive way to set them is:

```bash
sudo dpkg-reconfigure --priority=low unattended-upgrades
```

but writing the two lines is clearer and scriptable.

#### What gets upgraded, and why the scope is narrow

The policy lives in `/etc/apt/apt.conf.d/50unattended-upgrades`. On this machine the enabled origins
are, verbatim:

```
Unattended-Upgrade::Allowed-Origins {
        "${distro_id}:${distro_codename}";
        "${distro_id}:${distro_codename}-security";
        "${distro_id}ESMApps:${distro_codename}-apps-security";
        "${distro_id}ESM:${distro_codename}-infra-security";
//      "${distro_id}:${distro_codename}-updates";
//      "${distro_id}:${distro_codename}-proposed";
//      "${distro_id}:${distro_codename}-backports";
};
```

Note what is commented out: `-updates`, `-proposed`, `-backports`. The default scope is **security
pockets only**, plus the release pocket (which the file's own comment explains is there because security
updates sometimes pull in new dependencies that live in the release pocket).

This is the right default and the reasoning is worth spelling out, because it is a genuine engineering
trade-off rather than a safety reflex:

- **Security updates are, by policy, minimal.** Ubuntu's security team backports the fix to the version
  you already have rather than shipping a new upstream release. The package version changes in the
  fourth field; the behavior does not. The risk of applying one unattended is close to the risk of not
  applying it, and the risk of *not* applying it is a known, published, exploitable bug with a CVE
  number and, often, public exploit code.
- **`-updates` is a different proposition.** It carries bug fixes and sometimes new upstream versions.
  Those change behavior, and behavior changes break things: a config directive is renamed, a default
  flips, a service restarts and does not come back because of a stale file on disk. Unattended at 06:00
  with nobody watching, that is an availability incident you caused yourself — and availability is one
  of the three properties you are supposed to be protecting. Confidentiality and integrity are not
  improved by `-updates`; they are improved by `-security`, which you already have.

So the honest position is: automate the class of change that is engineered to be safe and that you are
provably worse off skipping, and gate the class of change that can alter behavior behind a human and a
maintenance window. A server that auto-upgrades everything will, eventually, auto-break something.

Two settings I do change from the defaults:

```
// Email me when something is applied or something fails. An automatic process
// nobody ever reads the output of is indistinguishable from one that is not
// running.
Unattended-Upgrade::Mail "root";
Unattended-Upgrade::MailReport "on-change";

// Clear out old kernels and libraries, so /boot does not fill up and leave the
// machine unbootable after the next kernel update. This is a real and common
// outage.
Unattended-Upgrade::Remove-Unused-Kernel-Packages "true";
Unattended-Upgrade::Remove-Unused-Dependencies "true";
```

And one I leave alone on anything that matters:

```
Unattended-Upgrade::Automatic-Reboot "false";
```

Kernel and `glibc` updates only take effect after a reboot, so "updates are applied" and "the
vulnerability is closed" are not the same statement. The right handling is to detect the need and
schedule it, not to let the box reboot itself mid-transaction:

```bash
[ -f /var/run/reboot-required ] && cat /var/run/reboot-required.pkgs
```

If you do want automatic reboots on a host where that is acceptable, pin the time
(`Unattended-Upgrade::Automatic-Reboot-Time "03:00";`) so it is at least predictable. For live patching
of the kernel without a reboot, Ubuntu Pro's `livepatch` is the supported route — but it covers the
kernel only, not userspace libraries, and processes with a deleted `libssl` mapped in still need
restarting (`needrestart` is what tells you which).

#### Verifying it

```bash
# Dry run with full reasoning. Shows exactly which packages would be taken and
# which were skipped and why, and applies nothing.
sudo unattended-upgrade --dry-run --debug

# The timers that drive it.
systemctl list-timers 'apt-daily*' --all

# What it has actually done.
sudo tail -n 50 /var/log/unattended-upgrades/unattended-upgrades.log
sudo zgrep -h ' Packages that will be upgraded' /var/log/unattended-upgrades/unattended-upgrades.log*
```

`--dry-run --debug` is the one to run after any edit to `50unattended-upgrades`. It parses the same
configuration the real run will, so a typo in an origin string shows up as "nothing matches" rather than
as six months of silently skipped security updates. `unattended-upgrade` is present at
`/usr/bin/unattended-upgrade` on this machine; I did not execute the dry run, since even a dry run takes
APT locks and I was asked to keep this read-only.

The two timers are `apt-daily.timer` (refresh) and `apt-daily-upgrade.timer` (apply). Both carry a
randomized delay so that every Ubuntu machine on earth does not hit the mirrors at the same instant.

---

### The submission script

```bash
#!/usr/bin/env bash
# system_hardening.sh - baseline hardening for Ubuntu 26.04 LTS.
#
# Run with: sudo ./system_hardening.sh
#
# IMPORTANT: run this from a session you can afford to lose, and keep a second
# session or console open. It changes SSH authentication and the firewall
# policy, which are the two ways you reach this machine.

set -euo pipefail
[[ $EUID -eq 0 ]] || { echo 'Run as root.' >&2; exit 1; }

ADMIN_GROUP=ssh-users

# --- 1. Reduce the number of listening, privileged processes ---------------
# Each of these ships enabled on a default install and is unnecessary on a
# server. The .socket and .path units matter as much as the .service: with only
# the service disabled, systemd will start it again on the first connection to
# its port or the first file in its spool directory. "mask" is used rather than
# "disable" so nothing can start them at all; purge the packages if you are
# certain they will never be wanted.
for unit in cups.service cups.socket cups.path \
            avahi-daemon.service avahi-daemon.socket \
            ModemManager.service; do
    if systemctl list-unit-files "$unit" --no-legend | grep -q .; then
        systemctl disable --now "$unit" 2>/dev/null || true
        systemctl mask "$unit"
        echo "masked $unit"
    fi
done

# --- 2. SSH: keys only, no root, explicit allowlist ------------------------
# A drop-in, not an edit to sshd_config: sshd_config is a ucf-managed conffile
# and every upgrade would fight an edit to it. The "01-" prefix is deliberate -
# snippets are read in lexical order and the FIRST definition of an option wins,
# so a file named 60-* would be overridden by a cloud-init snippet at 50-*.
install -d -m 0755 /etc/ssh/sshd_config.d
groupadd -f "$ADMIN_GROUP"

cat > /etc/ssh/sshd_config.d/01-hardening.conf <<EOF
# Keys only. A key cannot be guessed, reused from a breach dump, or phished.
PasswordAuthentication no
# Required alongside the line above: PAM offers passwords through
# keyboard-interactive, which is a separate mechanism. Disabling only one of the
# two leaves a working password path.
KbdInteractiveAuthentication no
PubkeyAuthentication yes
AuthenticationMethods publickey
PermitEmptyPasswords no

# Administrators log in as themselves and escalate with sudo, so the audit trail
# names a person. (Ubuntu's shipped default is prohibit-password.)
PermitRootLogin no

MaxAuthTries 3
LoginGraceTime 20
MaxStartups 10:30:60
ClientAliveInterval 300
ClientAliveCountMax 2

X11Forwarding no
AllowAgentForwarding no
PermitUserEnvironment no

AllowGroups $ADMIN_GROUP
EOF
chmod 0600 /etc/ssh/sshd_config.d/01-hardening.conf

# Syntax check, then read back the EFFECTIVE configuration with all includes
# resolved. -t alone would pass a file that is correct but shadowed by another
# snippet; -T is what proves the values are really in force. Abort before
# reloading if they are not.
sshd -t
sshd -T | grep -Eiq '^passwordauthentication no$' \
    || { echo 'PasswordAuthentication is not actually "no" - check snippet order in /etc/ssh/sshd_config.d/' >&2; exit 1; }
sshd -T | grep -Ei 'passwordauthentication|permitrootlogin|kbdinteractive|allowgroups'

echo "Reloading ssh. KEEP THIS SESSION OPEN and verify a new login before closing it."
systemctl reload ssh
# Note: if you also change Port/ListenAddress/AddressFamily, sshd is socket
# activated on this release and the listener belongs to ssh.socket, so you need
#   systemctl daemon-reload && systemctl restart ssh.socket

# --- 3. Firewall: default deny inbound, three exceptions -------------------
# Order matters. "ufw enable" applies default-deny immediately, to this session
# included, so the SSH rule goes in BEFORE the policy is switched on.
ufw default deny incoming
ufw default allow outgoing
ufw limit 22/tcp  comment 'SSH, rate limited'   # limit, not allow: trims brute-force noise
ufw allow 80/tcp  comment 'HTTP'
ufw allow 443/tcp comment 'HTTPS'
ufw --force enable
ufw status verbose

# --- 4. Automatic security updates -----------------------------------------
# Security pockets only. Security updates are backported minimal fixes, so
# applying them unattended is low risk and skipping them is high risk.
# -updates can change behavior, which unattended and unwatched is an
# availability incident of your own making - so that stays behind a human.
apt-get install -y unattended-upgrades

cat > /etc/apt/apt.conf.d/20auto-upgrades <<'EOF'
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
EOF

cat > /etc/apt/apt.conf.d/52local-unattended <<'EOF'
// Report, so that an automatic process nobody reads is not mistaken for one
// that is working.
Unattended-Upgrade::Mail "root";
Unattended-Upgrade::MailReport "on-change";
// Keep /boot from filling up and leaving the machine unbootable.
Unattended-Upgrade::Remove-Unused-Kernel-Packages "true";
Unattended-Upgrade::Remove-Unused-Dependencies "true";
// Never reboot on its own. Kernel and glibc fixes need one, so detect and
// schedule it instead: /var/run/reboot-required.
Unattended-Upgrade::Automatic-Reboot "false";
EOF

unattended-upgrade --dry-run --debug
systemctl list-timers 'apt-daily*' --all

echo 'Done. Verify a fresh SSH login from a second terminal before closing this one.'
```

---

### What I would change in the assignment

- Task 2 should say "add a drop-in under `/etc/ssh/sshd_config.d/`" rather than "edit
  `sshd_config`", and should mention the lexical-ordering trap, because a hardening file that sorts
  after `50-cloud-init.conf` does nothing at all.
- Task 2 should require `KbdInteractiveAuthentication no` alongside `PasswordAuthentication no`.
  Disabling one and not the other is a configuration that looks hardened and is not.
- Task 2 should note that `PermitRootLogin prohibit-password` is already Ubuntu's shipped default, so
  the interesting decision is whether to go further to `no`, not whether to change it from `yes`.
- Task 1's `systemctl disable` should be `systemctl disable --now`, and should mention `.socket`,
  `.path` and `.timer` units, or the services come back.
- The lecture's `pam_tally2` example is obsolete. There is no `pam_tally2.so` in `libpam-modules`
  1.7.0-5ubuntu3.2 on Ubuntu 26.04 — I checked `/usr/lib/x86_64-linux-gnu/security/` — so that `auth
  required pam_tally2.so deny=5` line would fail to load. The current module is `pam_faillock.so`, which
  *is* present, and its options are `deny=`, `unlock_time=` and `fail_interval=`.
- The lecture's `ChallengeResponseAuthentication` directive was renamed to
  `KbdInteractiveAuthentication` in OpenSSH 8.7; the old spelling is still accepted as a deprecated
  alias but should not be taught.

---

*Checked on Ubuntu 26.04 LTS "Resolute Raccoon", kernel 7.0.0-48-generic, systemd 259 (259.5-0ubuntu3.4),
OpenSSH 10.2p1 (openssh-server 1:10.2p1-2ubuntu3.8 in the archive), ufw 0.36.2-9build1, nftables v1.1.6,
iptables v1.8.11 (nf_tables backend), unattended-upgrades 2.12ubuntu9, in January 2027.*

*Executed on this machine: `systemctl list-unit-files` for the `cups`/`avahi`/`ModemManager` units quoted
above, `ss -tulpnH`, `systemd-analyze security systemd-journald.service`, `ufw --version` and
`ufw status verbose` (inactive here), `nft --version` and `nft list tables`, `iptables -V`,
`apt-cache policy unattended-upgrades`, and reading `/etc/apt/apt.conf.d/20auto-upgrades` and
`50unattended-upgrades`, both quoted verbatim.*

*Not executed, and why: the service `mask`/`disable` commands, the firewall rules and the
`unattended-upgrades` edits all change system state, and the task was read-only. `sshd -t` and `sshd -T`
could not be run because `openssh-server` is not installed on this host — the binary exits with
`Privilege separation user sshd does not exist`; the shipped `sshd_config` defaults, `ssh.socket`,
`ssh.service` and the socket-activation note are quoted from the Ubuntu 26.04 `openssh-server` package
contents, which I unpacked and read rather than installed. `unattended-upgrade --dry-run` was not run
because it takes APT locks.*
