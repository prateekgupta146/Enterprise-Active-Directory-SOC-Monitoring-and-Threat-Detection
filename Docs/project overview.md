# 01. Project Overview

## 1. Introduction

Enterprise Active Directory Security Monitoring & Threat Detection Lab is a Blue Team cybersecurity project designed to demonstrate how Security Operations Center (SOC) analysts monitor and investigate identity-related security activities within an enterprise Windows environment.

Active Directory plays a critical role in enterprise identity and access management. It manages domain users, computers, authentication, group memberships, and access permissions.

Because of its importance, Active Directory environments are valuable targets for attackers attempting to compromise user accounts, obtain elevated privileges, or move laterally across enterprise networks.

This project focuses on identifying suspicious identity-related behavior through Windows security telemetry, SIEM monitoring, detection engineering, and structured incident investigation.

## 2. Project Purpose

The primary purpose is to understand how SOC analysts investigate threats targeting enterprise identity infrastructure.

The project explores the relationship between:

- Identity and Access Management (IAM)
- Windows Security Event Monitoring
- Active Directory Administration
- Security Information and Event Management (SIEM)
- Detection Engineering
- Incident Response
- Threat Intelligence and MITRE ATT&CK

## 3. Key Objectives

### Identity Security Monitoring

Monitor authentication activities, account modifications, group membership changes, and privileged account behavior.

### Suspicious Authentication Detection

Identify potentially suspicious login patterns, repeated authentication failures, and unusual account activity.

### Privilege Activity Investigation

Analyze administrative account changes, privileged group modifications, and unexpected permission assignments.

### Kerberos Security Monitoring

Understand Kerberos authentication events and investigate potentially suspicious ticket-related activities.

### SIEM-Based Detection

Develop Splunk SPL searches to identify suspicious patterns within Windows Security Event Logs and Sysmon telemetry.

### Detection Engineering

Develop reusable detection rules using SPL and Sigma formats.

### Incident Investigation

Apply a structured SOC investigation process to analyze alerts, correlate relevant events, identify indicators, and document findings.

## 4. Project Scope

The project covers the following security monitoring areas:

| Monitoring Area | Investigation Focus |
|---|---|
| Authentication | Successful and failed logons |
| Account Security | Account creation, modification and deletion |
| Privilege Monitoring | Administrative group changes |
| Kerberos | Authentication-related anomalies |
| Remote Access | Suspicious remote logon activity |
| Lateral Movement | Unusual access between domain systems |
| Event Correlation | Relationships between security events |

## 5. Technology Stack

| Technology | Role |
|---|---|
| Windows Server | Active Directory Domain Controller |
| Active Directory Domain Services | Centralized identity management |
| Windows 11 | Domain-connected endpoint |
| Splunk Enterprise | SIEM and security investigations |
| Sysmon | Endpoint activity telemetry |
| PowerShell | Administration and log analysis |
| Sigma | Detection rule standardization |
| MITRE ATT&CK | Adversary behavior mapping |
| Atomic Red Team | Controlled detection validation |

## 6. Expected Learning Outcomes

By completing this project, the following skills will be demonstrated:

- Understanding enterprise Active Directory architecture.
- Analyzing Windows authentication and security events.
- Investigating suspicious account behavior.
- Monitoring privileged account activities.
- Understanding Kerberos authentication telemetry.
- Developing SIEM detection queries.
- Mapping detections to MITRE ATT&CK.
- Performing structured security investigations.
- Documenting findings in a SOC-oriented format.

## 7. SOC Analyst Perspective

A SOC Analyst must understand more than whether a security alert has been generated.

The analyst must investigate:

1. Which account generated the activity?
2. Which endpoint or domain controller was involved?
3. Was the authentication successful or unsuccessful?
4. Was the activity expected or suspicious?
5. Were any privileged accounts affected?
6. Are there related events indicating additional compromise?
7. What evidence supports the investigation conclusion?

This project uses these questions as the foundation of its investigation methodology.

## 8. Project Deliverables

The planned deliverables include:

- Enterprise Active Directory architecture documentation.
- Windows security monitoring strategy.
- Custom Splunk SPL detection searches.
- Sigma detection rules.
- Controlled attack simulation scenarios.
- MITRE ATT&CK technique mapping.
- Security investigation reports.
- Supporting log analysis utilities.
- Implementation screenshots and validation evidence.

## 9. Security Disclaimer

All security testing and attack simulations are intended for authorized and isolated laboratory environments.

The project focuses on defensive security monitoring, detection engineering, and incident investigation.

No unauthorized access or exploitation of third-party systems is intended.
