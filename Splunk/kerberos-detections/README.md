# Splunk Kerberos Detection and Monitoring

## Overview

This folder contains illustrative Splunk SPL searches for monitoring Kerberos authentication activity in an Active Directory environment.

Kerberos monitoring helps SOC analysts investigate authentication failures, unusual ticket requests, and suspicious service-ticket activity.

## Monitoring objectives

- Monitor Kerberos pre-authentication failures.
- Analyze Ticket Granting Ticket (TGT) requests.
- Review service-ticket request patterns.
- Investigate unusual encryption-type usage.
- Identify potential Kerberoasting indicators.
- Correlate Kerberos events during incident investigations.

## Relevant Windows Security Event IDs

| Event ID | Description |
|---|---|
| 4768 | Kerberos TGT requested |
| 4769 | Kerberos service ticket requested |
| 4771 | Kerberos pre-authentication failed |

These events are generally collected from Windows Domain Controllers.

## Detection coverage

| Search | Purpose |
|---|---|
| Kerberos Pre-Authentication Failures | Identify repeated authentication failures |
| Service Ticket Request Analysis | Review service-ticket request volume |
| Encryption Type Analysis | Investigate unusual encryption characteristics |
| Suspicious Kerberos Activity | Identify deviations from normal behavior |

## Important investigation considerations

- Event 4771 may indicate incorrect credentials or suspicious authentication attempts.
- Event 4768 records TGT requests.
- Event 4769 records service-ticket requests.
- RC4 encryption (`0x17`) can be an investigation clue, but does not independently prove malicious activity.
- Kerberoasting requires supporting evidence beyond a service-ticket request.
- Normal applications and service accounts can generate substantial Kerberos activity.

## Data requirements

Example fields used in the searches:

- `EventCode`
- `TargetUserName`
- `IpAddress`
- `ServiceName`
- `TicketEncryptionType`
- `Computer`
- `_time`

Field names and availability depend on Windows version, event XML, collection configuration, and Splunk field extractions.

## Validation status

The searches are illustrative detection queries. Validate them against actual Domain Controller telemetry and tune the detection logic using environmental baselines before describing them as tested or operational.
