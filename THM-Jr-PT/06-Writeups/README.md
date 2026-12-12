# Writeups, reporting and the debrief

**When you reach for this:** you found something and need to write it so a client can act on it, or you are about to sit the debrief.

## Order of operations

1. Write the finding while it is fresh: title, severity, evidence, impact, fix.
2. Keep one note per finding, not one paragraph per hour.
3. Build the report top down: summary, scope, findings, then detail.
4. Re-read it as a developer who has to fix it, then as a manager who has to approve the budget.

## The finding, in five lines

1. **Title** naming the flaw and where it is: "Command injection in the ping diagnostic endpoint".
2. **Severity** with a reason. Critical means full compromise without interaction.
3. **Evidence**: the request and a summary of the response. Never a flag, password or hash.
4. **Impact**: one sentence in the client's world, not the attacker's.
5. **Remediation**: specific. "Validate the `host` parameter against an allowlist", not "improve input validation".

## Report structure

- **Executive summary**: two paragraphs. What you were asked to do, what you found, what it means.
- **Scope and assumptions**: hosts, dates, credentials, what was out of bounds.
- **Findings**, ordered by severity, each in the five line shape above.
- **Attack path**: how the findings chain together. This is the part clients read twice.
- **Remediation plan**: grouped by effort, not by finding number.
- **Appendix**: raw command output and tool versions.

## The debrief

- Lead with the path, not the list. "We got in through the VPN appliance, then to the file server, then to domain admin" is what the room remembers.
- Name the three fixes that would have broken the chain. Everything else is secondary.
- Have the evidence open. If you cannot show the request, do not claim the finding.
- Say what you did not test. Gaps stated are credibility; gaps discovered later are not.

## Room writeups

```
06-Writeups/NN-room-name/
├── README.md
└── screenshots/
```

`NN` is the order I did the room in, so the list reads as a progression. No flags in screenshots, ever.

| # | Room | Module | Date | Writeup |
|---|---|---|---|---|
| 1 | [Room name] | [01-Nmap / 02-Enumeration / 03-Web-Hacking / ...] | [YYYY-MM-DD] | [Read](./01-room-name/) |

## Traps

- A finding with only a payload is a walkthrough. A finding with only "high risk" is a guess.
- Severity inflated on everything reads as inexperience. Rank honestly and say why.
- Writing "the client should patch" as a remediation. Which host, which version, which setting.

## Background

Finding a vulnerability proves you can break something. Explaining it so it gets fixed is the part that gets paid for, and it is the part an examiner reads first.

## Room notes

<!-- Room-specific: reporting notes, what the debrief would cover. -->
- [Add per room]
