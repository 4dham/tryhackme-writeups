# The PNPT report, the debrief, and room writeups

**When you reach for this:** the engagement is over and the clock has started on the report. This is the PNPT exam report structure as TCM Security publishes it, fillable, plus the debrief. On the exam the report is written in the two days after the five day engagement, and it is one of the four things you must pass. It is where people lose the exam.

## What TCM actually requires

From TCM's own certification page and sample report:

- Five full days for the engagement, then **two additional days to write the report**.
- Four things must be completed to pass: OSINT to gather intel on the network, Active Directory exploitation through to compromising the exam domain controller, **a detailed, professionally written report**, and **a live 15 minute debrief** in front of TCM's assessors, who are all senior penetration testers.
- Zero flags. It is a pentest, not a CTF.
- All tools are allowed, including AI tools, but you **must disclose where, why and how you used them in the report**. Using AI to generate your answers, or getting help from another person, is not allowed.

What TCM does not publish is a mandated section list, page count or file format. The standard is that the document reads like a real client deliverable. The structure below is the one TCM uses in its own published sample internal penetration test report, so following it is the safest way to look like the thing they grade against.

## Report structure, in TCM's own order

1. **Cover page.** Client name, "Security Assessment Findings Report", date, project reference (for example `Democorp-2025-001`), version.
2. **Table of contents.** Built from heading styles, not typed by hand.
3. **Confidentiality statement.** Who owns the document and who may share it.
4. **Disclaimer.** A test is a snapshot in time; findings reflect the window tested.
5. **Contact information.** A table with the client contact and the tester, with titles and emails.
6. **Assessment overview.** Dates, the frameworks you worked to (TCM's sample cites NIST SP 800-115 and the OWASP Testing Guide v4), and the phases: planning, discovery, attack, reporting.
7. **Assessment components.** What kind of test this was, in a paragraph a non-tester can follow.
8. **Finding severity ratings.** The table you will use for every finding, with CVSS v3 ranges (see below).
9. **Risk factors.** Definitions of likelihood and impact, so your ratings are defensible.
10. **Scope, scope exclusions, client allowances.** Hosts in scope, what you were told not to do (usually DoS and social engineering), and anything the client gave you: credentials, diagrams, firewall changes.
11. **Executive summary.** One to two pages: scoping and time limitations, a summary of the testing, **key strengths and weaknesses**, and the vulnerability summary and report card.
12. **Technical findings.** One block per finding, in the shape below, ordered by severity.
13. **Additional scans and reports.** Tool output, scan files and supporting evidence.

## Severity ratings TCM uses

| Severity | CVSS v3 range | What it means |
|---|---|---|
| Critical | 9.0 - 10.0 | Straightforward exploitation, usually system level compromise. Patch immediately. |
| High | 7.0 - 8.9 | Harder to exploit but leads to elevated privileges, data loss or downtime. Patch soon. |
| Moderate | 4.0 - 6.9 | Not directly exploitable, or needs extra steps. Patch after the high issues. |
| Low | 0.1 - 3.9 | Not exploitable, but reduces attack surface. Next maintenance window. |
| Informational | N/A | No vulnerability. Context, observations, or a strength worth naming. |

CVSS is a support for the rating, not a replacement for it. State likelihood and impact in words, then let the number back it up.

## The finding, fillable

Use this block for every finding. The field names are TCM's.

```
Finding [PREFIX]-00[N]: [Category] - [Short description] ([Severity])

Description:
[What the issue is, where it is, and what it allows. If it chained into
something bigger, say so here. Two or three sentences a technical reader
can act on.]

Risk:
Likelihood: [High / Moderate / Low] - [why it is that likely: credentials
needed, exposure, effort]
Impact: [High / Moderate / Low] - [what an attacker gains: data, systems,
domain]

System(s):
[Hostname, IP, or the scope object affected]

Tools Used:
[The tools or manual steps that found it]

References:
[Vendor docs, CWE, CIS benchmark, hardening guide]

Evidence:
Figure 1 - [caption]
Figure 2 - [caption]
[Every screenshot taken during the engagement, not reconstructed later]

Remediation:
- [Specific change, at the level of a setting or a configuration]
- [Second specific change if the fix has parts]
```

## Worked skeleton, so the shape is obvious

This is a filled example for a common, non-exam-specific finding. Replace the content, keep the shape.

```
Finding IPT-004: Insufficient Hardening - SMB Signing Not Required (High)

Description:
SMB signing is not required on domain-joined hosts in the tested range. An
attacker with a foothold on the internal network can relay authentication
to these hosts and act as the relayed account.

Risk:
Likelihood: High - no credentials are needed beyond a captured
authentication attempt, and the tooling is public.
Impact: High - relayed authentication led to administrative access on a
file server during testing, and from there to credential material.

System(s):
File server range 10.10.20.0/24, hosts listed in Appendix A.

Tools Used:
Nmap (smb2-security-mode), Responder, ntlmrelayx

References:
Microsoft SMB signing guidance, CIS Benchmark for Windows Server

Evidence:
Figure 1 - SMB signing disabled across the range
Figure 2 - Relayed authentication returning a shell

Remediation:
- Require SMB signing on all domain computers through Group Policy.
- Monitor for unsigned SMB traffic during the rollout.
```

## Executive summary, the part that gets read

- Two pages maximum. Dates, scope in a sentence, then one sentence per finding with its ID so a reader can jump.
- **Key strengths and weaknesses** as two bullet lists. TCM's sample names the strengths first. Naming what the client does well is not padding, it is what makes the weaknesses credible.
- Then the report card: a table of finding, severity and one-line recommendation. A reader who stops here should still know what to fix first.

## The debrief, 15 minutes

- You show photo ID, then present to the assessors as if they were the client.
- Cover the vulnerabilities at a level a manager follows, then walk through how you compromised the domain controller. That path is the story, so rehearse it as a story: where you started, what the first foothold was, how you moved, what gave you the domain.
- Expect questions on anything you claim. If you cannot explain a step, do not present it as a step.
- Fifteen minutes is short. Time yourself, twice. Most people overrun on the technical detail and run out before the impact and the fixes.

## Where people lose the exam

- Leaving the report until the two report days and finding the screenshots were never taken. Capture evidence during the engagement.
- A technical dump with no executive summary. The assessors read the summary first.
- Severity inflated on everything, which reads as inexperience, or a Critical rated Low, which reads as not understanding the chain.
- Missing scope, exclusions and allowances. It is the section that proves you ran the engagement properly.
- Forgetting to disclose AI tool use, which TCM now requires explicitly.
- No debrief rehearsal. A strong engagement that falls apart on the call does not pass.

## Room writeups

Room writeups live here too, one folder per room, written from [00-Templates](../00-Templates/):

```
06-Writeups/NN-room-name/
|-- README.md
`-- screenshots/
```

| # | Room | Module | Date | Writeup |
|---|---|---|---|---|
| 1 | [Room name] | [01-Nmap / 02-Enumeration / 03-Web-Hacking / ...] | [YYYY-MM-DD] | [Read](./01-room-name/) |

Same rules as the exam: no flags, no answers, evidence captured while you work.

## Sources

- TCM Security, PNPT certification page (exam format, pass requirements, tool and AI disclosure): https://certifications.tcm-sec.com/pnpt/
- TCM Security, "What is a Penetration Testing Report?" by Aaron Wilson, Red Team Lead (report sections, finding anatomy, informational findings): https://tcm-sec.com/what-is-a-penetration-testing-report/
- TCM Security, sample internal penetration test report, April 2025 (structure, severity table, finding layout): https://media.tcm-sec.com/uploads/2025/10/TCM-Internal-Penetration-Test-Sample-Report.pdf
- TCM Security, "AI Tools and Certification Exams", May 2026 (disclosure requirement): https://tcm-sec.com/ai-tools-and-certification-exams/
- TCM Security, "How to Pass the PNPT Exam First Time" by Alex Olsen (document as you go): https://tcm-sec.com/how-to-pass-the-pnpt-exam-first-time/

Checked December 2026. TCM changes exam terms; the PNPT page is the authority on the day.
