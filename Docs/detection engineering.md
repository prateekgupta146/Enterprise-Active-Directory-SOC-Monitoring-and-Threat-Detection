# 05. Detection Engineering

## 1. Introduction

Detection engineering is the process of developing, testing, validating, and improving security detection logic to identify suspicious activities.

In this project, detection engineering focuses on Windows Active Directory security telemetry and the development of SIEM-based detection rules.

## 2. Detection Objectives

The primary objectives are:

- Identify suspicious authentication patterns.
- Detect repeated authentication failures.
- Monitor unexpected account creation.
- Identify unauthorized privileged group modifications.
- Investigate suspicious Kerberos activity.
- Identify unusual remote access patterns.
- Correlate multiple security events.
- Reduce false-positive alerts.

## 3. Detection Engineering Lifecycle

The project follows this detection lifecycle:

1. Identify a relevant threat behavior.
2. Identify the required Windows security telemetry.
3. Select relevant event IDs and data fields.
4. Develop detection logic.
5. Map the detection to MITRE ATT&CK.
6. Validate the detection using controlled test activity.
7. Analyze detection results.
8. Document false positives and limitations.
9. Improve the detection logic.

## 4. Detection Categories

### Authentication Detection

Identify repeated failed logons, unusual successful logons, and suspicious authentication sequences.

Relevant events:

- 4624
- 4625
- 4648
- 4740

### Account Security Detection

Monitor unexpected account creation, modification, enablement, and deletion.

Relevant events:

- 4720
- 4722
- 4725
- 4726
- 4738

### Privilege Escalation Monitoring

Identify unexpected membership changes involving privileged security groups.

Relevant events:

- 4728
- 4729
- 4732
- 4733
- 4756
- 4757

### Kerberos Detection

Monitor authentication ticket requests and suspicious Kerberos-related behavior.

Relevant events:

- 4768
- 4769
- 4771

### Lateral Movement Detection

Investigate suspicious remote logons, explicit credential usage, and related endpoint activity.

Relevant telemetry:

- Windows Security Event ID 4624.
- Windows Security Event ID 4648.
- Sysmon Event ID 1.
- Sysmon Event ID 3, when configured.

## 5. Splunk Detection Engineering

Splunk Enterprise is used to search and correlate indexed security events.

Example detection logic for repeated failed logons:

```spl
index=* EventCode=4625
| stats count as failed_attempts
  dc(TargetUserName) as unique_users
  values(Computer) as affected_systems
  by Source_Network_Address
| where failed_attempts >= 10
| sort - failed_attempts
```

This is an illustrative starting point. The field names, index selection, thresholds, and time window must be adapted to the actual Splunk data model and ingestion format.

Example account creation monitoring:

```spl
index=* EventCode=4720
| table _time Computer SubjectUserName
  TargetUserName EventCode
| sort - _time
```

Example privileged group membership monitoring:

```spl
index=* (EventCode=4728 OR EventCode=4732 OR EventCode=4756)
| table _time Computer SubjectUserName
  TargetUserName EventCode
| sort - _time
```

These searches identify relevant events; they do not independently prove malicious activity.

## 6. Sigma Detection Engineering

Sigma provides a generic format for describing security detection rules.

A detection rule should include:

- Rule title.
- Rule identifier.
- Description.
- Relevant log source.
- Detection conditions.
- Severity.
- MITRE ATT&CK references.
- False-positive considerations.

Rules should be tested against the actual telemetry format and supported Sigma processing pipeline before being considered operational.

## 7. Detection Validation

Each detection should be evaluated against the following criteria:

| Validation Area | Evaluation |
|---|---|
| Event Collection | Is the required event available? |
| Detection Logic | Does the search identify the expected behavior? |
| Alert Generation | Does the configured alert trigger? |
| False Positives | Can legitimate activity trigger the rule? |
| Context | Does the alert contain useful investigation fields? |
| MITRE Mapping | Is the technique mapping appropriate? |
| Documentation | Are results and limitations recorded? |

## 8. False Positive Management

Potential false-positive sources include:

- Incorrect password entries.
- Scheduled administrative operations.
- Legitimate account provisioning.
- Approved group membership changes.
- Automated service authentication.
- Normal Kerberos ticket activity.

Detection thresholds should be based on observed baseline behavior rather than arbitrary assumptions.

## 9. Detection Quality

Detection quality should be evaluated using:

- Detection coverage.
- Alert accuracy.
- False-positive frequency.
- Event completeness.
- Investigation context.
- Validation results.

A detection rule should not be considered successful merely because it executes without errors.

## 10. Expected Outcome

This module establishes a repeatable approach to developing and validating Active Directory security detections using Windows telemetry, Splunk SPL, Sigma, and MITRE ATT&CK.
