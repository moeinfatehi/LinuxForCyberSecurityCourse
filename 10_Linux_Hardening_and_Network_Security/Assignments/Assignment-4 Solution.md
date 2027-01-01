#### Using Security Tools

Three tools, three different jobs: `auditd` records what happened, `fail2ban` reacts to what is
happening, and `AIDE` tells you what changed. It is worth separating them that way at the start, because
they are often lumped together as "security tools" and then deployed without anyone asking what question
each one answers.

- **`auditd` is a recorder.** It does not prevent anything. Its value is entirely in what you can
  reconstruct afterwards, and in the fact that an attacker who did not anticipate it leaves a trail.
- **`fail2ban` is a reaction loop.** It reads logs and adds firewall rules. It is noise reduction, not a
  security boundary — more on that below, because this is the tool people most often over-trust.
- **`AIDE` is a change detector.** It answers "is this file the same as it was", which is a different and
  much harder question than "does this file look suspicious".

Worked through on Ubuntu 26.04 LTS ("Resolute Raccoon"). None of the three is installed on the machine I
used, and I was asked not to install anything, so I verified what the Ubuntu 26.04 packages actually
contain by unpacking them and reading their shipped configuration rather than guessing from memory.
Every path, default and unit file quoted below was read out of the real package. Nothing was installed,
configured or started.

```bash
apt-cache policy auditd fail2ban aide aide-common
#   auditd       Installed: (none)   Candidate: 1:4.1.2-1ubuntu0.1
#   fail2ban     Installed: (none)   Candidate: 1.1.0-9
#   aide         Installed: (none)   Candidate: 0.19.2-3
#   aide-common  Installed: (none)   Candidate: 0.19.2-3
```

---

### Task 1 — `auditd`: monitor changes to `/etc/passwd`

#### The rule

```
-w /etc/passwd -p wa -k identity
```

Read as: **w**atch this path, for **w**rite and **a**ttribute changes, and tag the resulting records
with the **k**ey `identity`.

- `-p wa` and not `-p rwa`. Adding `r` logs every *read* of `/etc/passwd`, and that file is read by
  essentially every process that resolves a username — `ls -l`, every login, every `sudo`, every daemon
  start. You would generate a torrent of records with no security content and, worse, you would fill the
  audit partition and trigger `auditd`'s disk-full behavior (see below). `w` catches modification, `a`
  catches permission and ownership changes, and those are what matter: an attacker adding a UID 0 account
  or loosening the file's mode.
- `-k identity` is the tag you search by later. Without a key, finding your rule's records among
  everything else `auditd` collects is painful. Use the same key across a related set of rules so that one
  `ausearch` covers the whole topic.

`/etc/passwd` alone is an incomplete answer. The identity files are a set, and an attacker who wants a
backdoor account touches more than one of them:

```
# /etc/audit/rules.d/10-identity.rules

-w /etc/passwd    -p wa -k identity
-w /etc/shadow    -p wa -k identity      # the hashes themselves
-w /etc/group     -p wa -k identity
-w /etc/gshadow   -p wa -k identity
-w /etc/sudoers   -p wa -k identity      # privilege escalation policy
-w /etc/sudoers.d/ -p wa -k identity     # trailing slash: watch the whole directory
-w /etc/ssh/sshd_config    -p wa -k sshd_config
-w /etc/ssh/sshd_config.d/ -p wa -k sshd_config
```

`/etc/sudoers.d/` is the one most often forgotten, and it is the easiest persistence mechanism on a
modern Ubuntu: a single file dropped in there grants passwordless root, and `/etc/sudoers` itself is
untouched. On this machine `/etc/sudoers.d/` contains only the package's `README`, which is what a clean
system looks like.

#### Where persistent rules live, and the trap

This is the part the lecture gets wrong, and it is the difference between a control that works and one
that evaporates at the next reboot.

The lecture gives:

```bash
sudo auditctl -w /etc/passwd -p wa -k passwd_changes
```

`auditctl` loads a rule into the **running kernel**. It takes effect immediately and it is **gone on
reboot**. It is the right tool for testing a rule interactively and the wrong tool for deploying one.

