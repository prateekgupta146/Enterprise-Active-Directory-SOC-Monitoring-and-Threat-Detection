# 02. Enterprise Active Directory Architecture

## 1. Introduction

Active Directory Domain Services (AD DS) is a Microsoft directory service used to manage enterprise identities, computers, authentication, and access permissions within a Windows domain environment.

In this project, Active Directory serves as the central identity infrastructure monitored by the SOC.

The architecture focuses on authentication monitoring, account security, privilege management, endpoint visibility, and centralized security event analysis.

## 2. Proposed Enterprise Environment

The proposed lab contains the following components:

| Component | Role |
|---|---|
| Windows Server | Domain Controller |
| Active Directory Domain Services | Identity and access management |
| Windows 11 | Domain-joined workstation |
| Splunk Enterprise | Centralized SIEM monitoring |
| Sysmon | Endpoint telemetry |
| Windows Event Viewer | Security event inspection |
| PowerShell | Administrative and investigative utilities |

## 3. Logical Architecture

The environment follows a centralized monitoring architecture.

### Main Components

**Domain Controller**

- Maintains the Active Directory domain.
- Manages domain users and computers.
- Processes domain authentication requests.
- Generates relevant Windows security events.

**Domain-Joined Workstation**

- Represents an enterprise employee endpoint.
- Generates authentication and endpoint activity.
- Produces Windows Security and Sysmon telemetry.

**SIEM Platform**

- Receives forwarded security events.
- Stores and indexes collected telemetry.
- Supports searches, correlation, dashboards, and alerts.
- Helps analysts investigate suspicious activity.

## 4. Logical Network Design

The proposed architecture uses an isolated laboratory network.

Example addressing scheme:

| System | Example IP |
|---|---|
| Domain Controller | 192.168.56.10 |
| Windows Workstation | 192.168.56.20 |
| Splunk Server | 192.168.56.30 |

These addresses are illustrative and must be adapted to the actual lab network.

Example domain name: `soclab.local`

## 5. Authentication Architecture

Domain authentication involves communication between domain-joined systems and the Domain Controller.

The monitoring process focuses on:

- User authentication attempts.
- Successful and failed logons.
- Kerberos authentication events.
- Account lockout activity.
- Privileged account usage.
- Authentication from unexpected systems.

## 6. Security Telemetry Flow

The proposed telemetry pipeline is:

1. A user performs an authentication or account-related activity.
2. Windows generates relevant security events.
3. Sysmon records supported endpoint activity.
4. Configured log forwarding mechanisms transfer events to Splunk.
5. Splunk indexes the incoming telemetry.
6. Detection searches identify suspicious patterns.
7. The SOC Analyst investigates the resulting alerts.

## 7. Security Boundaries

The lab should use isolated virtual networking wherever possible.

Recommended controls:

- Restrict access to the Domain Controller.
- Use dedicated laboratory accounts.
- Avoid real organizational credentials.
- Keep attack simulations within authorized systems.
- Restrict administrative privileges.
- Maintain backups or snapshots.
- Avoid exposing laboratory services directly to the public internet.

## 8. Architecture Considerations

This is a proposed architecture rather than a claim that every component is already deployed.

The actual implementation may differ depending on hardware resources, virtualization configuration, Splunk deployment mode, and available Windows licenses.

The architecture will be updated as implementation and validation progress.
