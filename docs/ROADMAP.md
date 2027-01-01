# Course Improvement Roadmap

This document is the plan for turning this repository from a set of published lecture notes into
a course someone can take from start to finish and know whether they passed. It is written against
the tree as it stands: every line count, file reference and defect below was checked against the
repository, and the judgements are deliberate — several sections exist mainly to say no to things
that look like obvious additions.

The repository currently holds 37 lectures across ten modules, 4,807 lines of lecture text,
33 assignments with 22 solutions, and a 113-question quiz in English and Persian. The problem is
not volume. It is that almost none of it is checkable, and nothing tells a learner what order to
read it in or whether they have understood it.

## Status, 1 January 2027

The survey below was taken against commit `461f1e3`, before three of its own Tier 0 items were
carried out. Those three have since landed, and the text has deliberately not been rewritten around
them, so read sections 1 and 5 as the state of the tree at the time of the survey rather than as
the state today:

- **Navigation and the quizzes** (Tier 0, item 1) — done in `a70f91a`. The main README now carries
  a "How to Use This Course" section and a module reference table, each module README links its own
  quiz range, and `quiz/README.md` explains the three quiz files. The Topic 3 mislabelling and the
  shifting heading levels described under "Two cross-cutting defects" were fixed at the same time.
  The inline bolded answers remain, so the rest of that criticism stands.
- **The missing assignment solutions** (Tier 0, item 2) — done in `613dfa5`. All 33 assignments now
  have a write-up, which makes the "22 solutions" figure above, the Solutions column in section 1's
  table, and the per-module remarks for modules 01, 02, 03, 09 and 10 out of date. The same change
  gave every write-up a `.md` extension and consistent numbering, which closes the format split
  described in section 3, item 8 — though the contribution standard asked for there is still not
  written.
- **The factual and currency fixes** (Tier 0, item 3) — *partly* done in `ce7b2ae`, which covers
  modules 07 and 09 and the dead resource links. `dnf`, the deb822 `.sources` format and `debsums`
  are all in module 07 now, so the three "appears nowhere" claims about them no longer hold.
  Module 01's distribution lecture is untouched: the RHEL-as-parent-of-Fedora error, the "YUM for
  Fedora" line and the CentOS popularity ranking are still in the tree exactly as described below.

Nothing else in this plan has been started. The line counts throughout were taken before all three
merges and have not been recounted.

---

## 1. Where each module stands

The first thing visible from a line count is that README length is inversely correlated with
content depth in this repository. Modules 05–09 front 323–602 lines of lectures each behind
READMEs of 29–33 lines. Modules 01–03 carry the longest module READMEs in the course — 45, 42 and
45 lines — in front of its thinnest content: 176–238 lines of lectures. The early modules were
written when the structure mattered most and the content least; the later ones were written the
other way round and never had their front matter brought up to date. Module 10 is the one
exception in the right direction: 56 lines of README over 1,172 lines of lectures, the largest
README over the largest module.

| Module | README | Lectures | Lecture lines | Assignments | Solutions | Standing |
|---|---:|---:|---:|---:|---:|---|
| 01 Introduction to Linux | 45 | 4 | 215 | 2 | 0 | Conceptual only; factually wrong in places |
| 02 System Installation and Architecture | 42 | 4 | 238 | 3 | 2 | Thin and dated |
| 03 Boot Process and Security | 45 | 4 | 176 | 3 | 0 | Worst gap in the course |
| 04 Command Line Mastery | 44 | 3 | 605 | 4 | 4 | Substantial; one real gap |
| 05 Networking and Firewalls | 31 | 3 | 323 | 3 | 3 | Uneven; promises it does not keep |
| 06 User and Permission Management | 30 | 3 | 450 | 4 | 4 | Best-balanced module |
| 07 Package and Software Management | 33 | 5 | 602 | 4 | 4 | Substantial but most dated |
| 08 Scheduled Tasks and Process Management | 29 | 2 | 430 | 3 | 3 | Substantial but cron-centric |
| 09 System Monitoring and Logs | 31 | 3 | 596 | 3 | 2 | Substantial; dated on journald |
| 10 Linux Hardening and Network Security | 56 | 6 | 1,172 | 4 | 0 | Broad, shallow per topic |

