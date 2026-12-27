# Splunk SOC Monitoring Dashboards

## Overview

This folder documents dashboard designs for monitoring Active Directory security events through Splunk.

The dashboards are intended to help SOC analysts review authentication activity, privileged access, Kerberos events, and potential lateral movement indicators from a centralized monitoring interface.

## Dashboard objectives

- Provide visibility into Windows authentication activity.
- Highlight unusual account and privilege changes.
- Monitor Kerberos authentication patterns.
- Support investigation of remote access activity.
- Improve security-event triage and investigation.

## Dashboard inventory

| Dashboard | Monitoring focus |
|---|---|
| Authentication Monitoring | Successful and failed logons |
| Privileged Access | Administrative activity and group changes |
| Kerberos Monitoring | TGT, service-ticket, and pre-authentication events |
| Lateral Movement | Remote logons and host-to-host authentication |

## Recommended dashboard panels

- Total authentication events.
- Successful versus failed logons.
- Top accounts generating failed logons.
- Authentication activity by source address.
- Privileged-group membership changes.
- Kerberos event distribution.
- Service-ticket request trends.
- RemoteInteractive logon activity.
- Unusual account-to-host relationships.

## Data requirements

The dashboard searches assume Windows Security events are collected and indexed in Splunk.

Example fields:

- `EventCode`
- `TargetUserName`
- `SubjectUserName`
- `IpAddress`
- `Computer`
- `Logon_Type`
- `ServiceName`
- `TicketEncryptionType`
- `_time`

Field extraction and index configuration must be verified before implementation.

## Dashboard implementation notes

The Markdown files in this folder document proposed dashboard layouts and illustrative SPL panel searches. They are not exported Splunk dashboard configurations.

A dashboard becomes operational only after its searches are validated and its panels are created in Splunk.

## Validation status

These are dashboard design specifications. Capture genuine Splunk screenshots only after implementing and validating the dashboards in an actual environment.
