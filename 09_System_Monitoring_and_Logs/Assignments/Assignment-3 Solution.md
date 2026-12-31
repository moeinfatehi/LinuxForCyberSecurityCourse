#### Analyzing and Searching Logs

This assignment asks for four things: find failed SSH logins with `grep`, count the source IPs with
`awk`, redact an IP with `sed`, and pull the last 24 hours of `sshd` activity with `journalctl`. I did
all four, but two of them do not work the way the assignment text describes them on a current Ubuntu
system, so I have written down what I actually did and why it differs.

Everything below was worked out on Ubuntu 26.04 LTS ("Resolute Raccoon").

---

### First: where do authentication events actually live?

The assignment points `grep` at `/var/log/auth.log`. Before writing a single command I checked whether
that file is still the authoritative source, and the honest answer is: it is a copy, and it is optional.

```bash
systemctl is-active systemd-journald        # always running - it is PID-1's logging socket
dpkg -l rsyslog | tail -1                   # may or may not be installed
ls -l /var/log/auth.log                     # exists only if rsyslog is installed
```

On the machine I used, `rsyslog` version 8.2512.0 is installed and `/var/log/auth.log` exists, owned
`syslog:adm` with mode `0640`. But `rsyslog` is only a *Recommends* of the `ubuntu-minimal` package,
not a dependency:

```bash
apt-cache depends ubuntu-minimal | grep -i rsyslog
#   Recommends: rsyslog
apt-mark showmanual | grep -x rsyslog        # nothing - it came in with the seed, not by choice
```

That single word matters. Any image built with `--no-install-recommends` — most container images, most
minimized cloud images, anything built from `debootstrap --variant=minbase` — has no `rsyslog` and
therefore no `/var/log/auth.log` at all. A script that greps that path will silently find nothing and
report "no failed logins," which is the worst possible failure mode for a security check: it looks like
a clean result.

The systemd journal, on the other hand, is always there. `sshd` and PAM write to it directly over
`/run/systemd/journal/dev-log` and the native socket; `rsyslog` then *reads* from the journal
(`imjournal`) and writes the text files. So the journal is upstream of `auth.log`, not the other way
around. Everything in `auth.log` is in the journal; the reverse is not guaranteed.

So I wrote each task twice: a journal-native version, which is the answer I would actually deploy, and
the `auth.log` version from the assignment as a fallback for hosts that still run `rsyslog`.

One more thing worth knowing before we start: reading these logs needs privilege. `/var/log/auth.log`
is `root:adm 0640`, and the journal's authentication entries are restricted the same way. Rather than
prefixing everything with `sudo`, add yourself to the right groups once:

```bash
sudo usermod -aG adm,systemd-journal "$USER"   # log out and back in for it to take effect
```

That is the principle of least privilege doing useful work — reading logs should not require a root
shell.

---

### Task 1 — Failed SSH login attempts

#### The journal-native answer

```bash
journalctl -u ssh.service \
           --since "24 hours ago" \
           --grep 'Failed password|Invalid user|Failed publickey|Connection closed by authenticating user' \
           --no-pager \
  > ssh_failed_attempts.txt
```

A few deliberate choices in there:

- **`-u ssh.service`, not `-u sshd`.** On Debian and Ubuntu the unit is called `ssh.service`. The
  package does ship `Alias=sshd.service`, so `-u sshd` resolves once `openssh-server` is installed, but
  writing the real unit name means the command also works before the alias exists and on a system where
  someone has masked it.
- **`--grep` (short form `-g`) instead of piping to `grep`.** `journalctl --grep` matches against the
  `MESSAGE=` field with PCRE2, so a timestamp or a hostname that happens to contain the pattern cannot
  produce a false positive. `grep` on the rendered text has no idea where one field ends and the next
  begins. The man page also documents a convenient quirk: *"If the pattern is all lowercase, matching is
  case insensitive. Otherwise, matching is case sensitive."* My pattern has capitals, so it is matching
  case-sensitively on purpose — `Failed password` is exactly what OpenSSH emits.
- **More than one pattern.** `Failed password` alone only catches password attempts. On a key-only
  server — which is what we build in module 10 — a brute-force attempt shows up as `Invalid user` or
  `Connection closed by authenticating user`, never as a failed password. Searching for only the one
  string is how you convince yourself a server under attack is quiet.