Persistent rules are files in `/etc/audit/rules.d/*.rules`, which `augenrules` concatenates in filename
order into `/etc/audit/audit.rules`, which is what the service loads at start:

```bash
sudo augenrules --load      # compile rules.d/* and load the result
sudo auditctl -l            # list the rules actually in the kernel
```

`auditctl -l` is the verification step. `cat`ing your `.rules` file tells you what you wrote;
`auditctl -l` tells you what the kernel is enforcing. If a rule had a syntax error, `augenrules` skips it
and the difference shows up only here.

I confirmed `/etc/audit/rules.d/audit.rules` ships in the `auditd` 1:4.1.2-1ubuntu0.1 package with these
contents, which is the baseline your file is added alongside:

```
## First rule - delete all
-D

## Increase the buffers to survive stress events.
## Make this bigger for busy systems
-b 8192

## This determine how long to wait in burst of events
--backlog_wait_time 60000

## Set failure mode to syslog
-f 1
```

Three things in there worth understanding:

- **`-D` deletes all rules first.** Because `augenrules` concatenates in filename order and this file is
  `audit.rules` — which sorts after `10-identity.rules` — a naive setup can have `-D` wipe your rules
  after loading them. Check the resulting order with `ls /etc/audit/rules.d/` and confirm with
  `auditctl -l`. The Debian convention is that the shipped file is read first by virtue of its name in
  practice, but do not assume: verify.
- **`-b 8192`** is the kernel's audit backlog. Too small and events are dropped under load, which is a
  silent gap in your record exactly when something interesting is happening.
- **`-f 1`** is the failure mode: log to syslog when the audit subsystem cannot keep up. `-f 2` panics
  the kernel instead. `-f 2` is what high-assurance environments use, on the principle that running
  unaudited is worse than not running — but it means a full audit disk halts the machine, so choose it
  deliberately and not by copying a benchmark.

#### Reading the records back

```bash
sudo ausearch -k identity -i                       # -i interprets UIDs, syscalls, modes
sudo ausearch -k identity --start today -i
sudo ausearch -k identity --start recent -i | tail -40
sudo aureport -f --summary                          # file-access summary
sudo aureport -m                                    # account modification report
sudo aureport --key --summary                       # hit counts per rule key
```

`-i` is not optional in practice. Raw audit records contain numeric UIDs, syscall numbers and octal
modes; `-i` turns them into names. Reading raw records is a way to misread them.

The field to look for in a record is `auid` — the *audit* UID, also called the loginuid. It is set at
login and is immutable thereafter, so it survives `su` and `sudo`. If someone logs in as `moein`, runs
`sudo -i`, and then edits `/etc/passwd`, `uid=0` but `auid=1000`. **`auid` is what makes the audit trail
name a person rather than a role**, and it is the single reason this tooling is worth running. It is also
why assignment 1 disables root SSH login: a direct root login has `auid=0` or `auid=4294967295`
(unset), and the trail stops there.

#### Generating evidence for the submission

```bash
sudo cp -a /etc/passwd /root/passwd.bak            # a change auditd will record
sudo touch /etc/passwd                             # attribute change, matches -p wa
sudo ausearch -k identity -i > auditd_log.txt
```

`touch` is enough to produce a record and is harmless — it changes the mtime, not the contents. Note the
real lesson for the write-up: you had to *cause* an event to see one. An audit rule that has never
matched is indistinguishable from a rule that is not loaded, which is why `auditctl -l` matters and why
testing your detections is part of deploying them.

#### Two operational caveats

**Where it logs, and where it does not.** `auditd` writes to `/var/log/audit/audit.log`, not to the
journal. I read `/etc/audit/auditd.conf` from the package: `log_file = /var/log/audit/audit.log`,
`log_format = ENRICHED`, `max_log_file = 8` (MiB), `max_log_file_action = ROTATE`. `ENRICHED` means
`auditd` resolves UIDs, groups and so on *at write time* and stores the translations alongside the
numbers — which matters because a UID looked up six months later may belong to a different account than
it did when the event happened. If you want audit records in the journal as well, the package ships
`/etc/audit/plugins.d/syslog.conf`, which enables the `audisp-syslog` plugin.