### 01 — Introduction to Linux

Conceptual only, with no commands at all. For an introduction that is acceptable; a learner needs
the history and the free-software argument before the shell.

What is not acceptable is that the distribution lecture is wrong. Its "Inheritance of Main Distros"
section lists Red Hat Enterprise Linux as the parent of both Fedora and CentOS, when Fedora is
RHEL's *upstream*, not its descendant — and the same lecture contradicts itself forty lines
earlier, where Fedora is described correctly as "a testing ground for features that may be
included in Red Hat Enterprise Linux later." It also ranks CentOS fourth "by popularity" when
CentOS Linux is end-of-life; the lecture acknowledges the Stream transition in a half-sentence and
then leaves the ranking standing. Rocky and AlmaLinux, which are what people actually deploy in
that slot now, appear nowhere in the repository. The same lecture names "YUM for Fedora" in its
list of package managers.

Needs: those corrections; a short "choose your lab distribution" decision aid, since the course
assumes Ubuntu without ever arguing for it; and the kernel-versus-userland distinction, which the
course never makes explicit anywhere despite needing it in modules 02, 03 and 08.

### 02 — System Installation and Architecture

Thin and dated. VirtualBox is presented as the only virtualization route — KVM, libvirt, QEMU and
Vagrant appear nowhere in the repository, and the only mention of any alternative is a
contributor's solution file that happens to use VMware Workstation. The partitioning advice tells
learners to "create at least two partitions: one for the root (`/`) and one for swap", when Ubuntu
has defaulted to a swapfile for years and the guidance omits the EFI system partition that its own
UEFI install actually requires. There is no automation anywhere in the module.

Most of this is fixed by the reproducible lab in section 3 rather than by rewriting the lecture.

### 03 — Boot Process and Security

The thinnest module in the course and the one furthest from its own promises. Its README states
that learners will "implement security measures such as full disk encryption and secure boot
configurations." Its four lectures contain not a single fenced code block — zero, across all 176
lines. The one utility named anywhere in the module, `grub-mkpasswd-pbkdf2`, appears only as prose
describing what it would do. The assignments then ask learners to configure Secure Boot, set up
LUKS and set a GRUB password, with no commands to work from and no solutions in the tree.

On a security-critical subject this is the single worst gap in the course.

Also missing: systemd-boot and unified kernel images; the distinction between measured and
verified boot, which the lecture blurs by discussing TPM and Secure Boot as one topic; TPM2 PCR
policy; `systemd-analyze blame` and `critical-chain`; and kernel lockdown.

### 04 — Command Line Mastery

Substantial, at 605 lines across three lectures, and the assignments all have solutions.

One real gap: nothing on scripting discipline. `set -euo pipefail` appears nowhere in the
repository. Lecture 03 has a "Best Practices in Shell Scripting" section covering security,
maintainability and performance, and it never mentions quoting, error modes or `shellcheck` — the
only `set` option it teaches is `set -x` for debugging. Its own examples demonstrate the problem:
`if [ $USER == 'root' ]` with an unquoted variable, `if [ $? -eq 0 ]` as the recommended way to
check status, and a shebang written `#! /bin/bash`.

