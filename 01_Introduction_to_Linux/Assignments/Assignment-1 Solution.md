### Research and Presentation on a Linux Distribution — Debian

#### A note on what this file is

The assignment asks for a 10-minute presentation delivered in a class session. A git repository cannot hold a graded presentation, so what follows is the **substance** a strong submission would be built from: the research, organized the way the talk should be organized. The last section explains how to turn it into the actual 10-minute artifact. Do the research work first and the slides second — a deck assembled before the research is done always shows.

#### Why I chose Debian

The assignment offers Ubuntu, Fedora, or Debian as examples. I picked Debian deliberately, because it sits upstream of two systems this course depends on. Ubuntu, which we install in module 02, is a Debian derivative, and Kali, the security distribution referenced throughout the course, is also built from Debian. You can see the relationship recorded on any Ubuntu machine:

```bash
grep -E '^(ID|ID_LIKE)=' /etc/os-release
```

On the Ubuntu 26.04 machine I wrote this on, that prints `ID=ubuntu` and `ID_LIKE=debian`. Understanding Debian therefore explains the package tooling, release vocabulary, and policy culture of most of the systems a security practitioner will actually touch. Choosing Ubuntu or Fedora is equally valid for the assignment — the research structure below transfers to either.

#### Founding and history

Debian was announced by Ian Murdock in August 1993, while he was an undergraduate at Purdue. The name is a contraction of Debra and Ian — his then-girlfriend's name and his own. The motivation was dissatisfaction with how existing distributions were assembled: they were maintained largely by individuals, with no documented process for what belonged in the system or how it should be put together.

Murdock set out the reasoning in the **Debian Manifesto** in January 1994. Its central argument is that a distribution should be maintained openly and collectively, in the spirit of the Linux kernel and the GNU tools, rather than as a private product. This is the single most important fact about Debian for the purposes of this course: Debian is a *governance* project as much as a software project, and almost everything distinctive about it follows from that.

The milestones worth putting on a timeline:

- **1993** — Project announced by Ian Murdock. Early development is sponsored for a period by the Free Software Foundation.
- **1996** — Bruce Perens becomes project leader. Debian adopts `dpkg` as its package format and begins using Toy Story codenames, starting with 1.1 "buzz".
- **1997** — The **Debian Social Contract** and the **Debian Free Software Guidelines (DFSG)** are published, drafted primarily by Perens with input from the developer body. This is Debian's constitutional moment.
- **1998** — The DFSG is adapted, by Perens, into the **Open Source Definition** for the newly founded Open Source Initiative. Debian's licensing policy became the industry's licensing policy. (This connects directly to Assignment 2 — see that solution.)
- **1999** — APT arrives, giving Debian dependency-resolving package management over the network. Commercial and community derivatives begin appearing.
- **2004** — Ubuntu launches as a Debian derivative with a time-based release cadence and commercial backing from Canonical.
- **2005 onward** — Debian settles into a roughly two-year stable release rhythm, with a formal freeze process.
- **Current status at the time of writing** — Debian 13 "trixie" is the stable release, published in 2025; Debian 14 carries the codename "forky". Debian remains entirely community-governed, with no owning company.

#### Governance, because it is the actual feature

Debian elects a **Debian Project Leader** annually by a Condorcet vote of the developer body, and operates under a written **Debian Constitution** that defines the powers of the leader, the technical committee, and the developers as a whole. Contested decisions are settled by **General Resolution** — a formal vote.

The **Social Contract** commits the project to five promises, of which the ones that matter technically are: Debian will remain 100% free software; the project will give back to the free software community; it will not hide problems, including keeping its bug tracker public; and its priorities are its users and free software.

"We will not hide problems" is a security-relevant commitment, not a slogan. It is why Debian's bug tracker and security advisories are fully public, and why embarrassing defects get published rather than quietly patched.

#### Key features and benefits

**Package management.** `dpkg` handles individual package installation; APT sits above it and resolves dependencies, fetches from mirrors, and manages upgrades. The APT toolchain is what Ubuntu inherits, so every `apt install` later in this course is Debian machinery.

**Debian Policy Manual.** A long, enforced specification describing how packages must behave — where files go, how init scripts work, how dependencies are declared. It is the reason a Debian system is predictable: package maintainers are not free to invent their own conventions. For an administrator, this means the filesystem hierarchy covered in module 02 is actually reliable rather than aspirational.

**Release architecture.** Debian maintains several suites simultaneously:

- **stable** — frozen, security-supported, changes only for fixes. The server choice.
- **testing** — the staging area that becomes the next stable.
- **unstable** (permanently codenamed "sid") — where new versions land first.
- **experimental** — for packages too disruptive even for unstable.