**The disk-full behavior will bite you.** From the same shipped `auditd.conf`: `space_left = 75`,
`space_left_action = SYSLOG`, `admin_space_left = 50`, `admin_space_left_action = SUSPEND`. Read that
carefully — when free space on the audit partition drops to 50 MiB, `auditd` **suspends logging**. It
does not stop the machine and it does not shout; it quietly stops recording. So an attacker who can fill
a disk can blind your audit trail, and so can an unrelated runaway log. Give `/var/log/audit` its own
partition if you depend on it, monitor the free space, and know which action you have configured.

**Making the rules tamper-resistant.** The final line of a hardened rule set is:

```
-e 2
```

This sets the audit subsystem to immutable. `auditctl(8)` is precise about what that means: *"To lock the
audit configuration so that it can't be changed, pass a 2 as the argument. Locking the configuration is
intended to be the last command in audit.rules for anyone wishing this feature to be active. Any attempt
to change the configuration in this mode will be audited and denied. The configuration can only be
changed by rebooting the machine."*

That is a genuine integrity property, and note the "audited and denied" part — an attacker who gains root
cannot disable the watch on `/etc/passwd` at all without rebooting, and the attempt itself generates a
record. A reboot is then a loud event in its own right. The cost is that you cannot change the rules
either, so put it last, get the rules right first, and expect to reboot to change them. Do not add it
until you have tested the rest.

---

### Task 2 — `fail2ban`: ban after five failed SSH attempts

#### `jail.local`, never `jail.conf`

`/etc/fail2ban/jail.conf` is the package's file. It is replaced on upgrade, so an edit to it is either
lost or turns into a conffile prompt. The supported override is `jail.local`, or a file under
`/etc/fail2ban/jail.d/`. `fail2ban` reads `jail.conf` first and then overlays `jail.local` and
`jail.d/*.conf`, so your file only needs to contain the differences.

#### What Ubuntu already configures for you

I unpacked `fail2ban` 1.1.0-9 to see what is actually shipped, because the defaults have moved and the
lecture's example is based on the old ones. `/etc/fail2ban/jail.d/defaults-debian.conf` contains, in full:

```
[DEFAULT]
banaction = nftables
banaction_allports = nftables[type=allports]

[sshd]
backend = systemd
journalmatch = _SYSTEMD_UNIT=ssh.service + _COMM=sshd
enabled = true
```

And `/etc/fail2ban/jail.conf`'s `[DEFAULT]` section has `maxretry = 5`, `bantime = 10m`,
`findtime = 10m`, with `banaction = iptables-multiport` — which the Debian drop-in above overrides.

So, three corrections to the lecture:

1. **The default backend is `systemd`, not a log file.** `fail2ban` reads the journal directly via
   `python3-systemd` (which is a hard `Depends:` of the package), filtered by
   `_SYSTEMD_UNIT=ssh.service + _COMM=sshd`. The lecture's `logpath = /var/log/auth.log` is wrong on a
   current Ubuntu for the same reason it was wrong in module 9: that file only exists when `rsyslog` is
   installed, which is a *Recommends*, not a dependency. On a minimal image, a `logpath`-based jail
   watches a file that never appears and bans nobody — silently.
2. **The default ban action is `nftables`.** Not `iptables-multiport`. The package `Recommends:
   nftables | iptables` in that order, and the action files `nftables.conf`,
   `nftables-multiport.conf` and `nftables-allports.conf` all ship. `fail2ban` creates its own
   `inet f2b-table` rather than touching `ufw`'s rules, which means its bans and your firewall policy do
   not interfere — and also means `ufw status` will not show you the bans. Use `fail2ban-client status`
   for those.
3. **`maxretry = 5` is already the default**, and the `[sshd]` jail is already `enabled = true`. The
   assignment asks you to configure something that is on out of the box.

