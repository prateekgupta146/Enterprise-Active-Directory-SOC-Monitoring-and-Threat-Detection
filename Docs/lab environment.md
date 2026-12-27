# 03. Lab Environment and Infrastructure

## 1. Overview

This document defines the proposed technical environment for the Enterprise Active Directory SOC Monitoring and Threat Detection Lab.

The environment is designed to simulate a small enterprise Windows infrastructure in which identity-related security events can be collected, monitored, and investigated.

## 2. Lab Components

| Component | Recommended Platform | Purpose |
|---|---|---|
| Hypervisor | Oracle VirtualBox | Virtual machine management |
| Domain Controller | Windows Server 2022/2025 | Active Directory services |
| Endpoint | Windows 11 | Domain-joined workstation |
| SIEM | Splunk Enterprise | Log monitoring and investigation |
| Endpoint Telemetry | Sysmon | Process and system activity |
| Administration | PowerShell | Windows administration |
| Detection Framework | Sigma | Detection rule development |

## 3. Proposed Virtual Machine Configuration

The following specifications are planning references, not verified deployment details.

### Domain Controller

- Operating System: Windows Server 2022 or 2025
- RAM: 4 GB minimum for a lightweight lab
- CPU: 2 virtual processors
- Storage: 60 GB or more
- Role: Active Directory Domain Services and DNS

### Domain-Joined Workstation

- Operating System: Windows 11
- RAM: 4 GB minimum
- CPU: 2 virtual processors
- Storage: 50 GB or more
- Role: User activity and endpoint security telemetry

### SIEM Environment

- Platform: Splunk Enterprise
- Deployment: Dedicated VM or supported existing host
- Role: Security event indexing, searching, alerting, and visualization

Resource requirements depend on the Windows versions, Splunk workload, and available physical hardware.

## 4. Active Directory Configuration

The planned configuration includes:

- Installing Active Directory Domain Services.
- Promoting the Windows Server to a Domain Controller.
- Creating a dedicated laboratory domain.
- Configuring DNS.
- Creating organizational units.
- Creating standard domain user accounts.
- Creating a dedicated administrative account.
- Joining the Windows workstation to the domain.

## 5. Security Logging Configuration

The environment should collect relevant Windows security telemetry.

Important event categories include:

- Account logon events.
- Logon and logoff events.
- Account management.
- Security group management.
- Privilege use.
- Policy changes.
- System events.

Sysmon can provide additional endpoint visibility, including process creation, network connections, and other configured telemetry.

## 6. SIEM Integration

Splunk Enterprise will be used to centralize and investigate security events.

The integration should include:

1. Configure Windows event collection.
2. Forward relevant Security event logs.
3. Configure Sysmon event collection.
4. Verify connectivity and ingestion.
5. Confirm event timestamps and source information.
6. Validate searches against actual indexed events.

A Windows Universal Forwarder or another supported collection mechanism may be used.

## 7. Validation Checklist

- [ ] Domain Controller is configured.
- [ ] Active Directory domain is operational.
- [ ] DNS resolution works.
- [ ] Domain users are created.
- [ ] Workstation is domain-joined.
- [ ] Windows Security auditing is enabled.
- [ ] Sysmon is installed and generating events.
- [ ] Splunk receives Windows Security events.
- [ ] Splunk receives configured Sysmon events.
- [ ] Test events are searchable.

## 8. Infrastructure Security

The laboratory should follow basic security controls:

- Use isolated networking.
- Apply strong passwords to lab accounts.
- Separate standard and administrative accounts.
- Limit unnecessary services.
- Maintain VM snapshots.
- Keep software updated.
- Do not use production credentials.

## 9. Implementation Status

Each component must be validated before being marked operational.

Configuration screenshots, event samples, and ingestion validation evidence should be maintained in the repository's screenshots directory.