The module's existing solution files make the case better than any argument. "Assignment-3
Solution" contains an unterminated string (`log_messages "system update finished`), an
operator-precedence bug where `&& ... || echo ... && exit 1` exits on success, a loop that tests
`[[ -d $i ]]` against the loop *index* rather than the array element, `while read -r file: do ...
done` written on one line without separators, and `/temp` and `/var/temp` where `/tmp` and
`/var/tmp` were meant. "Assignment-4 Solution" ends with `chmod u+x file_name` and
`./file_name.sh` as live statements inside the script itself. Module 07's "Assignment-01 Solution"
greps `'^dev'` instead of `'^deb'` from a misspelled `/etc/apt/souces.list`, and its
"Assignment-03 Solution" downloads from `ftu.gnu.org`.

Needs: a short "writing scripts that do not break" lecture, and `shellcheck` as part of the
submission standard. `shellcheck` is already linked in this module's own resources file, so this
is making an existing recommendation binding rather than introducing a new tool.

### 05 — Networking and Firewalls

Uneven. Lecture 02 is 188 lines; lecture 03 is 49. Split lecture 02.

Worse, lecture 03 does not cover what the course says it covers. The main README links it as
"Setting Up Secure Remote Connections (SSH, OpenVPN)", the module objectives promise "remote
connections using SSH and VPNs", and the lecture's own conclusion refers to "using VPNs" — but the
lecture covers SSH and SCP and nothing else. OpenVPN is never mentioned in it. WireGuard is
covered, but in module 10 lecture 04, three modules away from the lecture that promises it.

Missing: fluency with `ss`, which appears nowhere in the course outside quiz answers while
`netstat` is taught as current in both module 09 and module 10; netplan, which is Ubuntu's actual
network configuration layer and is never mentioned; systemd-resolved and DNS. `ifconfig` is
correctly labelled deprecated and then given equal billing with `ip` anyway. Key generation is
taught as `ssh-keygen -t rsa -b 4096`; ed25519 appears nowhere in the repository.

On nftables the course is better than it looks: the module README lists it and lecture 02 has a
working section on it. The problem is ordering. `iptables` comes first and gets the most space,
`firewalld` comes second on an Ubuntu lab where `ufw` is the native frontend, and nftables comes
third as "a newer tool that aims to replace iptables." Invert that.

### 06 — User and Permission Management

Solid, and the best-balanced module in the course: 450 lines over three lectures, four
assignments, four solutions. Setuid, setgid, the sticky bit and POSIX ACLs are all covered with
runnable examples.

PAM is the notable absence, though not quite in the way it first appears. PAM is used in module 10
— `pam_pwquality` for password policy, the Google Authenticator module for 2FA, `pam_tally2` for
account lockout — but it is never explained anywhere, and module 06, where authentication belongs,
does not mention it. Learners are given PAM configuration lines to paste without being told what a
PAM stack is or what `required` means. The `pam_tally2` example is additionally obsolete:
it was removed from Linux-PAM in favour of `pam_faillock`.

Also worth adding: Linux capabilities as the alternative to setuid. `getcap` and `setcap` appear
nowhere in the course.

### 07 — Package and Software Management

Substantial at 602 lines, and the most dated material in the course. `apt-get` is used throughout
— 38 occurrences in this module alone and more in five others. `yum` is used as the working
Red Hat tool with 36 occurrences across lectures 03 and 05, while `dnf` is named exactly once, in
a single line of lecture 01. There is no mention of the deb822 `.sources` format, no
`/etc/apt/keyrings`, no `signed-by`, and no explanation of why `apt-key` was removed;
`add-apt-repository ppa:` is the only repository mechanism taught. The worked PPA example is
`deadsnakes` and `python3.9`, and the build-from-source example pins `wget-1.21.1`.

The module also spends 133 lines on RPM in a course whose lab is Ubuntu, which makes it the
lowest-value block of text in the repository.

What it is missing is the topic that now matters most here: package integrity and supply chain.
`debsums` appears nowhere. See item 8 in section 2.

### 08 — Scheduled Tasks and Process Management

Substantial at 430 lines across two lectures, and cron-centric. systemd timers are what you
actually use on a modern server, and they do not appear at all: no `.timer` unit, no
`OnCalendar=`, no `systemd-run`, anywhere in the repository.

### 09 — System Monitoring and Logs

Substantial at 596 lines, and dated on the rsyslog-versus-journal question. Lecture 02 is built
entirely on syslog and logrotate; journald appears as a sub-section of lecture 03, two thirds of
the way through the module, and is never positioned as what it actually is on Ubuntu — the primary
log store. `netstat` is taught here as a current tool.

Missing the analysis-at-scale material described in section 2: structured fields, `-o json` and
`journalctl --grep` are all absent.

### 10 — Linux Hardening and Network Security

The largest module at 1,172 lines over six lectures, broad but shallow per topic, and the only
module with four assignments and no solutions at all.

Its README advertises SELinux and AppArmor. Lecture 01 names them in five lines and then states
outright that "this course will not dive deeply into SELinux or AppArmor." Lecture 02 does give
AppArmor a single `apparmor_parser -r` invocation, with no profile syntax and no `aa-status`.
The README also advertises Snort and Metasploit, which appear only in the resources list.

Assignment 3 still teaches TCP Wrappers and `/etc/hosts.allow`, which is obsolete — libwrap
support was removed from OpenSSH in 2014. Lecture 04 teaches the same thing in section 1.3.

### Two cross-cutting defects

**The English quiz gives away its own answers.** All 113 questions in `quiz/quiz.md` have their
correct option bolded inline, and all 113 in `quiz/quiz-fa.md` do too. That makes `quiz/key.md`,
which lists the same 113 answers, entirely redundant, and it makes the quiz unusable as an unseen
self-test — a learner cannot attempt a question they can already see the answer to.

**The quiz skips module 03 and mislabels its own sections.** The 113 questions cover nine of the
ten modules; module 03 has no questions at all. The internal numbering is also broken: there is no
"Topic 1" heading, module 02's questions sit under `## Topic2`, and `## Topic3` in fact contains
module 04's three lectures. There is no Topic 4. Numbering then resumes correctly at "Topic 5:
Networking and Firewalls" and stays correct through Topic 10. So the mislabelling is confined to
the one section — but it is the section covering the course's most-used module, and heading levels
shift mid-file too, from `##`/`###` for topics 2–3 to `###`/`####` for topics 5–10.