Set it explicitly anyway. A value you rely on should be stated in your own configuration, not inherited
from a package default that can change in the next release — and when someone reads your `jail.local` in
two years, "the intent was five" should be visible.

#### The configuration

```ini
# /etc/fail2ban/jail.local

[DEFAULT]
# Your own addresses, so a fat-fingered passphrase from the office does not
# lock the office out. This is the most common self-inflicted fail2ban outage.
ignoreip = 127.0.0.1/8 ::1 203.0.113.0/24

# Five failures inside ten minutes earns a one-hour ban.
maxretry = 5
findtime = 10m
bantime  = 1h

# Each repeat offense multiplies the ban, so persistent attackers climb out of
# the window while a genuine user who mistyped is back in an hour.
bantime.increment = true
bantime.factor    = 2
bantime.maxtime   = 1w

# nftables is the Debian/Ubuntu default; stated here so it is explicit.
banaction = nftables
banaction_allports = nftables[type=allports]

[sshd]
enabled  = true
port     = ssh
backend  = systemd
maxretry = 5
```

```bash
sudo fail2ban-client -t                       # test the configuration before reloading
sudo systemctl reload fail2ban
sudo fail2ban-client status
sudo fail2ban-client status sshd              # currently failed, currently banned, ban list
sudo fail2ban-client get sshd bantime
```

`fail2ban-client -t` is the equivalent of `sshd -t` and `nft -c`: check before you apply. The failure
mode here is milder than those two — a broken `fail2ban` does not lock you out — but a `fail2ban` that
failed to start is a control you believe you have and do not.

Unbanning, which you will need:

```bash
sudo fail2ban-client set sshd unbanip 203.0.113.42
sudo fail2ban-client unban --all
```

`bantime.increment` deserves a word. Fixed bans are easy for a patient attacker to work around — wait out
the hour and resume. Exponential increase means the fifth offense costs days while a legitimate user's
single mistake costs an hour. It is the right default and it is off unless you turn it on.

#### Being honest about what `fail2ban` does and does not do

This is the tool most likely to be mistaken for a security boundary, so:

- **On a key-only server, there is nothing to brute force.** If assignment 1's configuration is in place
  — `PasswordAuthentication no`, `KbdInteractiveAuthentication no` — then no number of attempts can
  succeed, because there is no guessable secret in the path. `fail2ban` is then doing log-volume
  reduction, which is genuinely useful (it is what makes a real anomaly visible in module 9's log
  analysis) but is not the same as protection. Deploying `fail2ban` is not a substitute for turning
  passwords off; it is a complement to having done so.
- **It is per-address, so distributed attempts walk straight past it.** Password spraying from a
  thousand hosts, one attempt each, never reaches `maxretry` from any single source. The attacks that
  `fail2ban` stops are exactly the unsophisticated ones.
- **It acts on log content, which is sometimes attacker-influenced.** `fail2ban` parses text that
  services write, and services write text that contains data supplied by the client. A filter whose regex
  is too loose, applied to a service where a client can get a chosen string into a log line, can be
  induced to ban an address the attacker chooses — including your gateway. This class of bug has been
  found in real `fail2ban` filters. Prefer the `systemd` backend with a `journalmatch` (which constrains
  which *unit* the records came from, so another service cannot inject into the sshd jail), be
  conservative with custom filters, and always set `ignoreip`.
- **It is in `universe`.** `apt-cache policy fail2ban` shows it in `resolute/universe`, which means it is
  community-maintained and does not get Ubuntu security-team support or guaranteed security updates for
  the life of the release. For a security course that is worth saying out loud: a security tool without a
  support commitment is a dependency you are accepting responsibility for.

---

### Task 3 — `AIDE`: file integrity monitoring

#### Initialization: `aideinit`, not `aide --init`

The lecture gives the upstream sequence:

```bash
sudo aide --init
sudo mv /var/lib/aide/aide.db.new.gz /var/lib/aide/aide.db.gz
```

On Debian and Ubuntu the packaged wrapper does this for you and gets the paths right. I read `aideinit`
and its man page out of `aide-common` 0.19.2-3:

