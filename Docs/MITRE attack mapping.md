# 07. MITRE ATT&CK Mapping

## 1. Introduction

MITRE ATT&CK is a knowledge base of adversary tactics and techniques based on observed threat behavior.

This project uses the framework to classify identity-related attack behaviors, organize detection objectives, and support security investigations.

## 2. Relevant ATT&CK Techniques

The following techniques are potential investigation targets for this laboratory.

| Technique ID | Technique | Monitoring Objective |
|---|---|---|
| T1110 | Brute Force | Detect repeated authentication failures |
| T1078 | Valid Accounts | Investigate suspicious use of legitimate accounts |
| T1098 | Account Manipulation | Monitor unauthorized account modifications |
| T1136 | Create Account | Identify suspicious account creation |
| T1069 | Permission Groups Discovery | Investigate suspicious group enumeration |
| T1021.001 | Remote Desktop Protocol | Monitor suspicious remote desktop access |
| T1558.003 | Kerberoasting | Investigate suspicious Kerberos service ticket activity |
| T1003.006 | DCSync | Monitor suspicious directory replication behavior |

These are candidate mappings. A detection should only be associated with a technique when the observed behavior and available evidence support that mapping.

## 3. Authentication Threat Monitoring

### T1110 – Brute Force

Potential indicators:

- Repeated failed logons.
- Multiple authentication failures.
- Unusual account targeting.
- Suspicious source systems.

Relevant telemetry:

- Windows Event ID 4625.
- Windows Event ID 4740.

### T1078 – Valid Accounts

Potential indicators:

- Unexpected account usage.
- Unusual authentication locations or endpoints.
- Suspicious use of privileged credentials.
- Successful logon following suspicious activity.

Relevant telemetry:

- Windows Event ID 4624.
- Windows Event ID 4648.
- Related account and endpoint events.

### T1136 – Create Account

Potential indicators:

- Unexpected user account creation.
- Account creation outside approved administrative processes.
- Unusual account creation followed by privileged activity.

Relevant telemetry:

- Windows Event ID 4720.

## 4. Account Manipulation and Privilege Monitoring

### T1098 – Account Manipulation

Potential indicators:

- Unexpected account modifications.
- Unauthorized changes to account permissions.
- Suspicious group membership modifications.

Relevant telemetry:

- Windows Event ID 4738.
- Windows Event IDs 4728, 4732 and 4756.

### T1069 – Permission Groups Discovery

Potential indicators:

- Suspicious enumeration of domain or local security groups.
- Unusual group discovery activity.
- Related command execution and account behavior.

Relevant telemetry:

- Sysmon process creation events, when configured.
- Windows security events and additional endpoint telemetry.

Group membership changes alone do not establish group discovery.

## 5. Kerberos Threat Monitoring

### T1558.003 – Kerberoasting

Potential indicators:

- Unusual service ticket request patterns.
- Unexpected accounts requesting service tickets.
- Abnormal service principal name targeting.
- Suspicious ticket-related activity.

Relevant telemetry:

- Windows Event ID 4769.
- Supporting account and endpoint telemetry.

A high volume of service ticket requests alone does not confirm Kerberoasting.

## 6. Lateral Movement Monitoring

### T1021.001 – Remote Desktop Protocol

Potential indicators:

- Unexpected remote interactive logons.
- Remote access involving privileged accounts.
- Unusual source and destination combinations.
- Suspicious activity following authentication.

Relevant telemetry:

- Windows Event ID 4624, logon type 10.
- Windows Event ID 4648.
- Supporting endpoint telemetry.

## 7. Credential Replication Monitoring

### T1003.006 – DCSync

Potential indicators:

- Suspicious directory replication requests.
- Unexpected replication activity from non-domain-controller systems.
- Unusual privileged account behavior.

Relevant telemetry may include:

- Windows Event ID 4662, when appropriate directory service auditing and SACL configuration are enabled.
- Supporting directory and endpoint security events.

Event ID 4662 requires careful configuration and interpretation. It is not independently proof of DCSync.

## 8. Detection Mapping Matrix

| Detection Area | Event Reference | ATT&CK Mapping |
|---|---|---|
| Repeated failed logons | 4625 | T1110 |
| Suspicious valid account usage | 4624 | T1078 |
| Unexpected account creation | 4720 | T1136 |
| Account modifications | 4738 | T1098 |
| Group discovery | Process and supporting telemetry | T1069 |
| Suspicious Kerberos ticket requests | 4769 | T1558.003 |
| Remote desktop access | 4624, Logon Type 10 | T1021.001 |
| Suspicious directory replication | 4662, configured auditing | T1003.006 |

## 9. Mapping Validation

Before assigning an ATT&CK technique to a detection:

1. Identify the behavior being detected.
2. Review the official technique description.
3. Confirm the available telemetry.
4. Validate the detection against representative activity.
5. Record limitations and false positives.
6. Document the supporting evidence.

## 10. Reference

MITRE ATT&CK Enterprise Matrix:

https://attack.mitre.org/matrices/enterprise/

Individual technique references:

- https://attack.mitre.org/techniques/T1110/
- https://attack.mitre.org/techniques/T1078/
- https://attack.mitre.org/techniques/T1098/
- https://attack.mitre.org/techniques/T1136/
- https://attack.mitre.org/techniques/T1069/
- https://attack.mitre.org/techniques/T1021/001/
- https://attack.mitre.org/techniques/T1558/003/
- https://attack.mitre.org/techniques/T1003/006/