Understanding this is practical knowledge: "Debian is old" is a statement about *stable* specifically, and it is a deliberate trade of software freshness for predictability.

**Architecture breadth.** Debian officially supports a wide range of CPU architectures, well beyond x86-64 and ARM. This matters for embedded and appliance work, which is where a lot of security assessment happens.

**Longevity of support.** Each stable release receives security support from the Debian Security Team for roughly three years, extended afterwards by the separately organized Debian LTS effort.

**Reproducible Builds.** Debian originated and still leads the Reproducible Builds project, which aims to make it possible to independently verify that a published binary really was built from the published source. This is a direct answer to a supply-chain attack: without reproducibility, "the source is open" does not tell you anything about the binary you installed.

#### Typical use cases and user base

- **Servers and infrastructure.** Debian stable's conservatism is exactly what you want for something that must stay up and receive only security fixes.
- **A base for other distributions.** Ubuntu, Kali, Linux Mint's LMDE edition, Raspberry Pi OS, Proxmox VE, and many appliance firmwares are Debian derivatives. This is arguably Debian's largest real-world footprint.
- **Embedded and specialized hardware**, on the strength of its architecture support.
- **Organizations with a free-software mandate**, including public-sector bodies, because the Social Contract makes the licensing position unambiguous.
- **Experienced administrators and developers** who prefer explicit configuration over a vendor's defaults.

The user base skews toward people who maintain systems professionally. Debian's installer and defaults assume you know what you are choosing, which is a reasonable description of both its strength and its barrier to entry.

#### Security angle — for a cybersecurity course, lead with this

Three things are worth saying to a security audience, and a presentation that includes them will be more interesting than one that recites release dates.

**The Debian Security Team and DSAs.** Debian publishes Debian Security Advisories with CVE references, and backports security fixes into the frozen stable version rather than shipping new upstream releases. A consequence that confuses people constantly: the version string of a package on Debian stable may look outdated while the vulnerability is actually patched. Version-number-based vulnerability scanning produces false positives against Debian and Ubuntu for exactly this reason, and knowing that is directly useful assessment knowledge.

**The 2008 OpenSSL entropy failure (CVE-2008-0166).** A Debian maintainer removed a line from OpenSSL's random number seeding code in response to a memory-checker warning. The result was that keys generated on affected Debian and Ubuntu systems for about two years were drawn from a space small enough to enumerate — every SSH and SSL key produced in that window was predictable and had to be regenerated. It is the best available teaching case for several things at once: distribution patching is part of your trust boundary; a change that looks like cleanup can be catastrophic in cryptographic code; and "open source means someone would have noticed" is a hope, not a control. Debian's own handling of it — public advisory, detector tools, full disclosure — is the Social Contract's "we will not hide problems" being honored under maximum embarrassment.

**Reproducible Builds as a supply-chain control.** Covered above; frame it as the mitigation for the class of attack where the source is clean and the shipped binary is not.

#### Turning this into the 10-minute presentation

Ten minutes is roughly 8–10 slides and about 1,200–1,400 spoken words. It is far less than the material above, so the work is cutting.

A structure that fits:

1. **Title and framing** (30s) — "Debian: the distribution underneath your distribution."
2. **Origin** (1 min) — Murdock 1993, the Manifesto's argument, the name.
3. **Timeline** (1.5 min) — five or six dated points only, not the full list.
4. **Governance** (1.5 min) — Social Contract, DFSG, elected leader. Make the argument that this is the product.
5. **Technical features** (2 min) — APT, Policy Manual, stable/testing/unstable, architectures.
6. **Who uses it and why** (1.5 min) — servers, derivatives, the Ubuntu and Kali lineage.
7. **Security case study** (1.5 min) — the 2008 OpenSSL bug. This is the slide people will remember.
8. **Close** (30s) — one sentence on why it matters to this course.

Practical notes: put the DFSG-to-Open-Source-Definition link on the governance slide, because it is the fact that most surprises an audience. Keep the timeline to dates and six-word labels; say the detail out loud rather than printing it. Rehearse once against a clock — the security case study is the section that always overruns, and cutting the architecture list is the cheapest way to buy the time back. Cite debian.org, the Debian Constitution, and the CVE record for the OpenSSL item on a final references slide.

If the submission is a file rather than a live talk, export the deck to PDF and attach the speaker notes, since the notes are where the argument actually lives.

---

Researched and written against Ubuntu 26.04 LTS (kernel 7.0.0-48-generic) in January 2027. The `ID_LIKE=debian` lineage claim was verified by reading `/etc/os-release` on that machine; the historical dates, the Social Contract, the DFSG-to-OSD relationship, and the CVE-2008-0166 account are from project documentation and the public CVE record rather than from anything executed here.
