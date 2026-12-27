

# Detection: Privileged Group Membership Changes

## 1. Detection Overview

**Detection ID:** AD-PRIV-001

**Detection Name:** Unexpected Privileged Security Group Membership Change

**Category:** Privilege Escalation Monitoring

**Severity:** High — subject to investigation

**Primary Event IDs:** 4728, 4729, 4732, 4733, 4756, 4757

## 2. Objective

Identify unexpected additions or removals of accounts from sensitive Active Directory security groups.

Unauthorized membership changes can grant additional permissions and potentially provide access to administrative resources.

Groups requiring monitoring may include:

- Domain Admins
- Enterprise Admins
- Schema Admins
- Administrators
- Other organization-defined privileged groups

The exact groups depend on the Active Directory environment.

## 3. Relevant Windows Events

| Event ID | Description |
|---|---|
| 4728 | Member added to security-enabled global group |
| 4729 | Member removed from security-enabled global group |
| 4732 | Member added to security-enabled local group |
| 4733 | Member removed from security-enabled local group |
| 4756 | Member added to security-enabled universal group |
| 4757 | Member removed from security-enabled universal group |

## 4. Detection Logic

Identify membership changes involving sensitive security groups.

Investigate when:

- An unexpected account is added to a privileged group.
- A standard user receives administrative membership.
- A change occurs outside approved maintenance.
- The initiating account is not an authorized administrator.
- Multiple sensitive group changes occur unexpectedly.

## 5. Detection Workflow

```mermaid
flowchart TD
    A["Collect Group Membership Events"] --> B["Identify Target Group"]
    B --> C["Identify Added or Removed Member"]
    C --> D["Identify Initiating Account"]
    D --> E["Check Group Sensitivity"]
    E --> F["Verify Change Authorization"]
    F --> G{"Unexpected Change?"}
    G -->|"No"| H["Record Expected Activity"]
    G -->|"Yes"| I["Investigate Related Authentication"]
    I --> J["Document Findings"]
```

## 6. Investigation Checklist

1. Identify the target security group.
2. Identify the account added or removed.
3. Identify the initiating account.
4. Confirm whether the group has administrative privileges.
5. Review the timestamp and originating domain controller.
6. Check for an approved change request.
7. Review subsequent logons by the affected account.
8. Investigate additional account modifications or privilege assignments.

## 7. False Positive Considerations

- Authorized administrator changes.
- Employee promotions or role changes.
- Identity-management automation.
- Approved maintenance activity.
- Group membership synchronization.

## 8. Recommended SOC Response

- Preserve the relevant security events.
- Verify the membership change with the identity administration team.
- Assess the privileges granted.
- Investigate the initiating account.
- Escalate unauthorized changes.
- Recommend removal of unauthorized membership through an approved administrative process.

## 9. MITRE ATT&CK Mapping

**Potential technique:** T1098 — Account Manipulation.

Other techniques may apply depending on the investigation evidence.

## 10. Validation Status

**Status:** Detection specification documented; implementation and testing pending.