Module 03 is not entirely unexamined: its assignment file ends with three short free-text
questions. Those are a seed for the missing set, not a substitute for it.

### Remove the SEO keyword blocks

Modules 01 and 02 carry a `## SEO Keywords` block in their READMEs — "Linux training", "Linux
course online", "Linux for beginners" and the like. No other module has one. Remove them. To a
learner they read as content-farm residue, and they undercut the credibility of everything above
them on the page. The course should earn search traffic from real structure — learning outcomes, a
glossary, cross-links between modules — rather than from a keyword list. Sections 3.3 and 3.4 are
the replacement.

---

## 2. Topics a 2027 Linux-for-security course should cover

This section is a set of decisions, refusals included. A course is defined as much by what it
leaves out as by what it covers, and the list of things this course will not teach is the part
worth reading.

### Add — these belong here

**1. Containers and container security, as a new module 11.**
A 2027 Linux engineer meets Linux through containers more often than through a VM. The namespace
and cgroup material also pays back retroactively: it explains the process isolation introduced in
module 08, which the course currently presents without a mechanism.

Scope: namespaces, cgroups v2, rootless Podman, dropped capabilities, read-only root filesystems,
seccomp profiles, image provenance.

Keep Kubernetes and orchestration **out**. The moment they go in, this stops being a course about
Linux.

**2. systemd service hardening.**
The highest value per page of anything on this list. `systemd-analyze security` hands a learner a
numeric score and a concrete list of fixes, which is exactly the feedback loop this course does
not currently have anywhere. `ProtectSystem=`, `PrivateTmp=`, `NoNewPrivileges=`,
`CapabilityBoundingSet=` and `SystemCallFilter=` are immediately applicable to any service a
learner runs.

Attach a lecture to module 03, which already introduces systemd and badly needs commands, and a
fuller one to module 10.

