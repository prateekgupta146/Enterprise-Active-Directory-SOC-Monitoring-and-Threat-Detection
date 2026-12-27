# 06. SOC Incident Investigation Workflow

## 1. Introduction

A Security Operations Center (SOC) Analyst must investigate security alerts, determine their significance, identify affected systems, and recommend appropriate response actions.

This document defines the investigation workflow used in the Enterprise Active Directory SOC Monitoring and Threat Detection Lab.

## 2. Investigation Lifecycle

The investigation process follows eight stages:

1. Alert Identification
2. Initial Triage
3. Evidence Collection
4. Event Correlation
5. Threat Analysis
6. MITRE ATT&CK Mapping
7. Incident Classification
8. Investigation Documentation

## 3. Stage 1: Alert Identification

The analyst identifies suspicious activities through SIEM alerts and security monitoring searches.

Examples:

- Repeated failed authentication attempts.
- Unexpected account creation.
- Suspicious privileged group changes.
- Abnormal Kerberos authentication activity.
- Unexpected remote logon activity.

## 4. Stage 2: Initial Triage

The analyst evaluates the alert and determines whether further investigation is required.

Important questions:

- Which account generated the activity?
- Which system was involved?
- What event triggered the alert?
- When did the activity occur?
- Is the account privileged?
- Is the activity expected?

## 5. Stage 3: Evidence Collection

Relevant evidence may include:

- Windows Security Event Logs.
- Sysmon events.
- Active Directory account information.
- Authentication records.
- Source and destination addresses.
- Splunk search results.
- Related administrative activity.

Evidence should retain relevant timestamps, host information, event identifiers, and account context.

## 6. Stage 4: Event Correlation

Correlate multiple events to establish an activity timeline.

Example:

| Event | Investigation Purpose |
|---|---|
| 4625 | Identify failed logons |
| 4624 | Identify successful logons |
| 4720 | Identify account creation |
| 4728 | Identify global group membership changes |
| 4769 | Investigate Kerberos service ticket requests |
| Sysmon 1 | Examine process creation |

The analyst should establish whether the events are related by account, host, source, destination, and time.

## 7. Stage 5: Threat Analysis

Evaluate the collected evidence.

Consider:

- Whether the activity matches normal user behavior.
- Whether the account has elevated privileges.
- Whether multiple endpoints are involved.
- Whether suspicious authentication is followed by other activity.
- Whether there is evidence of unauthorized access.
- Whether the activity can be explained by approved administration.

## 8. Stage 6: MITRE ATT&CK Mapping

Map the observed behavior to the most appropriate MITRE ATT&CK technique.

The mapping should be based on observed evidence rather than assumptions.

## 9. Stage 7: Incident Classification

Suggested classification:

| Classification | Meaning |
|---|---|
| True Positive | Malicious or unauthorized activity confirmed |
| Benign True Positive | Detection correctly identified activity, but the activity was legitimate |
| False Positive | Alert triggered without the intended suspicious behavior |
| Inconclusive | Available evidence is insufficient |

Incident severity should consider account sensitivity, system importance, attack behavior, and potential impact.

## 10. Stage 8: Investigation Documentation

Every investigation should record:

- Incident title.
- Investigation date.
- Alert description.
- Affected accounts.
- Affected systems.
- Relevant event IDs.
- Timeline of activity.
- Evidence collected.
- MITRE ATT&CK mapping.
- Investigation findings.
- Incident classification.
- Recommended response actions.

## 11. Recommended Response Actions

Depending on the evidence and organizational authorization, response actions may include:

- Disabling a compromised account.
- Resetting affected credentials.
- Revoking active sessions where supported.
- Reviewing privileged group memberships.
- Isolating an affected endpoint.
- Blocking confirmed malicious indicators.
- Preserving relevant forensic evidence.
- Escalating the incident to the appropriate security team.

Response actions must follow organizational procedures and approval requirements.

## 12. Investigation Quality Standards

A good investigation should be:

- Evidence-based.
- Reproducible.
- Properly documented.
- Time-correlated.
- Context-aware.
- Mapped to relevant threat behavior.
- Clear about uncertainty and limitations.

## 13. Expected Outcome

This workflow provides a consistent methodology for investigating identity-related security alerts and documenting findings from a SOC Analyst perspective.
