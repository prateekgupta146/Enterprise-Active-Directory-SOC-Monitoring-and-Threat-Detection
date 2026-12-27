# Lateral Movement Detection

## Overview

Lateral movement refers to activity in which an adversary attempts to access or move between systems within an environment after obtaining an initial foothold.

In an Active Directory environment, monitoring remote authentication, administrative access, and unusual host-to-host activity can help SOC analysts identify potentially suspicious behavior.

This folder documents defensive detection logic for investigating lateral movement indicators.

## Monitoring objectives

- Identify unusual Remote Desktop Protocol (RDP) logons.
- Monitor unexpected network logon activity.
- Detect unusual administrative access across endpoints.
- Correlate authentication events with source and destination systems.
- Support investigations involving potential valid-account misuse.

## Relevant Windows Security Event IDs

| Event ID | Description | Monitoring purpose |
|---|---|---|
| 4624 | Successful logon | Identify successful authentication |
| 4625 | Failed logon | Identify failed authentication |
| 4648 | Logon attempted using explicit credentials | Investigate explicit credential usage |
| 4672 | Special privileges assigned to a new logon | Add context to privileged sessions |
| 4778 | A session was reconnected to a Window Station | Review session reconnection |
| 4779 | A session was disconnected from a Window Station | Review session disconnection |

Event ID 4624 Logon Type 3 generally represents a network logon. Logon Type 10 generally represents a RemoteInteractive logon, commonly associated with RDP.

## Detection coverage

| Detection | Primary telemetry | Investigation focus |
|---|---|---|
| Suspicious RDP logon | 4624, Logon Type 10 | Unexpected remote sessions |
| Unusual network logon | 4624, Logon Type 3 | Host-to-host authentication |
| Remote administrative access | 4624, 4672, 4648 | Privileged remote access |
| Lateral movement correlation | Multiple events | Source-to-destination relationships |

## Important interpretation notes

- A successful remote logon does not automatically indicate lateral movement.
- Event ID 4672 does not independently prove privilege escalation.
- Event ID 4648 indicates explicit credential usage, not necessarily credential theft.
- RDP and network logons are common in legitimate enterprise operations.
- Investigations should consider account roles, approved administration tools, source systems, and normal activity baselines.

## Potential MITRE ATT&CK mappings

- T1021.001 – Remote Desktop Protocol.
- T1078 – Valid Accounts.
- T1021 – Remote Services.

Map techniques only when supporting evidence establishes the relevant behavior.

## Validation status

The rules in this folder are documented detection designs. Validate event collection, field extraction, and detection logic against authorized lab telemetry before describing them as operational or tested detections.