```bash
sudo aideinit                 # initialize, then prompt before replacing the live database
sudo aideinit -y -f           # non-interactive: overwrite output, force-replace the database
```

From the shipped `aideinit(8)` man page: it *"creates a new AIDE database. It will initialize an AIDE
database in the default database_out location. It will then prompt you to replace your existing AIDE
database. In most cases you will want to check for any problems before doing this."* That prompt is the
point — you look at what the new baseline contains before you trust it.

#### The paths, which differ from the lecture

Read directly from `/usr/share/aide/config/aide/aide.conf` in the package:

```
database_in=file:/var/lib/aide/aide.db
database_out=file:/var/lib/aide/aide.db.new
gzip_dbout=yes
@@x_include /etc/aide/aide.conf.d ^[a-zA-Z0-9_-]+$
@@x_include_setenv UPAC_settingsd /etc/aide/aide.settings.d
```

So, concretely:

| What | Path |
| --- | --- |
| Main configuration | `/etc/aide/aide.conf` |
| Rule fragments | `/etc/aide/aide.conf.d/` |
| Setting fragments | `/etc/aide/aide.settings.d/` |
| Live database | `/var/lib/aide/aide.db` |
| Freshly built database | `/var/lib/aide/aide.db.new` |
| Reports | `/var/log/aide/` |

Note the filenames have **no `.gz` suffix** even though `gzip_dbout=yes`. The files are gzip-compressed
content named `aide.db` and `aide.db.new`. So `file /var/lib/aide/aide.db` says "gzip compressed data",
`zcat` reads it and `cat` produces garbage — and the lecture's `mv .../aide.db.new.gz .../aide.db.gz` is
moving files that do not exist under those names on this distribution. This is a small thing that wastes
an hour the first time.

`aide.conf.d/` is where the Debian packaging keeps per-area rules (`70_aide_etc`, `70_aide_var`,
`99_aide_root` and so on), and the `@@x_include` line only picks up files whose names match
`^[a-zA-Z0-9_-]+$` — no dots. A fragment named `50-local.conf` is **silently ignored**. Name local
fragments `50_local`.

#### Checking

```bash
sudo aide --check -c /etc/aide/aide.conf
sudo aide --check -c /etc/aide/aide.conf > aide_report.txt 2>&1
```

Exit status is meaningful rather than cosmetic: `0` means no differences, and non-zero encodes which
*kinds* of difference were found (1 for new files, 2 for removed, 4 for changed, combined as a bitmask).
A monitoring check should read the exit status, not grep the report text.

Updating the baseline after a change you have reviewed:

```bash
sudo aide --update -c /etc/aide/aide.conf     # check and write a new database in one pass
sudo mv /var/lib/aide/aide.db.new /var/lib/aide/aide.db
```

The scheduled run is already set up by the package. `aide-common` ships
`/usr/lib/systemd/system/dailyaidecheck.timer`:

```ini
[Timer]
OnCalendar=*-*-* 01:50:00
RandomizedDelaySec=2h
Persistent=true
```

with `dailyaidecheck.service` and a `dailyaidecheck-buildcache.service` alongside it, plus the older
`/etc/cron.daily/dailyaidecheck` for non-systemd systems. `Persistent=true` means a machine that was off
at 01:50 runs the check when it comes back, which is what you want.

#### The honest caveat, which the assignment should require

**An AIDE database stored on the host it protects is a speed bump, not a control.**

The logic is simple and uncomfortable. AIDE detects change by comparing the filesystem against a stored
database. The database is at `/var/lib/aide/aide.db`. The configuration that says what to check is at
`/etc/aide/aide.conf`. The binary that does the checking is `/usr/bin/aide`. An attacker who has root —
which is precisely the attacker whose file modifications you are trying to catch — can write to all
three. The complete bypass is:

```
# ... install backdoor ...
aide --update && mv /var/lib/aide/aide.db.new /var/lib/aide/aide.db
```

One command, and tomorrow's report is clean. They can also edit `aide.conf` to exclude their directory,
replace the `aide` binary with one that always reports success, or mask `dailyaidecheck.timer`.