- **`--no-pager`.** Without it `journalctl` tries to open `less` when stdout is a terminal. In a script
  redirected to a file it would not matter, but it saves a surprise when you run the command by hand.

What this protects against: it is the detection half of brute-force defense. Blocking (module 10,
assignment 4) is worthless if nobody ever looks at what was blocked, and the counts in task 2 are what
tell you whether you are seeing background internet noise or a targeted campaign.

#### The `auth.log` fallback

```bash
sudo grep -E 'Failed password|Invalid user|Failed publickey' /var/log/auth.log \
  > ssh_failed_attempts.txt
```

If the window of interest spans a rotation you have to include the rotated files, and they are gzipped:

```bash
sudo zgrep -hE 'Failed password|Invalid user' /var/log/auth.log /var/log/auth.log.1 /var/log/auth.log.*.gz \
  > ssh_failed_attempts.txt
```

This is a real difference between the two approaches and a good argument for the journal: `journalctl
--since` spans rotations by itself, because the journal is one logical stream regardless of how many
files back it. With text logs, forgetting `auth.log.1` quietly truncates your evidence at midnight.

> **A note on my own machine.** The host I worked on has `openssh-client` but not `openssh-server`, so
> there is no `sshd` and there were no real failed-SSH events to match. I validated the *shape* of every
> pipeline below against the PAM authentication-failure records that are in this machine's journal
> (`pam_unix(...): authentication failure; ... rhost=...`), which carry the same `rhost=` field layout
> that `sshd` uses. The SSH-specific message strings are from OpenSSH's own output format. I would rather
> say that plainly than pretend I captured an attack.

---

### Task 2 — Counting the source IPs with `awk`

The lecture gives this:

```bash
awk '/Failed password/ {print $11}' /var/log/auth.log
```

That works on exactly one shape of log line and breaks on the other. Compare:

```
Failed password for root from 203.0.113.9 port 54122 ssh2
Failed password for invalid user admin from 203.0.113.9 port 54988 ssh2
```

The words `invalid user` push every later field two positions to the right, so a fixed `$11` reads the
IP on one line and the port — or the literal string `from` — on the next. Since the "invalid user"
lines are the overwhelming majority of real brute-force traffic, a fixed field number gets the answer
badly wrong in precisely the case you care about.

The fix is to find the field by its neighbor rather than by its number:

```bash
journalctl -u ssh.service --since "24 hours ago" -g 'Failed password|Invalid user' -o cat \
  | awk '{ for (i = 1; i <= NF; i++) if ($i == "from") { print $(i+1); break } }' \
  | sort | uniq -c | sort -rn \
  > failed_ips_count.txt
```

`-o cat` prints only the message text, with no timestamp or hostname prefix, which keeps `awk`'s field
numbering tied to the message itself. The `for` loop walks the fields until it finds the word `from`
and prints whatever follows it, so it is immune to the field shift. `sort | uniq -c | sort -rn` gives a
descending count — the shape you want, because the top two or three lines are the whole story.

#### The structured version, which is better still

The journal stores fields, not lines, so you can skip text parsing entirely:

```bash
journalctl -u ssh.service --since "24 hours ago" -o json --no-pager \
  | jq -r 'select(.MESSAGE | test("Failed password|Invalid user")) | .MESSAGE' \
  | grep -oE '[0-9]{1,3}(\.[0-9]{1,3}){3}' \
  | sort | uniq -c | sort -rn \
  > failed_ips_count.txt
```

I verified this pipeline end to end on the authentication records in this machine's journal — `jq`
1.8.1 is in the Ubuntu archive and `journalctl -o json` is listed by `journalctl -o help`.

Why bother with JSON when the text works? Because the moment you want to join this against anything
else — a geo-IP table, your firewall's ban list, a ticket system — you want structured records, not a
column count. And because text parsing is exactly the kind of brittle step that fails silently when
upstream changes a message string.

The regex above is deliberately IPv4-only, which is itself worth flagging: a lot of real SSH noise
arrives over IPv6, and an IPv4-only extraction will show you a reassuringly short list while the actual
attacker never appears in it. For production use, pull the address out of the field rather than matching
its shape.

