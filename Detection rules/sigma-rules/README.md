# Sigma Detection Rules

## Overview

Sigma is a generic and platform-independent signature format used to describe suspicious activity in log data.

This folder contains Windows Security event detection rules designed for Active Directory security monitoring.

The rules provide a reusable starting point for detecting authentication anomalies, suspicious account activity, privilege changes, and Kerberos-related events.

## Objectives

- Create SIEM-independent detection logic.
- Document Windows Security event monitoring.
- Support detection engineering and rule reuse.
- Provide consistent metadata and MITRE ATT&CK references.
- Support future conversion into Splunk-compatible searches.

## Detection coverage

| Rule | Windows Event ID | Monitoring objective |
|---|---:|---|
| Failed Logon Burst | 4625 | Identify repeated failed logons |
| Suspicious RDP Logon | 4624 | Monitor RemoteInteractive logons |
| Privileged Group Change | 4728 | Monitor privileged group membership changes |
| Kerberos Pre-Authentication Failure | 4771 | Monitor failed Kerberos authentication |
| Unusual Account Creation | 4720 | Monitor account creation activity |

## Rule structure

Each Sigma rule includes:

- `title`: Detection name.
- `id`: Unique rule identifier.
- `status`: Current maturity status.
- `description`: Purpose of the detection.
- `logsource`: Relevant log platform and product.
- `detection`: Event-selection logic.
- `falsepositives`: Potential legitimate explanations.
- `level`: Suggested severity.
- `tags`: Relevant MITRE ATT&CK references.

## Severity guidance

| Severity | Meaning |
|---|---|
| Informational | Useful for monitoring and baseline development |
| Low | Activity worth reviewing |
| Medium | Suspicious behavior requiring investigation |
| High | Potentially significant security activity |

Severity should be tuned according to the organization's environment and alerting requirements.

## Important implementation notes

- Sigma rules are not executable Splunk SPL queries.
- Field mappings and backend conversion may vary.
- Windows event collection and audit policies must be configured.
- Threshold-based detections require suitable correlation or backend-specific logic.
- ATT&CK tags should reflect the behavior being detected, not just the event ID.

## Validation status

These rules are documented detection examples. They must be validated with representative Windows Security events and a Sigma-compatible validation or conversion workflow before being described as production-ready.

## Reference

- [Sigma Specification](https://sigmahq.io/)
- [SigmaHQ GitHub Repository](https://github.com/SigmaHQ/sigma)
- [MITRE ATT&CK](https://attack.mitre.org/)
