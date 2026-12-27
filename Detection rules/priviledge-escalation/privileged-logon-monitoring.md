

# Detection: Privileged Logon Monitoring

## 1. Detection Overview

**Detection ID:** AD-PRIV-004

**Detection Name:** Monitoring of Privileged Authentication Sessions

**Category:** Privilege Escalation Monitoring

**Severity:** Medium to High, depending on context

**Primary Event IDs:** 4624, 4648, 4672

## 2. Objective

Monitor successful authentication sessions associated with privileged accounts and identify unusual administrative access patterns.

Privileged logon monitoring helps establish visibility into how, when, and where administrative accounts are used.

## 3. Relevant Windows Events

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4648 | Explicit credentials used |
| 4672 | Special privileges assigned to a new logon |

Important fields include:

- TargetUserName
- SubjectUserName
- LogonType
- IpAddress
- WorkstationName
- Computer
- SubjectLogonId
- TimeCreated

Field availability varies by event and collection configuration.

## 4. Detection Logic

Monitor authentication involving accounts on an approved privileged-account inventory.

Investigate:

- Administrative logons from unexpected endpoints.
- Remote interactive logons outside approved administration procedures.
- Privileged authentication at unusual times.
- Explicit credential use involving privileged accounts.
- Logons followed by unexpected account or group changes.

Common Windows logon types include:

| Logon Type | Meaning |
|---|---|
| 2 | Interactive |
| 3 | Network |
| 4 | Batch |
| 5 | Service |
| 7 | Unlock |
| 10 | RemoteInteractive |

Logon type must be interpreted in context. For example, a network logon is not automatically suspicious.

## 5. Detection Workflow

```mermaid
flowchart TD
    A["Collect Event ID 4624"] --> B["Identify Account"]
    B --> C["Check Privileged Account Inventory"]
    C --> D["Review Logon Type"]
    D --> E["Inspect Source and Destination"]
    E --> F["Correlate Events 4648 and 4672"]
    F --> G["Compare with Approved Activity"]
    G --> H["Document Findings"]
```

## 6. Investigation Checklist

- Was the account authorized for privileged access?
- Was the source workstation approved?
- Was the destination system expected?
- Was the logon type appropriate?
- Was explicit credential use observed?
- Were special privileges assigned?
- Did suspicious activity follow the logon?
- Is there an approved maintenance or administration record?

## 7. False Positive Considerations

- Authorized administrator activity.
- Scheduled maintenance.
- Remote IT support.
- Service account authentication.
- Automated management tools.

## 8. Recommended SOC Response

- Verify the account and system involved.
- Review authentication context.
- Correlate with account-management and endpoint events.
- Preserve relevant logs.
- Escalate suspected privileged-account compromise.
- Follow the organization's incident response procedures.

## 9. MITRE ATT&CK Mapping

Potential mapping:

- **T1078 — Valid Accounts**

This mapping is appropriate when evidence supports unauthorized use of valid credentials.

## 10. Validation Status

**Status:** Detection specification documented; implementation and testing pending.