---

### Task 3 — "Use `sed` to anonymize an IP address in `/var/log/auth.log`"

This is the task I want to push back on, because the habit it teaches is wrong and the correct version
of it is one of the more useful things in this module.

The assignment says to replace an IP with `REDACTED` and save the result to a new file, which is fine.
The lecture, however, demonstrates it like this:

```bash
sed -i 's/192.168.1.100/REDACTED/g' /var/log/syslog
```

**Never do that to a live log.** Three separate reasons, and all three matter:

1. **You are destroying evidence.** A log is a record of what happened. The whole reason it is worth
   collecting is that it is a faithful account. The first thing anyone asks about a log you hand over
   in an incident is whether it has been modified, and the first thing a forensic reviewer does is check
   for signs that it has. An in-place edit makes your own log inadmissible as a record of anything,
   including the parts you did not touch.
2. **You are fighting the process that owns the file.** `rsyslog` holds `/var/log/auth.log` open and
   keeps writing at its own file offset. `sed -i` does not edit in place at all — it writes a temporary
   file and renames it over the original, which replaces the inode. `rsyslog` carries on writing to the
   old, now-unlinked inode, so from that moment the file you can see stops growing and the real entries
   go nowhere visible until the service is restarted or the log is rotated. You have silently blinded
   your own logging.
3. **It does not even apply to the real source.** The journal's files under `/var/log/journal/` are a
   structured binary format with internal hashes, not text. `sed` cannot touch them, and if it could,
   it would corrupt them. So the technique only ever works on the optional downstream copy.

#### The correct framing: redact a copy, keep the original

Sharing a log with a customer, a vendor, or a public write-up is a completely legitimate reason to
remove addresses. The rule is that redaction produces a *derivative artifact*. The original is never
touched.

```bash
# 1. Export the window you intend to share. Read-only; the original stream is untouched.
journalctl --facility=auth,authpriv --since "24 hours ago" -o short-iso --no-pager \
  > auth_export.log

# 2. Fingerprint the export before you alter anything, so you can prove later which
#    bytes the redaction was applied to.
sha256sum auth_export.log > auth_export.log.sha256

# 3. Redact into a NEW file. Note: no -i, and the input is the export, not the log.
sed -E 's/\b203\.0\.113\.9\b/REDACTED/g' auth_export.log > auth_redacted.log

# 4. Fingerprint the artifact you are actually handing over.
sha256sum auth_redacted.log > auth_redacted.log.sha256
```

The `\b` word boundaries are not decoration. An unanchored `203.0.113.9` also matches inside
`203.0.113.99`, so without them you can quietly mangle a *different* host's address into
`REDACTED9`. And the dots are escaped, because in a regex an unescaped `.` matches any character —
`192.168.1.100` as written in the lecture would also match `192x168y1z100`. Unlikely in practice, but
"unlikely" is not a standard.

To produce the file the assignment asks for from the `rsyslog` copy instead:

```bash
sudo cp -a /var/log/auth.log ./auth_source.log      # a copy, taken once
sed -E 's/\b203\.0\.113\.9\b/REDACTED/g' auth_source.log > auth_redacted.log
```

#### Two further points about redaction that are easy to get wrong

**Blanket redaction destroys the analysis.** Replacing every address with the same token means you can
no longer tell whether you were hit by one host a thousand times or a thousand hosts once — which is the
difference between a brute-force attempt and a distributed password spray. If the reader needs to
reason about the traffic, map each address to a stable pseudonym instead of flattening them all:

```bash
awk '{
        while (match($0, /[0-9]{1,3}(\.[0-9]{1,3}){3}/)) {
            ip = substr($0, RSTART, RLENGTH)
            if (!(ip in seen)) seen[ip] = "HOST-" (++n)
            gsub(ip, seen[ip])
        }
        print
     }' auth_export.log > auth_pseudonymized.log
```

Now `HOST-1` is consistently the same machine throughout the file, and the reader can count without
learning who it was.

**Addresses are not the only identifier in there.** Authentication logs also carry usernames, hostnames
from reverse DNS, session IDs, and — if someone has ever typed a password into a username prompt — the
password itself in a `Invalid user` line. Redacting only the IP and declaring the file safe is a common
and expensive mistake. Read what you are about to send.