**3. auditd and the audit framework, expanded in place.**
Not a new module. Module 10 lecture 05 already introduces auditd with install and start commands,
and Assignment 4 already requires configuring it to watch `/etc/passwd`. What is missing is depth:
rule syntax, keys, `ausearch` and `aureport`, what is actually worth watching, and the performance
cost of watching too much. Low effort, high return, and it closes the gap between what Assignment
4 asks for and what the lectures support.

**4. AppArmor yes, SELinux only in outline.**
The lab is Ubuntu, so AppArmor is what is actually enforcing on the learner's own machine.
`aa-status`, `aa-complain` and profile syntax are usable the same day they are taught.

SELinux deserves one honest lecture on the model and on where learners will meet it — RHEL estates
— and no more. Authoring SELinux policy is a course of its own, and teaching it badly on an Ubuntu
lab is worse than not teaching it. This also makes good on a promise module 10's README already
makes and its lectures do not keep.

**5. Log analysis at scale, narrowly scoped.**
Not "deploy an ELK stack". That is an infrastructure course, and it breaks the laptop-sized lab
constraint in section 3.

Instead: journald's structured fields and `-o json`, `journalctl --grep`, remote journal
forwarding, and the analysis skills themselves — baselining, frequency analysis, and noticing the
*absence* of logs. Those transfer to any SIEM a learner later sits in front of. A particular tool
does not.

**6. Linux incident response and forensics basics, as a new module 12.**
The course's strongest potential differentiator. It is the topic most often searched alongside
"Linux for security" that this course does not have, and it is the natural destination for
everything in modules 08, 09 and 10 — a learner who can read processes, logs and permissions is
one step away from triage, and nothing currently takes that step.

Scope: order of volatility; live triage with `ss -tunap`, walking `/proc`, and `lsof`; timeline
building from filesystem timestamps; persistence hunting across systemd units, cron,
`authorized_keys` and `LD_PRELOAD`; memory acquisition awareness; and the discipline of not
contaminating evidence.

Deep disk forensics and malware reverse engineering stay out.

**7. Secrets handling, as a lecture rather than a module.**
It is short, and it repairs a hazard the course currently teaches by omission. No assignment
instructs a learner to hardcode a credential outright, but several ask for unattended scripts that
need one and never say where the secret should live: module 10 Assignment 2 asks for a script that
compresses and encrypts a backup with `gpg`, and Assignment 1 asks for a `system_hardening.sh`
that sets up SSH key authentication. `umask` appears nowhere in the repository.

Scope: why environment variables leak (`/proc/*/environ`, `ps`), systemd `LoadCredential=`,
permissions and `umask`, `gpg` and `age`, the risk in ssh-agent forwarding, and the rule that a
secret committed to git is a leaked secret.

Attach to modules 04 and 10.

### Add later, lower priority

**8. Supply chain and package integrity.**
This is also how module 07 gets modernized: the most dated module in the course, repaired by the
most current topic on this list.

Scope: how apt actually verifies packages — signed `Release` files, `/etc/apt/keyrings`, and why
`apt-key` was removed; `debsums`; the xz-utils backdoor as a case study; SBOMs; reproducible
builds.

Fund it by cutting the 133-line RPM lecture down to a short orientation.

**9. eBPF-based observability — last, and one awareness-level lecture only.**
This is genuinely where Linux observability and runtime security have gone. `bpftrace`, Falco and
Tetragon are what the field is using, and a 2027 course that never says the word looks stale.

But it is the hardest thing on this list to teach well, it wants kernel headers and root, and the
payoff for a learner who has not yet mastered `ps` and `journalctl` is close to zero. Three
runnable `bpftrace` one-liners at the end of module 09. Do not build a module around it.

**10. Configuration management — do not teach it, use it.**
The sharpest recommendation in this section: do not teach Ansible as a subject. Use it to build
the reproducible lab in section 3.5.

