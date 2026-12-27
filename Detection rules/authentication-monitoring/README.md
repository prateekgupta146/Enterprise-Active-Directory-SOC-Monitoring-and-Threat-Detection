

# Authentication Monitoring Detection Rules

## 1. Overview

This directory contains detection specifications for identifying suspicious authentication behavior in an Active Directory environment.

Authentication monitoring is an important SOC function because compromised credentials, brute-force attempts, password spraying, and unusual login patterns can indicate potential identity-related threats.

The detection specifications in this directory focus on identifying suspicious patterns in Windows authentication events.

## 2. Detection Coverage

| Detection | Primary event ID | Objective |
|---|---:|---|
| Failed Logon Burst | 4625 | Identify repeated failed authentication attempts |
| Password Spray Detection | 4625 | Identify failures distributed across multiple accounts |
| Successful Logon After Failures | 4625, 4624 | Identify potentially successful access following repeated failures |

Additional events may provide useful context:

- **4740:** Account locked out.
- **4648:** Logon attempted using explicit credentials.
- **4771:** Kerberos pre-authentication failed.
- **4776:** NTLM credential validation.

## 3. Detection Methodology

The detection workflow follows these steps:

1. Collect Windows authentication events.
2. Identify relevant event IDs and account fields.
3. Group events by source address, account, host, and time window.
4. Identify abnormal authentication patterns.
5. Correlate failed and successful logons where appropriate.
6. Review contextual evidence and identify possible false positives.
7. Document the investigation findings.

## 4. Data Requirements

The following fields may be useful, depending on the event source and extraction configuration:

| Field | Purpose |
|---|---|
| EventCode | Identifies the Windows event |
| Computer | Identifies the system generating the event |
| TargetUserName | Identifies the account being accessed |
| TargetDomainName | Identifies the account domain |
| IpAddress | Source address, when available |
| WorkstationName | Identifies the originating workstation, when available |
| LogonType | Provides context about the logon |
| TimeCreated | Event timestamp |

Field names can differ between Splunk sourcetypes and data models. Validate the actual event fields before implementing detections.

## 5. Detection Limitations

- A failed logon does not automatically indicate an attack.
- Shared systems and legitimate applications can generate repeated failures.
- Source addresses may be missing or represented differently.
- NAT, proxies, VPNs, and domain infrastructure can affect source attribution.
- Thresholds should be tuned according to normal environment behavior.
- A successful logon following failures does not independently prove account compromise.

## 6. Related MITRE ATT&CK Techniques

Potential mappings include:

- **T1110 — Brute Force**
- **T1110.003 — Password Spraying**
- **T1078 — Valid Accounts**

Mappings should be assigned only when the observed behavior and supporting evidence justify them.

## 7. Validation Status

The rules in this directory are documented detection specifications. They must be tested against actual collected Windows events before being described as validated detections.

