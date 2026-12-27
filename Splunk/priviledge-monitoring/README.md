# Splunk Privilege Monitoring

## Overview

This folder contains illustrative Splunk SPL searches for monitoring privileged access and account-management activity in a Windows Active Directory environment.

Privileged identity monitoring is an important SOC function because unauthorized account changes or administrative access may affect the confidentiality, integrity, and availability of enterprise systems.

## Monitoring objectives

- Monitor privileged security-group membership changes.
- Identify privileged logon activity.
- Track user-account modifications.
- Monitor unexpected account creation.
- Support investigations involving suspicious privilege-related activity.

## Relevant Windows Security Event IDs

| Event ID | Description |
|---|---|
| 4720 | User account created |
| 4722 | User account enabled |
| 4724 | Attempt to reset an account password |
| 4725 | User account disabled |
| 4726 | User account deleted |
| 4738 | User account changed |
| 4728 | Member added to a security-enabled global group |
| 4729 | Member removed from a security-enabled global group |
| 4732 | Member added to a security-enabled local group |
| 4733 | Member removed from a security-enabled local group |
| 4756 | Member added to a security-enabled universal group |
| 4757 | Member removed from a security-enabled universal group |
| 4672 | Special privileges assigned to a new logon |

## Detection coverage

| Search | Monitoring purpose |
|---|---|
| Privileged Group Membership Changes | Identify group membership modifications |
| Privileged Logon Monitoring | Review privileged logon activity |
| User Account Modification Monitoring | Track account-management events |
| Suspicious Account Creation | Identify account creation for investigation |

## Data requirements

The searches assume Windows Security events are collected in Splunk.

Example fields include:

- `EventCode`
- `SubjectUserName`
- `TargetUserName`
- `MemberName`
- `Computer`
- `_time`

Actual field names depend on the event source and Splunk field extractions.

## Important implementation notes

- Confirm which groups are privileged in the monitored environment.
- Maintain an approved administrator and service-account inventory.
- Review the actor, affected account, destination system, and timestamp.
- Tune alert severity according to group sensitivity and business context.
- Event ID 4672 alone does not establish privilege escalation.

## Validation status

The searches are illustrative detection queries and require validation against actual Active Directory Security event data before being described as tested or operational.
