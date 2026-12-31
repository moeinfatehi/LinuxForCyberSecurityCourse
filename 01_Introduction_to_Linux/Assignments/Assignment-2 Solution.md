### Comparison Paper: The Free Software Movement vs. the Open Source Initiative

#### A note on what this file is

The assignment asks for a 1500-word essay. Reproducing a 1500-word essay here would be the wrong thing to commit to a repository — it invites copying rather than thinking, and a graded essay has to be in your own voice. What follows instead is the **analysis** a strong essay would be built on: the history, the people, the genuine points of agreement and disagreement, and the argument about impact. The final section maps it onto a 1500-word structure with a word budget per part.

Read it, disagree with parts of it, and write your own.

#### The short version of the distinction

Both movements want the same four practical things: that you can run software for any purpose, read its source, modify it, and redistribute it — the freedoms the [Philosophy of Free Software](../Lectures/02_Philosophy_of_Free_Software.md) lecture numbers 0 through 3. They disagree about *why* this matters.

The Free Software Movement treats those freedoms as an **ethical entitlement**. Withholding source code from a user is a wrong done to that user, regardless of whether the resulting software is any good. The Open Source Initiative treats open development as a **superior engineering and business methodology**. Publishing source produces better software, faster, with more contributors, and that is the case to make to a company.

It is a difference in justification rather than in specification — which is precisely why it has been so durable and so bitter. People who agree about almost every concrete question can still disagree about what the project is for.

#### The Free Software Movement

**Origins.** Richard Stallman announced the GNU Project in September 1983, with the goal of building a complete Unix-compatible operating system that users would be free to study and change. The Free Software Foundation followed in 1985. As the lecture notes, the motivation came out of his experience at the MIT AI Lab, watching a sharing culture dissolve as software became a licensed product. The often-told printer-driver story — being refused the source to a Xerox printer he wanted to fix — is the compact version of the grievance.

**The four freedoms.** Freedom 0 (run for any purpose), 1 (study and modify, requiring source access), 2 (redistribute copies), and 3 (distribute modified versions). The FSF's position is that software failing any of these is an injustice to its users.

**Copyleft and the GPL.** This is the movement's genuine innovation, and the thing most often missed in student essays. Copyleft uses copyright law against itself: the GNU General Public License grants broad permissions but requires that derivative works carry the same license. The effect is that freedoms cannot be stripped out downstream. A permissive license says "do what you like, including making it proprietary"; the GPL says "do what you like, except close it."

Stallman's framing — "free as in free speech, not as in free beer" — exists because English conflates liberty and price. The ambiguity is not incidental to this comparison; it is one of the stated reasons the other camp wanted different vocabulary.

**Key figures:** Richard Stallman; the FSF as an institution; Eben Moglen as the legal architect of the GPL.

#### The Open Source Initiative

**The triggering event.** In January 1998, Netscape announced it would release the source of Navigator — the first time a major commercial vendor had done something like this. The announcement was influenced by Eric Raymond's 1997 essay *The Cathedral and the Bazaar*, which argued that open, distributed development ("the bazaar") produces better results than closed, centrally planned development ("the cathedral").

Netscape's decision created an immediate problem: there was now a commercial audience willing to listen, and the available vocabulary was "free software," which business audiences heard as "zero-cost" or as ideological.

**The naming.** At a strategy meeting in Palo Alto on 3 February 1998, the term **"open source"** was adopted. It was proposed by **Christine Peterson** — a detail worth including, because essays routinely misattribute it to Raymond or Perens. The Open Source Initiative was founded shortly afterwards by **Eric Raymond** and **Bruce Perens**.

**The Open Source Definition.** Perens wrote it by adapting the **Debian Free Software Guidelines**, which he had drafted for Debian the previous year. The OSD's ten criteria include free redistribution, source availability, permitted derived works, no discrimination against persons, groups, or fields of endeavor, and technology neutrality.

That lineage is the most useful single fact in this comparison. The OSI did not invent a new standard for what counts as acceptable licensing. It took a distribution's internal policy document, generalized it, and made it the industry's reference — which is why a Debian-derived system like the Ubuntu we install in module 02 is not incidentally related to this history but is a direct product of it.

**Key figures:** Eric Raymond, Bruce Perens, Christine Peterson, Tim O'Reilly as a convener and publicist.

#### What they actually agree on

Essays tend to overstate the conflict. The agreement is substantial:

- **Near-identical license lists.** The great majority of licenses approved by the OSI are also considered free by the FSF, and vice versa. GPL, LGPL, Apache 2.0, BSD, and MIT are on both lists. For a practitioner choosing a license, the two bodies almost always give the same answer.
- **Source availability is non-negotiable** for both. Neither accepts "you may look at the source but not modify it."
- **No discrimination on use.** Both reject licenses that forbid commercial use or specified applications — a point that regularly surprises people who assume free software is anti-commercial.
- **Both oppose the same adversary**: software you cannot inspect, fix, or move away from.

#### Where they genuinely differ

**Framing and what it licenses you to say.** The FSF argues that "open source misses the point" — that promoting these freedoms on efficiency grounds concedes the argument, because if closed development ever proved more efficient the case would collapse. The OSI's counter is that an efficiency argument persuades the people who actually control engineering budgets, and that adoption is what delivers freedom in practice. Both positions are coherent. Which is correct depends on an empirical question about how institutions change their minds.

**Attitude to permissive licensing.** The FSF accepts permissive licenses as free but regards copyleft as strategically necessary. Open source advocacy is generally comfortable with permissive licensing as a first-class choice. This is the difference with the largest practical consequences — it decides whether a company can build a proprietary product on your code.

