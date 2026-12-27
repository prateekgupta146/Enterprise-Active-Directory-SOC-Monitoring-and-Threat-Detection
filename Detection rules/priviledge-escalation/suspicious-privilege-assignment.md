

# Detection: Suspicious Privilege Assignment

## 1. Detection Overview

**Detection ID:** AD-PRIV-003

**Detection Name:** Unexpected User Rights Assignment

**Category:** Privilege Escalation Monitoring

**Severity:** High — subject to investigation

**Primary Event IDs:** 4704, 4705

## 2. Objective

Monitor changes to user rights and privileges that may increase an account's access to sensitive system resources.

Unexpected assignment of powerful user rights may allow accounts to perform actions beyond their normal responsibilities.

## 3. Relevant Windows Events

| Event ID | Description |
|---|---|
| 4704 | A user right was assigned |
| 4705 | A user right was removed |

Additional event 4672 may provide context about special privileges assigned to a logon session.

These events have different meanings: an assignment event records a user-right change, while event 4672 records special privileges associated with a logon.

## 4. Detection Logic

Identify changes to sensitive user rights and investigate:

- Unexpected assignment of administrative rights.
- Changes affecting sensitive service or system accounts.
- Assignments initiated by unexpected accounts.
- Changes occurring outside approved maintenance.
- Multiple privilege changes affecting the same account.

Examples of sensitive rights to review include:

- Act as part of the operating system.
- Back up files and directories.
- Restore files and directories.
- Debug programs.
- Impersonate a client after authentication.

The actual significance depends on the target system and security configuration.

## 5. Detection Workflow

```mermaid
flowchart TD
    A["Collect Events 4704 and 4705"] --> B["Identify User Right"]
    B --> C["Identify Affected Principal"]
    C --> D["Identify Initiating Account"]
    D --> E["Assess Privilege Sensitivity"]
    E --> F["Verify Change Authorization"]
    F --> G{"Unexpected Assignment?"}
    G -->|"No"| H["Record Expected Change"]
    G -->|"Yes"| I["Review Related Security Events"]
    I --> J["Document Findings"]
```

## 6. Investigation Checklist

1. Identify the user right that changed.
2. Identify the account or security principal affected.
3. Identify the account initiating the change.
4. Determine the system where the change occurred.
5. Review the relevant security policy.
6. Verify whether the change was approved.
7. Check for subsequent privileged activity.
8. Correlate with relevant authentication and process events.

## 7. False Positive Considerations

- Approved Group Policy changes.
- Legitimate server configuration.
- Security baseline deployment.
- Authorized system administration.
- Software installation or maintenance.

## 8. Recommended SOC Response

- Preserve the relevant events.
- Verify the change with system administrators.
- Assess the security impact of the assigned right.
- Review other changes made by the initiating account.
- Escalate unauthorized changes.
- Recommend reverting inappropriate assignments through approved change management.

## 9. MITRE ATT&CK Mapping

Potential mapping:

- **T1098 — Account Manipulation**, when the evidence supports unauthorized modification of account privileges.

A user-right assignment event alone does not establish malicious privilege escalation.

## 10. Validation Status

**Status:** Detection specification documented; implementation and testing pending.