So what is it good for? It is genuinely effective against:

- **Attackers who did not know AIDE was there.** Most automated compromise does not check. This is the
  bulk of real-world value and it is not nothing.
- **Non-malicious change.** The configuration drift, the half-finished manual fix, the package installed
  outside configuration management. In practice this is what AIDE catches most often and it is worth the
  deployment on that basis alone.
- **Reconstructing a timeline after the fact**, in combination with `auditd`.

To make it an actual control, the database has to be outside the attacker's reach:

- **Keep the database off-host.** Generate it, copy it to a management station, and run the comparison
  from there against a filesystem mounted read-only — or copy the database back in at check time and
  remove it afterwards.
- **Or on read-only media.** Mount `/var/lib/aide` read-only, or put the database on genuinely read-only
  storage.
- **Sign it.** Keep a detached signature of the database on a separate system so tampering with the
  database itself is detectable.
- **Check from outside the running system** where it really matters — boot from known-good media and
  compare. That is the only check an in-band attacker cannot influence.

The same reasoning applies to the report: AIDE mails or writes a report that an attacker with root can
intercept. Ship it off-host immediately.

#### The other practical problem: noise

After any `apt` upgrade, AIDE will report hundreds of changed files, all of them legitimate. That is why
`aide.settings.d/31_aide_apt_settings` exists in the packaging. The failure mode is human: a report that
is always long is a report nobody reads, and then the one line that mattered scrolls past.

The discipline that makes AIDE useful is re-baselining after *reviewed* changes — update the database as
a deliberate step at the end of a maintenance window, having looked at the diff, not as a reflex to
silence the alert. An AIDE deployment where someone runs `--update` to make the mail stop is worse than
no AIDE, because it manufactures confidence.

---

### The submission script