The learner picks up automation literacy as a by-product of provisioning their own environment,
which is how people actually learn it. A standalone "introduction to Ansible" lecture competes
with far better-resourced courses, adds twenty pages, and differentiates this course from nothing.

### Decline

These are the obvious additions, and they are refused on purpose.

- **Kubernetes and orchestration.** Dilutes a Linux course into a platform course. See item 1.
- **SELinux policy authoring.** A course of its own, and worse than useless taught badly on an
  Ubuntu lab. See item 4.
- **Deploying ELK, Splunk or Wazuh.** That is a SOC tooling course. The analysis skills transfer;
  the deployments do not, and they will not fit the lab constraint. See item 5.
- **Kernel exploitation and privilege-escalation CTF content.** Tempting for this audience, and
  declined anyway: it changes who the course is for, and it multiplies the maintenance burden on a
  single-maintainer repository, because exploit material goes stale faster than anything else here.
  It belongs in a separate offensive track, not in this one.
- **Cloud-provider-specific hardening** — AWS IAM, Azure, and the rest. Not Linux, and obsolete on
  a schedule set by someone else's product team.

---

## 3. What the course lacks as a teaching product

Everything in section 2 is content. This section is about whether the content can be used, and it
matters more.

**1. A learner path with prerequisites.**
The main README is a flat list of 37 lecture links under ten headings, with no statement of what
depends on what. Add `docs/LEARNING_PATH.md`: explicit prerequisites per module, two tracks, and
an honest statement of who the course is not for.

The two tracks are a fast path for someone who already administers Linux and wants only the
security material — 03 → 06 → 09 → 10 — and the full path through all ten modules in order.

**2. Time estimates per module.**
In each module README and as a table in the main README. Estimated honestly from the content as
it stands: roughly 1.5–2 hours each for modules 01–03, 4–6 hours each for 04, 07 and 10, and
around 35 hours in total. Label it an estimate and revise it after the first cohort rather than
defending the first guess.

**3. Learning outcomes that can be tested.**
Modules 05–09 have "Module Objectives" that are not testable. "Understand and configure network
interfaces in Linux" is not something a learner can check, and neither is "Understand and manage
user accounts and group memberships" or "Understand and use system monitoring tools". Every
objective in those five modules begins with "Understand".

Rewrite each as an outcome tied to a specific assignment and specific quiz questions: *given a
host with a misconfigured firewall, identify the listening ports with `ss` and close them with
`nft`*. Module 10's objectives are closer to usable already and can serve as the pattern.

This is the cheapest credibility win on the whole list.

**4. A glossary, at `docs/GLOSSARY.md`.**
The course uses well over a hundred technical terms with no definitions anywhere. Most of its
traffic arrives from search, which means most readers land mid-course with no anchor — on a
lecture about PAM stacks or nftables chains, with nothing to click.

Link each term from the module README where it first appears. It is also a search asset that is
honestly earned, which is the direct replacement for the keyword blocks in section 1.

**5. A reproducible lab.**
The largest structural gap in the repository. The course assumes a hand-built VirtualBox VM, so
every learner's environment differs, and no assignment can be reliably graded or self-checked.

Add `lab/`: a Vagrantfile with both libvirt and VirtualBox providers, or a `cloud-init` user-data
file, plus a short Ansible playbook. It should produce a "target" host and an "analyst" host on a
private network.

Two hosts, because the assignments that most need to be checkable are exactly the ones that are
meaningless on a single machine. Module 05 Assignment 3 asks a learner to set up SSH key
authentication and "test SSH access"; module 05 Assignment 2 asks them to block a specific source
IP; module 09 Assignment 3 asks them to grep failed SSH logins out of `/var/log/auth.log`; module
10 Assignment 4 asks them to configure fail2ban to block an address after five failed attempts.
On a fresh single-host VM there are no failed logins to find and no peer to block. Six of the 33
assignments are in this position, and they are concentrated in modules 05, 09 and 10 — the
security material the course is named for.

