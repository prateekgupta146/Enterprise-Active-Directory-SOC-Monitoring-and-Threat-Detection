# Splunk Authentication Detection and Monitoring

## Overview

This folder contains illustrative Splunk Search Processing Language (SPL) queries for monitoring Windows authentication activity in an Active Directory environment.

Authentication monitoring is an important SOC function because it helps analysts identify unusual login behavior, repeated authentication failures, suspicious source systems, and potentially compromised accounts.

## Monitoring objectives

- Monitor successful and failed Windows logons.
- Identify repeated authentication failures.
- Investigate possible password-spraying behavior.
- Analyze successful authentication activity.
- Identify unusual login source patterns.
- Support authentication-related incident investigations.

## Relevant Windows Security Event IDs

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4648 | Logon attempted using explicit credentials |
| 4740 | User account locked out |
| 4771 | Kerberos pre-authentication failed |
| 4776 | NTLM credential validation |

## SPL detection coverage

| Query | Purpose |
|---|---|
| Failed Logon Monitoring | Identify failed authentication attempts |
| Password Spray Detection | Identify possible multi-account password spraying |
| Successful Logon Analysis | Review successful authentication patterns |
| Suspicious Login Source Analysis | Investigate unusual authentication sources |

## Data requirements

The searches assume Windows Security events are indexed in Splunk.

Example fields may include:

- `EventCode`
- `TargetUserName`
- `IpAddress`
- `Computer`
- `Logon_Type`
- `Status`
- `_time`

Actual field names depend on the Windows event collection method, Splunk input configuration, and field extractions.

## Important implementation notes

1. Replace `index=*` with the actual Windows Security event index.
2. Verify all field names against your ingested events.
3. Select an appropriate time range before running searches.
4. Tune thresholds using normal authentication behavior.
5. Investigate results before classifying activity as malicious.
6. Avoid treating a single failed login as proof of compromise.

## Validation status

The SPL files are illustrative detection queries. They require execution and validation against actual Windows Security event data before being described as tested or operational detections.