**Institutional role.** The OSI operates a formal license-approval process and functions as a standards body; "OSI-approved" is a checkable status. The FSF maintains a license commentary list and a philosophical corpus, and is an advocacy organization rather than a certifier.

**The modern flashpoint: source-available licensing.** The clearest contemporary test came when companies adopted licenses that provide source code while restricting commercial use — MongoDB's Server Side Public License, Elastic's relicensing in 2021, and HashiCorp's move of Terraform to the Business Source License in 2023, which prompted the OpenTofu fork. The OSI declined to approve the SSPL as open source. Both movements, from different premises, reached the same verdict: source visibility without the right to use and redistribute freely is not what either term means. That convergence under pressure is good evidence that the shared core is real, and it is a much stronger essay conclusion than restating the 1998 split.

#### Impact on software development, and on Linux specifically

**The combination that made Linux possible.** As the History lecture sets out, GNU had tools and no working kernel; Linux had a kernel and no system. Their joining produced GNU/Linux. But licensing is what made that joining *durable*. Because the kernel is under GPLv2, no vendor has ever been able to take Linux proprietary. Every company improving it — IBM, Intel, Red Hat, Google, and the rest — has had to publish those improvements, so their work accumulated in one shared upstream rather than fragmenting into incompatible private forks. Compare the commercial Unix era, where each vendor's variant diverged and the ecosystem split. Copyleft is the structural reason Linux consolidated where Unix dissolved.

**The GPLv2 / GPLv3 split.** In 2007 the FSF released GPLv3, adding provisions against "tivoization" — hardware that runs GPL software but uses signature checks to refuse modified builds. Linus Torvalds and most kernel developers declined to move, keeping the kernel at GPLv2. The reasoning was essentially the open-source one: the anti-tivoization clause pursued a freedom goal at the cost of making the license harder for hardware vendors to adopt. The kernel remains GPLv2 today. This is the sharpest available illustration of the two philosophies producing different answers on a real decision with lasting effects — and it is a boot-security topic too, since signed-boot mechanisms are exactly what the tivoization clause was aimed at.

**Android as the hybrid.** Android keeps the Linux kernel under GPLv2, because it must, while most of the userspace above it is Apache 2.0 — permissive by deliberate choice, so manufacturers can ship proprietary layers. Android is the world's most deployed Linux and is simultaneously the free software movement's biggest numerical success and a demonstration of how permissive licensing above a copyleft kernel lets vendors keep users out of most of the stack.

#### The security dimension — the angle this course should take

Licensing is not an abstraction for a security practitioner; it determines what you are permitted to do when you find a problem.

Under either definition you may read the source, write a patch, and redistribute the fix. Against proprietary software you can usually do none of these, and may be contractually barred from the reverse engineering needed to find the bug at all. That is the practical payoff of the shared core.

But the famous claim that "given enough eyeballs, all bugs are shallow" — Raymond's Linus's Law, from *The Cathedral and the Bazaar* — has aged into a cautionary tale, and a serious essay should say so. Heartbleed (2014) sat in OpenSSL, among the most widely deployed code on earth, for roughly two years. Shellshock (2014) was in Bash for far longer. Log4Shell (2021) was in a ubiquitous Java library. And the xz-utils backdoor discovered in 2024 (CVE-2024-3094) was inserted deliberately by a contributor who had spent years earning maintainer trust on an under-resourced project — a direct attack on the social process that "many eyes" assumes.

The honest conclusion is that open source provides the *capability* to audit, which is necessary but nowhere near sufficient. The eyeballs have to actually exist and be funded. This reframes the licensing debate usefully: the question is no longer only whether source is available, but whether the ecosystem supports the maintainers it depends on. Debian's Reproducible Builds work, discussed in the Assignment 1 solution, is one of the concrete answers.

#### Turning this into the 1500-word essay

Suggested structure and budget:

| Section | Words | Content |
|---|---|---|
| Introduction | 150 | State the thesis: identical requirements, different justifications, and the difference matters. |
| Free Software Movement | 250 | 1983 GNU, 1985 FSF, four freedoms, copyleft and the GPL. |
| Open Source Initiative | 250 | Netscape 1998, the Palo Alto meeting, Peterson's coinage, OSD from the DFSG. |
| Similarities | 200 | Overlapping license lists, source requirement, no use discrimination. |
| Differences | 250 | Ethics vs. methodology; copyleft vs. permissive; certifier vs. advocate; the SSPL case. |
| Impact on Linux | 300 | GPLv2 preventing proprietary forks; the GPLv3 split and tivoization; Android. |
| Conclusion | 100 | Where they converge under pressure, and what that says about the shared core. |

Advice on writing it. Take a position rather than concluding that both sides have a point — the convergence on source-available licensing is a defensible thesis and makes a better paper than neutrality. Get Christine Peterson's attribution right. Make sure the DFSG-to-OSD link appears; it is the fact that demonstrates you read past the summary articles. Cite primary sources — gnu.org's philosophy pages, opensource.org's definition and history, the Debian Social Contract, and Raymond's essay — rather than secondary blog posts, and quote the four freedoms and the OSD criteria accurately rather than paraphrasing them. If there is room, the security paragraph on the limits of "many eyeballs" is what will distinguish the essay in a cybersecurity course from the same essay written for a history course.

---

Written against Ubuntu 26.04 LTS in January 2027. Nothing in this solution required executing commands; the dates, attributions, license positions, and CVE references are from project documentation (gnu.org, opensource.org, debian.org) and the public CVE record. The one machine-checked claim is the Debian lineage of Ubuntu referenced from the Assignment 1 solution.