Constraint: it must run on a laptop with 8 GB of RAM. Publish the expected end state, so solutions
can be checked against something.

While doing this, fix the dangling reference: four assignment files instruct learners to "submit
your scripts via the course's submission platform." There is no submission platform. The lab's
published end state is what replaces it.

**6. Self-check questions per module.**
These largely already exist and are simply hidden. There are 113 questions covering nine of the
ten modules, in both English and Persian, sitting in one undifferentiated file at the end of the
repository with their answers bolded in place.

Re-cut them into per-module sets placed under each module; move the inline answers out into
`quiz/key.md`, which already has all 113 and is currently redundant, so the questions can be
attempted cold; and write the roughly dozen missing questions for module 03, using its existing
three free-text assignment questions as the starting point. Fix the Topic 3 mislabelling and the
heading levels while the file is open.

This is re-cutting existing material rather than new writing, which makes it one of the
highest-value items per hour in the entire plan.

**7. A capstone.**
As `11_Capstone/` or `capstone/`: hand the learner a deliberately misconfigured host, built by the
lab tooling from item 5, and ask for a hardening report — inventory, findings with severities,
remediation applied, evidence, and before-and-after `lynis` and `systemd-analyze security` scores.

Neither tool is currently used in the course: `lynis` is mentioned once in prose in module 02, and
`systemd-analyze` not at all. Both belong here, because both produce a number a learner can show
moving.

This is the artifact a learner can show an employer, and it is what turns a repository into a
course people finish rather than browse.

**8. A contribution standard.**
The repository has already merged contributor pull requests — three merges to date, two of them
from an outside contributor — and solutions have arrived in two incompatible formats. Modules 04
through 09 carry extension-less annotated scripts named `Assignment-01 Solution`; module 02 has
markdown write-ups named `Assignment-2 Solution.md`. Even the numbering is inconsistent within a
single directory, where `Assignment-1 Solution` sits beside `Assignment-02 Solution`.

Add `CONTRIBUTING.md` and a one-page solution style guide: file naming, whether a solution is a
script or a write-up, shebang and `set -euo pipefail`, and `shellcheck` clean before submission.

It is about an hour of work and it is the direct cause of the inconsistency already in the tree.

---

## 4. Hafez Academy as a route onward

This section is a recommendation to be decided on, not a settled plan. Nothing here should be built
before the owner has chosen whether to build any of it.

The recommendation is a single clearly-labelled "where to go next" section, not marketing. Three
options, in order of integrity:

**A `docs/NEXT_STEPS.md` listing several routes a graduate can take**, with Hafez Academy named
alongside genuinely useful free alternatives — Linux Foundation material, OverTheWire's Bandit, and
the LPIC and Linux+ objectives. Naming the alternatives is precisely what makes naming your own
thing credible. A list with one entry is an advertisement; a list with five, one of which is yours,
is a recommendation.

**Mapping the course's modules onto the Academy's skill graph**, so a learner can see for
themselves what this course covers and what the Academy adds, instead of being told to sign up.
The Academy's defensive-security and foundations tracks are the natural continuation of modules 09
and 10.

**Offering the Academy as the lab** for learners who would rather not build a VM. The Academy
already runs browser-reachable labs, and this course's weakest point is exactly its lab story.
This is the most honest form of cross-promotion available here, because it solves a problem the
learner actually has rather than creating one.

Two things to rule out explicitly:

- **Do not gate the solutions or the capstone behind an Academy signup.** The repository's value is
  that it is complete and free under GPL-3.0. Gating the parts that make it checkable would remove
  exactly what section 3 is trying to add.
- **Do not put a signup call-to-action at the top of the README.** Most of this repository's
  traffic arrives from search and most of its stars arrived in the last year; it is working as an
  open front door. A paywall at the door would cost more trust than it returns.

---

## 5. Sequencing and effort

