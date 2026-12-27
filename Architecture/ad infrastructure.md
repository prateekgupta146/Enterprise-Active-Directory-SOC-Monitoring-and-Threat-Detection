

# Active Directory Infrastructure Design

## 1. Overview

This document describes the proposed Active Directory infrastructure for the Enterprise Active Directory SOC Monitoring and Threat Detection Lab.

Active Directory Domain Services (AD DS) provides centralized identity and access management for domain users, computers, and security groups.

The lab uses a Windows Server domain controller and a Windows client endpoint to represent a small enterprise identity environment.

**Architecture status:** Proposed reference design. Deployment and configuration must be validated separately.

## 2. Domain Configuration

| Configuration | Example value |
|---|---|
| Domain name | soclab.local |
| NetBIOS name | SOCLAB |
| Domain Controller | DC01 |
| Domain Controller IP | 192.168.56.10 |
| Client hostname | WIN11-01 |
| Client IP | 192.168.56.20 |
| DNS role | Hosted on DC01 |
| Directory service | Active Directory Domain Services |

These values are examples for a private lab. Use the actual values configured in the environment when implementing the project.

## 3. Infrastructure Components

### Domain Controller — DC01

The domain controller is responsible for:

- Hosting Active Directory Domain Services.
- Authenticating domain users and computers.
- Managing domain accounts and security groups.
- Providing DNS services for the lab domain.
- Generating Windows Security audit events.
- Recording relevant authentication and directory changes.

### Windows Client — WIN11-01

The Windows client represents an employee workstation.

Its monitoring responsibilities include:

- Recording successful and failed logons.
- Generating endpoint security events.
- Recording process activity when Sysmon is configured.
- Forwarding selected event logs to the SIEM when collection is configured.
- Providing a system for authorized security testing.

### Splunk SIEM

Splunk acts as the centralized security monitoring platform.

Its proposed responsibilities include:

- Receiving Windows event data.
- Searching and filtering security events.
- Detecting suspicious authentication activity.
- Monitoring account and group changes.
- Supporting alert triage and incident investigation.
- Presenting monitoring results through dashboards.

## 4. Logical Active Directory Structure

The following diagram illustrates a possible logical directory structure.

```mermaid
flowchart TD
    ROOT["soclab.local"]
    ROOT --> USERS["OU: Users"]
    ROOT --> COMPUTERS["OU: Workstations"]
    ROOT --> SERVERS["OU: Servers"]
    ROOT --> GROUPS["OU: Security Groups"]

    USERS --> U1["SOC Analyst Account"]
    USERS --> U2["Standard User Accounts"]

    COMPUTERS --> C1["WIN11-01"]

    SERVERS --> S1["DC01"]

    GROUPS --> G1["SOC-Analysts"]
    GROUPS --> G2["IT-Administrators"]
    GROUPS --> G3["Domain Security Groups"]
```

This is a suggested organizational layout. Actual OU names and group memberships should be documented after configuration.

## 5. Identity and Access Management

The lab should demonstrate the principle of least privilege.

Suggested account categories:

| Account category | Intended role |
|---|---|
| Standard user | Routine workstation activity |
| SOC analyst | Security monitoring and investigation |
| IT administrator | Authorized infrastructure administration |
| Test account | Controlled authentication and account-security simulations |

Use separate standard and administrative accounts where practical. Do not use a highly privileged account for routine workstation activity.

## 6. Active Directory Events to Monitor

| Event ID | Activity | SOC monitoring purpose |
|---|---|---|
| 4624 | Successful logon | Review successful authentication |
| 4625 | Failed logon | Identify repeated authentication failures |
| 4648 | Explicit credentials used | Investigate unusual credential use |
| 4740 | Account locked out | Investigate possible password attacks |
| 4720 | User account created | Monitor new account creation |
| 4722 | User account enabled | Monitor account enablement |
| 4724 | Password reset attempted | Review password reset activity |
| 4726 | User account deleted | Monitor account deletion |
| 4738 | User account changed | Investigate account modifications |
| 4728 / 4732 / 4756 | Group member added | Monitor security group membership changes |
| 4729 / 4733 / 4757 | Group member removed | Monitor security group membership changes |
| 4768 | Kerberos TGT requested | Review Kerberos authentication |
| 4769 | Kerberos service ticket requested | Investigate unusual service-ticket activity |
| 4771 | Kerberos pre-authentication failed | Identify suspicious authentication failures |
| 4776 | NTLM credential validation | Review NTLM authentication activity |

Event availability depends on the system role, audit policy, configuration, and the activity being performed. An event alone does not prove malicious behavior.

## 7. Audit Policy Considerations

Relevant audit categories may include:

- Account Logon
- Logon/Logoff
- Account Management
- Directory Service Access
- Detailed Tracking
- Policy Change

Enable only the audit settings needed for the lab and verify that the expected events are actually generated.

For directory service access monitoring, appropriate auditing and object SACL configuration may be required. Event ID 4662 should not be treated as standalone proof of a particular attack technique.

## 8. Security Recommendations

- Use strong, unique passwords for lab accounts.
- Keep privileged accounts separate from standard accounts.
- Restrict access to domain administration tools.
- Monitor unexpected account and group modifications.
- Review inactive or unnecessary accounts.
- Protect the domain controller from unauthorized access.
- Maintain backups or recoverable VM snapshots.
- Keep the lab isolated from production identity systems.

## 9. Expected SOC Outcome

The Active Directory infrastructure provides identity-related telemetry that can support security monitoring and investigation.

By reviewing authentication, account management, group membership, and Kerberos activity, a SOC analyst can identify events requiring further investigation and document findings using a structured incident response process.

