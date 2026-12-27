

# Account Security Detection Rules

## 1. Overview

This directory contains detection specifications for monitoring account-related security activity in a Windows Active Directory environment.

Account security monitoring helps SOC analysts identify unexpected account creation, suspicious account modifications, repeated account lockouts, and authentication involving disabled accounts.

These activities may indicate unauthorized access, privilege misuse, compromised credentials, or administrative misconfiguration.

## 2. Detection Coverage

| Detection | Windows Event ID | Monitoring objective |
|---|---:|---|
| Suspicious Account Creation | 4720 | Identify unexpected user account creation |
| Account Modification Monitoring | 4738, 4724 | Identify account changes and password reset attempts |
| Account Lockout Monitoring | 4740 | Identify repeated account lockout activity |
| Disabled Account Activity | 4624, 4725 | Investigate authentication involving disabled accounts |

## 3. Important Windows Security Events

- **4720:** A user account was created.
- **4722:** A user account was enabled.
- **4723:** An attempt was made to change an account password.
- **4724:** An attempt was made to reset an account password.
- **4725:** A user account was disabled.
- **4726:** A user account was deleted.
- **4738:** A user account was changed.
- **4740:** A user account was locked out.
- **4624:** An account successfully logged on.

Event availability and field values depend on audit configuration and the system recording the activity.

## 4. Detection Methodology

The detection workflow includes:

1. Collect relevant Windows Security events.
2. Identify the affected account.
3. Identify the account or security principal responsible for the action.
4. Review timestamps and originating systems.
5. Compare activity with approved administrative changes.
6. Correlate account-management events with authentication activity.
7. Document findings and escalate suspicious activity.

## 5. Useful Investigation Fields

| Field | Purpose |
|---|---|
| EventCode | Windows event identifier |
| TargetUserName | Account affected by the activity |
| SubjectUserName | Account associated with the action |
| TargetDomainName | Domain of the affected account |
| Computer | System recording the event |
| TimeCreated | Event timestamp |
| IpAddress | Source address, when available |
| SubjectLogonId | Context for correlating related activity on a system |

Field names may differ depending on Splunk sourcetype and field extraction. Validate them against actual events.

## 6. False Positive Considerations

- Authorized IT administration.
- Employee onboarding and offboarding.
- Password reset requests.
- Automated account provisioning.
- Identity synchronization processes.
- Incorrectly configured services.
- Legitimate account recovery activity.

## 7. Related MITRE ATT&CK Techniques

Potential mappings include:

- **T1098 — Account Manipulation**
- **T1136 — Create Account**
- **T1078 — Valid Accounts**

A Windows event ID alone is not sufficient to establish that an ATT&CK technique occurred.

## 8. Validation Status

All files in this directory are documented detection specifications. Their implementation, field extraction, thresholds, and alert behavior must be tested against actual Windows Security events before being described as validated.

