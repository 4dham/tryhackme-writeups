# Findings - [ROOM / LAB NAME]

Severity scale I use: Critical (full compromise, no interaction), High (direct path to sensitive access), Medium (needs a condition or a chain), Low (information leak or hardening gap), Info (observation only).

| ID | Title | Severity | Affected | Evidence | Impact | Remediation | Status |
|---|---|---|---|---|---|---|---|
| F-01 | [e.g. Anonymous SMB share exposes backup files] | High | [host or service] | [command run and what it showed] | [what an attacker gains] | [concrete fix] | Open |
| F-02 | [e.g. Service account with a weak password policy] | Medium | [domain or host] | [evidence] | [impact] | [fix] | Open |

## Writing rules

- Evidence is a command and a summary of its output. Never a flag, a password or a hash.
- Impact is one sentence a non-technical manager would understand.
- Remediation is specific: "disable anonymous access on this share", not "improve security".
- If I cannot state the impact, the finding is not confirmed yet.
