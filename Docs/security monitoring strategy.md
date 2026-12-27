# 04. Security Monitoring Strategy

## 1. Introduction

Effective Active Directory monitoring helps SOC Analysts identify suspicious identity-related activities before they develop into larger security incidents.

This document defines the monitoring strategy for the enterprise identity environment.

The strategy focuses on authentication behavior, account management, privileged activity, Kerberos events, and suspicious remote access.

## 2. Authentication Monitoring

Authentication monitoring helps identify unusual login patterns and potentially compromised accounts.

### Important Windows Event IDs

| Event ID | Description | Monitoring Purpose |
|---|---|---|
| 4624 | Successful logon | Identify account access |
| 4625 | Failed logon | Identify repeated failures |
| 4648 | Logon using explicit credentials | Investigate explicit credential usage |
| 4740 | User account locked out | Investigate repeated failures |
| 4768 | Kerberos TGT requested | Monitor Kerberos authentication |
| 4769 | Kerberos service ticket requested | Investigate service ticket activity |
| 4771 | Kerberos pre-authentication failed | Identify authentication failures |
| 4776 | Credential validation | Monitor NTLM authentication |

Event availability and fields depend on the system generating the event and the audit policy configuration.

## 3. Account Management Monitoring

Account changes can indicate legitimate administration or unauthorized identity manipulation.

Important events:

| Event ID | Description |
|---|---|
| 4720 | User account created |
| 4722 | User account enabled |
| 4723 | Password change attempted |
| 4724 | Password reset attempted |
| 4725 | User account disabled |
| 4726 | User account deleted |
| 4738 | User account changed |

Monitoring objectives:

- Identify unexpected account creation.
- Review modifications to sensitive accounts.
- Investigate unexpected account enablement.
- Monitor account deletion.
- Correlate account changes with administrative activity.

## 4. Privileged Account Monitoring

Privileged accounts have elevated permissions and require additional monitoring.

Important events:

| Event ID | Description |
|---|---|
| 4728 | Member added to a global security group |
| 4729 | Member removed from a global security group |
| 4732 | Member added to a local security group |
| 4733 | Member removed from a local security group |
| 4756 | Member added to a universal security group |
| 4757 | Member removed from a universal security group |

Monitoring objectives:

- Detect unexpected administrative group membership changes.
- Identify unusual privileged account usage.
- Review modifications to sensitive security groups.
- Correlate changes with approved administrative activity.

## 5. Kerberos Monitoring

Kerberos is an authentication protocol commonly used in Active Directory environments.

Relevant events include:

- 4768: Kerberos authentication ticket requested.
- 4769: Kerberos service ticket requested.
- 4771: Kerberos pre-authentication failed.

Monitoring objectives:

- Identify abnormal authentication patterns.
- Investigate unusual service ticket requests.
- Correlate authentication activity with account and endpoint information.
- Review suspicious ticket-related activity.

A single Kerberos event should not automatically be considered malicious. Investigation requires contextual analysis.

## 6. Remote Access and Lateral Movement Monitoring

Remote logon activity can help identify potentially unauthorized access between enterprise systems.

Monitoring should consider:

- Remote interactive logons.
- Network logons.
- Remote service activity.
- Unusual source and destination systems.
- Privileged account usage.
- Process execution associated with remote access.

Important event references include:

- 4624, particularly logon types 3 and 10.
- 4648 for explicit credential usage.
- Sysmon Event ID 1 for process creation.
- Sysmon Event ID 3 for network connections, when configured.

## 7. Correlation Strategy

Individual events provide limited context.

A SOC Analyst should correlate:

1. Authentication failures.
2. Successful logons.
3. Account modifications.
4. Privileged group membership changes.
5. Endpoint process activity.
6. Remote access events.

Correlation helps distinguish legitimate administrative operations from potentially suspicious activity.

## 8. Alert Prioritization

| Priority | Example |
|---|---|
| Critical | Confirmed unauthorized privileged account compromise |
| High | Unexpected privileged group modification |
| Medium | Repeated failed authentication followed by suspicious successful access |
| Low | Isolated failed authentication requiring additional context |

Priority must be assigned according to evidence, asset criticality, account sensitivity, and organizational context.

## 9. Monitoring Best Practices

- Establish a baseline of normal authentication behavior.
- Monitor privileged accounts more closely.
- Synchronize system clocks.
- Retain relevant security logs.
- Validate event collection.
- Reduce false positives through contextual correlation.
- Document investigation outcomes.
- Review detection rules periodically.

## 10. Expected Outcome

The monitoring strategy provides a structured foundation for identifying suspicious identity activity and supporting SOC investigations within an enterprise Active Directory environment.