Four tiers. Effort figures are for one person working on this and nothing else, and the hard items
are not under-promised.

### Tier 0 — days, not weeks. Highest value per hour.

| Item | Effort | Unblocks |
|---|---|---|
| Wire up navigation and surface the existing quizzes | ~2h | Makes 113 existing questions and 22 existing solutions findable |
| Fill the remaining assignment solution gaps (11 of 33 missing: modules 01, 03, 09, 10) | ~1 day | Every assignment becomes self-checkable |
| Fix the factual errors catalogued in section 1 | ~2h | Stops the course teaching wrong things while the rest is rebuilt |
| Rewrite all ten modules' objectives as testable outcomes | ~3h | Every later item has something to be measured against |
| Add `CONTRIBUTING.md` and the solution style guide | ~1h | Stops new contributions adding to the format split |

### Tier 1 — the next month. Structural, and it gates everything after it.

| Item | Effort | Unblocks |
|---|---|---|
| Build the reproducible lab (`lab/`, two hosts, 8 GB ceiling) | 2–3 days to a working setup, plus 1 day testing on a cold machine | Every assignment, the capstone, and module 12 |
| Re-cut the quiz into per-module self-checks, strip inline answers, add module 03's questions, fix the Topic 3 numbering | ~1 day | Per-module self-assessment; makes `key.md` meaningful |
| Learning path, time estimates and glossary | ~2 days, mostly the glossary | Search landings, the fast path, and the SEO block removal |

Do all of this before writing any new lecture content.

### Tier 2 — the quarter. New content, in this order.

| Item | Effort | Unblocks |
|---|---|---|
| Rebuild module 03: real commands, systemd-boot and UKIs, TPM2, plus the systemd hardening lecture | 3–4 days | Closes the worst gap in a security-critical module; gives module 10 its hardening basis |
| Modernize module 07 and add the supply-chain lecture, cutting RPM to an orientation | 2–3 days | Removes the most dated material; the cut funds the addition |
| Write the new containers module (11) | 4–5 days | Retroactively explains module 08's process isolation |
| Add the AppArmor lecture and real auditd depth to module 10 | 2–3 days | Makes module 10's README true; supports its Assignment 4 |
| Add systemd timers to module 08; refresh module 05 for `ss`, nftables-first, netplan and WireGuard | ~3 days | Brings the two most dated-but-sound modules current |

Module 03 goes first because it is the worst gap in a security-critical module, not because it is
the easiest.

### Tier 3 — once the above is solid.

| Item | Effort | Unblocks |
|---|---|---|
| Incident response and forensics module (12) | 5–7 days | The course's main differentiator — and worthless without the tier 1 lab |
| The capstone | 2–3 days, once module 12 and the lab exist | The artifact a learner can show an employer |
| Secrets, log-analysis-at-scale and eBPF lectures | 2–3 days together | Closes the remaining section 2 items |
| Persian translation of the highest-traffic material | Scoped separately | The Persian quiz already exists and is the evidence that the audience is there |

### Two honest notes

**The total.** Roughly six to eight focused weeks of one person's time to get through tier 2, after
which this would be a genuinely strong course. Tiers 0 and 1 alone are about two weeks, and they
would move it from "notes someone published" to "a course you can take." If time is short, that is
where to stop — not somewhere in the middle of tier 2 with half a containers module written.

**The maintenance cost.** Every version-pinned command in this course is a future correction
waiting to happen. `python3.9`, `wget-1.21.1`, `pam_tally2`, `apt-key`, the CentOS ranking — all of
these were correct once. Prefer prose that points at `man` pages over pinned versions and exact
output, and plan one currency sweep per Ubuntu LTS release.

### What not to do

Do not grow the lecture count before the lab exists. The course's problem is not volume — it
already has 4,807 lines of lectures and nearly 6,900 lines of instructional material once
assignments, resources and module READMEs are counted. The problem is checkability and navigation,
and more lectures make both worse.
