# Enterprise Active Directory SOC Monitoring & Threat Detection Lab

## Project Overview

The Enterprise Active Directory SOC Monitoring & Threat Detection Lab is a Blue Team cybersecurity project focused on monitoring, detecting, and investigating identity-based security threats within an enterprise Windows environment.

The project explores how Security Operations Center (SOC) analysts can monitor Active Directory authentication activities, identify suspicious account behavior, investigate privilege-related events, and develop SIEM-based detection capabilities.

The proposed environment integrates Windows Server Active Directory, Windows Security Event Logs, Sysmon, Splunk Enterprise, Sigma rules, and MITRE ATT&CK.

## Project Objectives

- Understand enterprise Active Directory infrastructure and identity management.
- Monitor Windows authentication and account-related security events.
- Identify suspicious login patterns and abnormal authentication behavior.
- Investigate privilege changes and unauthorized account activities.
- Analyze Kerberos authentication-related security events.
- Develop custom Splunk Search Processing Language (SPL) detections.
- Apply Sigma detection rules to relevant Windows security telemetry.
- Map security detections to the MITRE ATT&CK framework.
- Document security investigations using a structured SOC workflow.

## Technology Stack

| Technology | Purpose |
|---|---|
| Windows Server | Domain Controller environment |
| Active Directory | Identity and access management |
| Windows 11 | Domain-joined endpoint |
| Splunk Enterprise | SIEM monitoring and investigation |
| Sysmon | Endpoint telemetry collection |
| PowerShell | Windows administration and log analysis |
| Sigma | Detection rule development |
| MITRE ATT&CK | Threat behavior classification |
| Atomic Red Team | Controlled attack simulation |

## Core Monitoring Areas

1. Authentication Monitoring
2. Account Management Monitoring
3. Privileged Account Activity
4. Kerberos Authentication Monitoring
5. Suspicious Remote Access
6. Lateral Movement Detection
7. Security Event Correlation

## Detection Engineering

The project includes detection logic for suspicious authentication patterns, account-related changes, privilege modifications, and other identity-based security activities.

Detection content is organized using Splunk SPL searches and Sigma rule formats.

## SOC Investigation Workflow

The investigation methodology follows:

1. Security Event Collection
2. Alert Identification
3. Initial Alert Triage
4. Event Correlation
5. Investigation and Evidence Analysis
6. MITRE ATT&CK Mapping
7. Incident Documentation
8. Recommended Response Actions

## Repository Structure

- `docs/` – Project documentation and investigation methodology.
- `architecture/` – Enterprise Active Directory architecture and data flow.
- `detection-rules/` – Security detection logic and Sigma rules.
- `splunk/` – SPL detections and dashboard definitions.
- `attack-simulations/` – Controlled security testing scenarios.
- `incident-reports/` – Structured SOC investigation reports.
- `screenshots/` – Architecture illustrations and implementation evidence.
- `scripts/` – Supporting log analysis and detection utilities.

## Project Status

Development and documentation are organized into individual modules. Implementation status and detection validation will be documented as the corresponding components are completed.

## Disclaimer

This project is intended for educational and defensive cybersecurity purposes. Security testing and attack simulations should only be performed in authorized, isolated lab environments.

No unauthorized access or real-world exploitation is intended.

## Author
Cybersecurity | SOC Operations | Threat Detection | Incident Response | Digital Forensics