```bash
#!/usr/bin/env bash
# security_tools.sh - auditd rules, fail2ban jail, AIDE baseline.
#
# Run with: sudo ./security_tools.sh
#
# Produces auditd_log.txt and aide_report.txt in the current directory.
#
# Note on timing: aideinit walks the whole filesystem and takes minutes to tens
# of minutes on a real host. Run it when you can leave it.

set -euo pipefail
[[ $EUID -eq 0 ]] || { echo 'Run as root.' >&2; exit 1; }

ADMIN_NETS="${ADMIN_NETS:-203.0.113.0/24}"

# =========================================================================
# 1. auditd - record changes to the identity files
# =========================================================================
apt-get install -y auditd

# Persistent rules live in rules.d and are compiled by augenrules. "auditctl -w"
# loads a rule into the running kernel only - it is the right tool for testing a
# rule and the wrong one for deploying it, because it is gone at reboot.
#
# -p wa, not rwa: adding "r" logs every read of /etc/passwd, which is every
# login, every sudo, every ls -l. That buries the signal and fills the audit
# partition, which matters because auditd SUSPENDS logging at admin_space_left
# (50 MiB by default) rather than complaining.
#
# /etc/sudoers.d/ is included because one file dropped there grants passwordless
# root while /etc/sudoers itself stays untouched - the easiest persistence
# mechanism on a modern Ubuntu, and the one most often left unwatched.
cat > /etc/audit/rules.d/10-identity.rules <<'EOF'
-w /etc/passwd     -p wa -k identity
-w /etc/shadow     -p wa -k identity
-w /etc/group      -p wa -k identity
-w /etc/gshadow    -p wa -k identity
-w /etc/sudoers    -p wa -k identity
-w /etc/sudoers.d/ -p wa -k identity
-w /etc/ssh/sshd_config    -p wa -k sshd_config
-w /etc/ssh/sshd_config.d/ -p wa -k sshd_config
EOF

augenrules --load
systemctl enable --now auditd

# Verify against the KERNEL, not against the file we just wrote. augenrules
# silently skips a rule with a syntax error, and the shipped audit.rules starts
# with "-D" (delete all), so load order can wipe rules that loaded fine.
auditctl -l | grep -q '/etc/passwd' \
    || { echo 'identity rule is not loaded in the kernel - check augenrules order' >&2; exit 1; }

# Cause an event, because a rule that has never matched is indistinguishable
# from a rule that is not loaded. touch changes mtime only, so this is harmless.
touch /etc/passwd
sleep 1
# -i interprets UIDs, syscalls and modes. Look for auid= in the output: it is
# the login UID, immutable across su and sudo, and it is what makes the trail
# name a person rather than a role.
ausearch -k identity -i > auditd_log.txt || true
echo "auditd: $(wc -l < auditd_log.txt) lines written to auditd_log.txt"

# A hardened deployment ends the rule set with "-e 2", which makes the audit
# configuration immutable until reboot - root cannot then quietly remove the
# watch. Not enabled here: get the rules right first, because you cannot change
# them afterwards without rebooting.
# echo '-e 2' >> /etc/audit/rules.d/99-finalize.rules

# =========================================================================
# 2. fail2ban - ban brute-force sources
# =========================================================================
apt-get install -y fail2ban

# jail.local, never jail.conf: jail.conf is the package's file and is replaced on
# upgrade. fail2ban layers jail.conf, then jail.d/*, then jail.local.
#
# Ubuntu's own /etc/fail2ban/jail.d/defaults-debian.conf already sets
# banaction = nftables and, for [sshd], backend = systemd with
# journalmatch = _SYSTEMD_UNIT=ssh.service + _COMM=sshd, and enabled = true.
# jail.conf already has maxretry = 5. We restate the values we depend on so the
# intent is in our file rather than inherited from a default that can change.
#
# backend = systemd, NOT logpath = /var/log/auth.log: that file only exists when
# rsyslog is installed, which is a Recommends. On a minimal image a logpath jail
# watches a file that never appears and bans nobody, silently.
cat > /etc/fail2ban/jail.local <<EOF
[DEFAULT]
# Our own ranges first. Locking the office out with a mistyped passphrase is the
# most common self-inflicted fail2ban outage.
ignoreip = 127.0.0.1/8 ::1 ${ADMIN_NETS}

maxretry = 5
findtime = 10m
bantime  = 1h

# Repeat offenders climb out of the window; a genuine user who mistyped is back
# in an hour.
bantime.increment = true
bantime.factor    = 2
bantime.maxtime   = 1w

banaction = nftables
banaction_allports = nftables[type=allports]

[sshd]
enabled  = true
port     = ssh
backend  = systemd
maxretry = 5
EOF

fail2ban-client -t                 # check before applying, as with sshd -t and nft -c
systemctl enable --now fail2ban
fail2ban-client status sshd

# fail2ban writes to its own "inet f2b-table", not to ufw's rules, so bans will
# not show up in "ufw status". Use fail2ban-client for those.
#
# And be clear what this buys: with PasswordAuthentication no there is nothing
# to brute force, so this is log-volume reduction rather than a boundary. It is
# also per-source, so a distributed password spray walks straight past it.

# =========================================================================
# 3. AIDE - file integrity baseline
# =========================================================================
apt-get install -y aide aide-common

# Local rule fragments go in aide.conf.d, and the include line only matches names
# of ^[a-zA-Z0-9_-]+$ - no dots. A file named 50-local.conf is SILENTLY IGNORED.
cat > /etc/aide/aide.conf.d/50_local <<'EOF'
/etc/ssh                  Full
/etc/audit                Full
/etc/fail2ban             Full
/usr/local/bin            Full
EOF

# aideinit, not "aide --init": the Debian wrapper gets the paths right. On this
# distribution the database is /var/lib/aide/aide.db (gzip content, NO .gz
# suffix, because gzip_dbout=yes) and the new one is aide.db.new - so the
# upstream "mv aide.db.new.gz aide.db.gz" refers to files that do not exist here.
#
# This walks the whole filesystem. Expect minutes.
aideinit -y -f

aide --check -c /etc/aide/aide.conf > aide_report.txt 2>&1 || true
echo "aide: report written to aide_report.txt (exit status encodes new=1, removed=2, changed=4)"

# The caveat that matters more than any of the above: this database sits on the
# host it protects, and so do aide.conf and the aide binary. An attacker with
# root runs "aide --update && mv aide.db.new aide.db" and tomorrow's report is
# clean. To make this a control rather than a speed bump, move the database
# off-host or onto read-only media, keep a detached signature elsewhere, and for
# anything that really matters, compare from outside the running system.
cp /var/lib/aide/aide.db /var/lib/aide/aide.db."$(date -u +%Y%m%dT%H%M%SZ)"
echo 'Copy /var/lib/aide/aide.db to a management host and remove the local copy.'

echo 'Done. Ship auditd_log.txt and aide_report.txt off this host.'
```