#### While we are here: the journal can prove it was not tampered with

The journal has a built-in answer to the integrity problem that this task gestures at. Forward Secure
Sealing generates a key pair, keeps the sealing key on the host and gives you the verification key to
store elsewhere; entries are then sealed as they are written, so after-the-fact edits are detectable
even by someone who later gains root.

```bash
sudo journalctl --setup-keys           # prints the verification key - store it OFF this host
sudo journalctl --verify               # check consistency
sudo journalctl --verify-key=<key>     # check the seals
```

Both options are present in `journalctl --help` on this release. The reason this works and the reason
`sed -i` is so bad are the same reason: the value of a log is its integrity. Seal it, copy it, redact
the copy.

---

### Task 4 — The last 24 hours of `sshd` activity

```bash
journalctl -u ssh.service --since "24 hours ago" --no-pager > sshd_journal.log
```

Two details worth understanding rather than copying.

**`-u ssh.service` versus `_SYSTEMD_UNIT=ssh.service`.** The `_SYSTEMD_UNIT` field is set by journald
from the cgroup of the process that logged, so matching on it gives you exactly the messages that
`sshd`'s own processes emitted:

```bash
journalctl _SYSTEMD_UNIT=ssh.service --since "24 hours ago"
```

`-u` is broader: it adds messages *about* the unit from `systemd` itself (start, stop, failure) and
from the kernel's coredump handling. For an incident timeline you want `-u`, because "the service
restarted three minutes before the successful login" is exactly the kind of thing that matters. For
clean parsing you want `_SYSTEMD_UNIT`. I used `-u` here.

**`--since` accepts more than the obvious.** `"24 hours ago"`, `"yesterday"`, `"-1h"`, and absolute
`"2027-01-01 00:00:00"` all work, and `--until` bounds the other end. For a report, pin both ends to
absolute times — "the last 24 hours" means something different every time you run it, which makes the
output impossible to reproduce.

If `openssh-server` is not installed, as on my machine, the command is still correct and simply returns
`-- No entries --`. That is a true answer, not an error, and it is a good reminder to check that the
thing you are monitoring actually exists before trusting an empty result.

#### Make sure the journal survives a reboot

Everything above assumes the journal is persistent. On Ubuntu `/etc/systemd/journald.conf` ships
`#Storage=persistent` — commented, but `persistent` is also the compiled-in default behavior when
`/var/log/journal` exists, and the directory does exist on a normal install:

```bash
ls -ld /var/log/journal        # drwxr-sr-x root systemd-journal
journalctl --disk-usage        # "Archived and active journals take up ... in the file system."
```

If `/var/log/journal` is missing, journald falls back to `/run/log/journal` — tmpfs — and every log you
would need after a crash or an intrusion is gone at reboot. That is a one-line fix and it belongs in
every build:

```bash
sudo mkdir -p /var/log/journal
sudo systemd-tmpfiles --create --prefix /var/log/journal
sudo systemctl kill --kill-whom=main --signal=SIGUSR1 systemd-journald
```

And cap it so logs cannot fill the root filesystem, which is its own availability incident:

```ini
# /etc/systemd/journald.conf.d/10-limits.conf
[Journal]
Storage=persistent
SystemMaxUse=1G
MaxRetentionSec=90day
```

---

### The submission script

