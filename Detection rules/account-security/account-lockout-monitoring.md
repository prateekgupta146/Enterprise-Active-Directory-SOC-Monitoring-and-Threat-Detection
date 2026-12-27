

# Detection: Repeated Account Lockouts

## 1. Detection Overview

**Detection ID:** AD-ACC-003

**Detection Name:** Repeated Active Directory Account Lockouts

**Category:** Account Security Monitoring

**Severity:** Medium to High, depending on context

**Primary Event ID:** 4740

## 2. Objective

Identify repeated account lockout events that may indicate suspicious authentication activity or operational authentication failures.

Repeated lockouts can be associated with:

- Brute-force attempts.
- Password spraying.
- Stale credentials in services.
- Applications using outdated passwords.
- Legitimate users repeatedly entering incorrect credentials.

## 3. Relevant Windows Event

**Event ID 4740 — A user account was locked out.**

Useful fields include:

| Field | Description |
|---|---|
| TargetUserName | Locked account |
| SubjectUserName | Account associated with the event, where populated |
| CallerComputerName | Computer associated with the lockout, when available |
| Computer | System recording the event |
| TimeCreated | Lockout timestamp |

The caller computer field may be unavailable or insufficient to identify the original authentication source. Correlate with relevant authentication events.

## 4. Detection Logic

Identify accounts with repeated lockout events over a defined monitoring period.

Suggested investigation criteria:

- Multiple lockouts affecting the same account.
- Lockouts affecting several accounts within a short period.
- Repeated lockouts involving privileged accounts.
- Lockouts associated with unusual authentication failures.

Thresholds should be based on observed environment behavior and the configured domain lockout policy.

## 5. Detection Workflow

```mermaid
flowchart TD
    A["Collect Event ID 4740"] --> B["Identify Locked Account"]
    B --> C["Review Lockout Frequency"]
    C --> D["Identify Caller Computer"]
    D --> E["Correlate Event ID 4625"]
    E --> F["Review Authentication Sources"]
    F --> G["Check for Shared Patterns"]
    G --> H["Document Investigation"]
```

## 6. Investigation Checklist

1. Identify the affected account.
2. Review the number and frequency of lockouts.
3. Identify the caller computer, if available.
4. Correlate relevant failed logons.
5. Review authentication protocols and logon types.
6. Determine whether several accounts are affected.
7. Check for stale service credentials.
8. Verify whether the activity is expected.

## 7. False Positive Considerations

- Expired credentials stored in applications.
- Scheduled tasks using old passwords.
- Mobile devices with cached credentials.
- Repeated user password mistakes.
- Automated service authentication failures.

## 8. Recommended SOC Response

- Preserve the relevant lockout and authentication events.
- Identify the likely source of repeated failures.
- Verify the activity with the account owner or system administrator.
- Escalate suspicious patterns to the identity security team.
- Follow approved account recovery procedures.

## 9. MITRE ATT&CK Mapping

**Potential technique:** T1110 — Brute Force.

A lockout event alone does not establish brute-force activity. Additional authentication evidence is necessary.

## 10. Validation Status

**Status:** Detection specification documented; implementation and testing pending.

