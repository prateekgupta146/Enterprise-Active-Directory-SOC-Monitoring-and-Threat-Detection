

# Detection: Suspicious Account Modification

## 1. Detection Overview

**Detection ID:** AD-ACC-002

**Detection Name:** Unexpected Account Modification and Password Reset Activity

**Category:** Account Security Monitoring

**Severity:** Medium to High, depending on context

**Primary Event IDs:** 4738, 4723, 4724

## 2. Objective

Identify unexpected changes to Active Directory user accounts and suspicious password-management activity.

Account modifications may affect identity attributes, account configuration, or authentication security.

An unauthorized password reset or modification can indicate misuse of administrative access or an attempt to compromise an account.

## 3. Relevant Windows Events

| Event ID | Description |
|---|---|
| 4738 | A user account was changed |
| 4723 | An attempt was made to change an account password |
| 4724 | An attempt was made to reset an account password |
| 4722 | A user account was enabled |
| 4725 | A user account was disabled |

An attempted password change or reset does not necessarily mean the operation succeeded. Review the event outcome and surrounding evidence.

## 4. Detection Logic

Identify account-management events and investigate:

- Password resets initiated by unexpected accounts.
- Changes to sensitive or privileged accounts.
- Unexpected account enablement.
- Account modifications outside approved administrative activity.
- Multiple account changes associated with one initiating account.

Suggested investigation priority increases when an unexpected change affects a privileged account.

## 5. Detection Workflow

```mermaid
flowchart TD
    A["Collect Account Management Events"] --> B["Identify Event Type"]
    B --> C["Identify Initiating Account"]
    C --> D["Identify Affected Account"]
    D --> E["Review Change Context"]
    E --> F["Check Administrative Authorization"]
    F --> G{"Unexpected Activity?"}
    G -->|"No"| H["Record as Expected Activity"]
    G -->|"Yes"| I["Correlate Authentication and Group Events"]
    I --> J["Document Findings"]
```

## 6. Investigation Checklist

- Which account initiated the change?
- Which account was modified?
- Was the affected account privileged?
- Was the action approved?
- Did the change occur during an expected maintenance period?
- Were multiple accounts modified?
- Were subsequent successful logons observed?
- Did group membership or account permissions change afterward?

## 7. False Positive Considerations

- Approved help-desk password resets.
- Routine administrative maintenance.
- Automated identity provisioning.
- Password-management workflows.
- Employee account lifecycle operations.

## 8. Recommended SOC Response

If the activity appears suspicious:

1. Preserve the relevant event records.
2. Verify the action with the identity administration team.
3. Review the affected account's recent authentication history.
4. Examine any related privilege changes.
5. Escalate if unauthorized activity is suspected.
6. Follow approved account recovery and incident response procedures.

## 9. MITRE ATT&CK Mapping

**Potential technique:** T1098 — Account Manipulation.

Use this mapping only when the investigation supports unauthorized manipulation of an account.

## 10. Validation Status

**Status:** Detection specification documented; implementation and testing pending.