---

### What I would change in the assignment

- Task 1 should say that persistent rules go in `/etc/audit/rules.d/*.rules` and are loaded by
  `augenrules`, and that `auditctl -w` is runtime-only. As written, a learner follows the lecture and
  deploys a rule that disappears at the next reboot — the worst kind of security control, because it
  passes its own test.
- Task 1 should include `/etc/shadow`, `/etc/group`, `/etc/gshadow`, `/etc/sudoers` and
  `/etc/sudoers.d/`. `/etc/passwd` alone misses how accounts are actually backdoored.
- Task 2's lecture example uses `logpath = /var/log/auth.log`. On current Ubuntu the `[sshd]` jail uses
  `backend = systemd` with a `journalmatch`, and the file-based version fails silently on any image
  without `rsyslog`.
- Task 2 should mention that `maxretry = 5` and `enabled = true` for `[sshd]` are already the shipped
  defaults, so the exercise is about stating intent rather than enabling a feature.
- Task 3's `aide --init` plus `mv aide.db.new.gz aide.db.gz` should be `aideinit`, and the solution
  should note the Debian paths and the missing `.gz` suffix.
- Task 3 should *require* the student to state where the database lives and why that matters. Teaching
  AIDE without teaching that an on-host database is bypassable by one command teaches false confidence,
  which is worse than teaching nothing.

---

*Checked on Ubuntu 26.04 LTS "Resolute Raccoon", kernel 7.0.0-48-generic, systemd 259 (259.5-0ubuntu3.4),
nftables v1.1.6, against the archive versions auditd 1:4.1.2-1ubuntu0.1, fail2ban 1.1.0-9 (universe), and
aide / aide-common 0.19.2-3, in January 2027.*

*Executed on this machine: `apt-cache policy` and `apt-cache show` for all four packages, and the package
inspection itself — I downloaded `auditd`, `fail2ban` and `aide-common` and unpacked them with
`dpkg-deb -x` into a temporary directory to read their shipped configuration, then removed it. Nothing
was installed. Everything quoted verbatim was read from those package contents: the shipped
`/etc/audit/rules.d/audit.rules` (`-D`, `-b 8192`, `--backlog_wait_time 60000`, `-f 1`), the
`auditd.conf` values (`log_file`, `log_format = ENRICHED`, `max_log_file = 8`, `space_left = 75`,
`admin_space_left = 50`, `admin_space_left_action = SUSPEND`), the full text of
`/etc/fail2ban/jail.d/defaults-debian.conf`, the `jail.conf` `[DEFAULT]` values and `[sshd]` block, the
presence of `action.d/nftables*.conf`, `aide.conf`'s `database_in`/`database_out`/`gzip_dbout` and
`@@x_include` lines, the `dailyaidecheck.timer` schedule, and the `aideinit(8)` man page. I also checked
`/etc/sudoers.d/` on this host (only the package `README`).*

*Not executed, and why: no package was installed, no `auditd` rule was loaded, no `augenrules --load`,
no `fail2ban` jail started, no `aideinit` run, and nothing was enabled or started — all of those change
system state, and the audit, ban and integrity tooling in particular would have altered the firewall,
the kernel audit rule set and the contents of `/var/lib`. The behavioral claims about `ausearch -k`,
`auditctl -l`, `fail2ban-client status` and `aide --check` exit codes are from the respective man pages
and upstream documentation, not from runs on this host.*