```bash
#!/usr/bin/env bash
# log_analysis.sh - collect and summarize SSH authentication activity.
#
# Produces, in the current directory:
#   ssh_failed_attempts.txt  failed/rejected SSH authentication attempts, last 24h
#   failed_ips_count.txt     source addresses from those attempts, by frequency
#   auth_redacted.log        a shareable copy with one address redacted
#   sshd_journal.log         all ssh.service journal activity, last 24h
#
# Reads logs only. Nothing here modifies a log, a service, or any system state.

set -euo pipefail

WINDOW="${WINDOW:-24 hours ago}"
REDACT_IP="${REDACT_IP:-203.0.113.9}"   # override: REDACT_IP=... ./log_analysis.sh
FAIL_RE='Failed password|Invalid user|Failed publickey|Connection closed by authenticating user'

# --- 1. Failed authentication attempts -------------------------------------
# The journal is the authoritative source: sshd and PAM write to it directly,
# and it is present even on images that have no rsyslog and so no auth.log.
journalctl -u ssh.service --since "$WINDOW" --grep "$FAIL_RE" --no-pager \
  > ssh_failed_attempts.txt || true

# Fallback for hosts that still run rsyslog and where the journal has been
# emptied or made volatile. zgrep so rotated, compressed files are included.
if [[ ! -s ssh_failed_attempts.txt && -r /var/log/auth.log ]]; then
    zgrep -hE "$FAIL_RE" /var/log/auth.log* > ssh_failed_attempts.txt || true
fi

# --- 2. Source addresses, by frequency -------------------------------------
# The field *after* the word "from" is the address. Finding it by its neighbor
# rather than by a fixed field number is what makes this correct on both
# "Failed password for root from ..." and "Failed password for invalid user
# admin from ...", which differ by two fields.
journalctl -u ssh.service --since "$WINDOW" --grep "$FAIL_RE" -o cat --no-pager \
  | awk '{ for (i = 1; i <= NF; i++) if ($i == "from") { print $(i+1); break } }' \
  | sort | uniq -c | sort -rn \
  > failed_ips_count.txt

# --- 3. A redacted copy for sharing ----------------------------------------
# The original log is never edited. We export a window, hash the export so the
# redaction is accountable to a known set of bytes, then write the redaction to
# a new file. \b and escaped dots keep 203.0.113.9 from also matching
# 203.0.113.99 or an unrelated string.
journalctl --facility=auth,authpriv --since "$WINDOW" -o short-iso --no-pager \
  > auth_export.log
sha256sum auth_export.log > auth_export.log.sha256
sed -E "s/\b${REDACT_IP//./\\.}\b/REDACTED/g" auth_export.log > auth_redacted.log
sha256sum auth_redacted.log > auth_redacted.log.sha256

# --- 4. Full ssh.service timeline ------------------------------------------
# -u rather than _SYSTEMD_UNIT= so that systemd's own messages about the unit
# (started, stopped, failed) appear in the timeline alongside sshd's.
journalctl -u ssh.service --since "$WINDOW" --no-pager > sshd_journal.log

printf 'Wrote: %s\n' ssh_failed_attempts.txt failed_ips_count.txt \
                      auth_redacted.log sshd_journal.log
```

Run it as a member of `adm` and `systemd-journal`, or under `sudo`. The `|| true` on the first
`journalctl` is there because an empty result is a legitimate outcome and should not abort the run under
`set -e`.

---

### What I would change in the assignment

- Task 1 should name the journal as the source and keep `auth.log` as the `rsyslog` fallback. As
  written, it teaches a check that returns a false "all clear" on any minimal image.
- Task 2's `$11` should be replaced with a field-relative lookup. The fixed column is wrong on the
  majority of real brute-force lines.
- Task 3 should say explicitly that logs are never edited in place, and that redaction produces a copy.
  The lecture's `sed -i` example on `/var/log/syslog` should be removed; it breaks `rsyslog`'s file
  handle and destroys the evidentiary value of the log.

---

*Checked on Ubuntu 26.04 LTS "Resolute Raccoon", kernel 7.0.0-48-generic, systemd 259 (259.5-0ubuntu3.4),
rsyslog 8.2512.0-1ubuntu4.5, jq 1.8.1, in January 2027. Executed on the machine: the `rsyslog`/`auth.log`
presence checks, `apt-cache depends ubuntu-minimal`, `apt-mark showmanual`, every `journalctl` invocation
including `--grep`, `--facility`, `-o json`, `-o cat` and `--disk-usage`, the `jq` and `awk` extraction
pipelines (against this host's PAM authentication-failure records, since no `openssh-server` is installed),
`journalctl --help` for the `--setup-keys`/`--verify` options, and the `journalctl(1)` man page for the
`--grep` case-sensitivity rule. Reasoned from documentation and not executed: the OpenSSH message strings
(`Failed password`, `Invalid user`), since there is no `sshd` on this host, and the `journald.conf.d`
persistence change, which would alter system state.*
