# Detection: Unexpected Administrative Account Activity

## 1. Detection Overview

**Detection ID:** AD-PRIV-002

**Detection Name:** Suspicious Activity Involving Administrative Accounts

**Category:** Privilege Escalation Monitoring

**Severity:** High — subject to investigation

**Primary Event IDs:** 4624, 4648, 4672

## 2. Objective

Identify unusual authentication and account activity involving privileged Active Directory accounts.

Administrative accounts have access to sensitive infrastructure. Their misuse or compromise can create significant security risks.

## 3. Relevant Windows Events

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4648 | Explicit credentials used |
| 4672 | Special privileges assigned to a new logon |

Event 4672 indicates that special privileges were assigned to a logon session. It is not automatically evidence of privilege escalation or malicious activity.

## 4. Detection Logic

Investigate privileged account activity involving:

- Logons from unexpected workstations.
- Administrative access at unusual times.
- Explicit credential usage in unexpected contexts.
- Administrative authentication from systems not normally used for administration.
- Unexpected privileged activity following suspicious authentication failures.

Detection requires an inventory or reference list of authorized administrative accounts and systems.

## 5. Detection Workflow

```mermaid
flowchart TD
    A["Collect Administrative Authentication Events"] --> B["Identify Privileged Account"]
    B --> C["Review Source and Destination"]
    C --> D["Inspect Logon Type"]
    D --> E["Review Explicit Credential Events"]
    E --> F["Correlate Special Privilege Events"]
    F --> G["Compare with Normal Activity"]
    G --> H["Document Investigation"]
```

## 6. Investigation Checklist

- Which privileged account was involved?
- Was the source workstation authorized?
- Was the destination system expected?
- What logon type was recorded?
- Was explicit credential usage observed?
- Were special privileges assigned?
- Was the activity approved?
- Were suspicious processes or account changes observed afterward?

## 7. False Positive Considerations

- Authorized remote administration.
- Scheduled maintenance.
- IT support operations.
- Approved server management.
- Administrative automation.

## 8. Recommended SOC Response

If the activity appears suspicious:

1. Verify the administrative account owner.
2. Review authentication events and source systems.
3. Correlate with endpoint telemetry.
4. Check for unexpected group membership changes.
5. Escalate suspected credential compromise.
6. Follow approved privileged-account protection procedures.

## 9. MITRE ATT&CK Mapping

Potential mappings:

- **T1078 — Valid Accounts**
- **T1098 — Account Manipulation**

Select mappings based on the observed behavior, not merely the presence of administrative privileges.

## 10. Validation Status

**Status:** Detection specification documented; implementation and testing pending.

