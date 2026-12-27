

# Privilege Escalation Detection Rules

## 1. Overview

This directory contains detection specifications for identifying suspicious privilege-related activity in an Active Directory environment.

Privilege escalation occurs when an account or process obtains permissions beyond those normally assigned to it. Unauthorized administrative access can expose sensitive systems, compromise domain infrastructure, and enable further malicious activity.

The detection rules focus on privileged group membership changes, unexpected administrative activity, special privilege assignments, and privileged logons.

**Status:** Documented detection specifications. Live implementation and validation are separate activities.

## 2. Detection Coverage

| Detection | Primary event IDs | Objective |
|---|---|---|
| Privileged Group Membership Changes | 4728, 4732, 4756 | Identify unexpected additions to security groups |
| Unexpected Administrative Account Activity | 4624, 4672 | Investigate unusual administrative account activity |
| Suspicious Privilege Assignment | 4672, 4704, 4705 | Review special privilege and user-right assignments |
| Privileged Logon Monitoring | 4624, 4648, 4672 | Monitor privileged authentication activity |

## 3. Important Windows Security Events

- **4624:** Successful logon.
- **4648:** Logon attempted using explicit credentials.
- **4672:** Special privileges assigned to a new logon.
- **4704:** A user right was assigned.
- **4705:** A user right was removed.
- **4728:** Member added to a security-enabled global group.
- **4729:** Member removed from a security-enabled global group.
- **4732:** Member added to a security-enabled local group.
- **4733:** Member removed from a security-enabled local group.
- **4756:** Member added to a security-enabled universal group.
- **4757:** Member removed from a security-enabled universal group.

Event availability depends on audit policy, system role, and configuration.

## 4. Detection Methodology

1. Collect relevant Windows Security events.
2. Identify the initiating account and affected account.
3. Identify the target security group or assigned privilege.
4. Compare changes with approved administrative activity.
5. Review authentication activity surrounding the change.
6. Correlate related endpoint and domain events.
7. Assess whether the activity represents legitimate administration or suspicious behavior.
8. Document evidence and investigation findings.

## 5. Important Investigation Fields

| Field | Purpose |
|---|---|
| EventCode | Windows event identifier |
| SubjectUserName | Account initiating the activity |
| MemberName | Account added to or removed from a group |
| TargetUserName | Affected account, where applicable |
| TargetSid | Security identifier of the affected principal |
| TargetUserSid | SID of the affected account |
| Computer | System recording the event |
| TimeCreated | Event timestamp |
| SubjectLogonId | Context for correlating activity on the same system |

Actual field availability and names must be verified against collected events.

## 6. False Positive Considerations

- Authorized IT administration.
- Approved employee role changes.
- Group policy and identity-management automation.
- Scheduled account provisioning.
- Legitimate server maintenance.
- Approved privilege assignments.

## 7. Related MITRE ATT&CK Techniques

Potential mappings include:

- **T1098 — Account Manipulation**
- **T1078 — Valid Accounts**
- **T1069 — Permission Groups Discovery**
- **T1548 — Abuse Elevation Control Mechanism**

Mappings require supporting behavioral evidence. An event ID alone does not establish a specific ATT&CK technique.

## 8. Validation Status

All rules are documented detection specifications. Validate field extraction, event coverage, thresholds, and alert behavior against actual Windows Security telemetry before describing them as tested.

