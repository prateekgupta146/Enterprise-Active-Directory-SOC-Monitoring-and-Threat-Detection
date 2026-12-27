

# Enterprise Active Directory Network Architecture

## 1. Overview

This document describes the proposed network architecture for an Enterprise Active Directory Security Monitoring and Threat Detection Lab.

The architecture separates identity infrastructure, user endpoints, and security monitoring components into logical roles. This helps demonstrate how authentication activity and endpoint security events can be collected and investigated by a SOC analyst.

**Architecture status:** Proposed reference design. Actual deployment details may differ.

## 2. Network Components

| Component | Example hostname | Example IP | Purpose |
|---|---|---|---|
| Domain Controller | DC01 | 192.168.56.10 | Active Directory, DNS and domain authentication |
| Windows Endpoint | WIN11-01 | 192.168.56.20 | Domain-joined workstation and event source |
| Splunk Server | SPLUNK01 | 192.168.56.30 | Centralized log collection, searching and alerting |
| Analyst Workstation | ANALYST01 | 192.168.56.40 | Administrative access and investigation |

**Note:** These are illustrative addresses for a private lab network. They are not verified deployment addresses. The Splunk server and analyst workstation may be hosted differently depending on available hardware.

## 3. Logical Network Diagram

The following diagram represents the proposed communication and monitoring relationships.

```mermaid
flowchart TB
    subgraph LAB["Private SOC Lab Network"]
        DC["DC01<br/>Active Directory + DNS<br/>192.168.56.10"]
        WIN["WIN11-01<br/>Domain-Joined Endpoint<br/>192.168.56.20"]
        SPL["SPLUNK01<br/>SIEM Platform<br/>192.168.56.30"]
        ANA["ANALYST01<br/>SOC Analyst Workstation<br/>192.168.56.40"]

        WIN <-->|"Domain authentication<br/>and DNS"| DC
        DC -->|"Windows Security Events"| SPL
        WIN -->|"Windows Events + Sysmon<br/>via Forwarder (proposed)"| SPL
        ANA -->|"Dashboard access<br/>and investigations"| SPL
    end

    ATT["Controlled Test Activity"]
    ATT -->|"Authorized lab simulations"| WIN
```

## 4. Network Segmentation and Security Considerations

The lab should use an isolated private virtual network where possible.

Recommended controls:

- Keep test systems isolated from production networks.
- Restrict administrative access to authorized lab users.
- Use strong passwords for domain accounts.
- Avoid exposing domain controller services directly to the public internet.
- Permit only the network communication required for domain operations and log forwarding.
- Use host firewalls and appropriate access controls.
- Take virtual machine snapshots before controlled simulations.
- Never use real organizational credentials in the lab.

## 5. Monitoring Boundaries

The SOC monitoring environment focuses on:

- Domain authentication activity.
- Failed and successful logons.
- Account creation, modification and deletion.
- Privileged group membership changes.
- Kerberos authentication events.
- Endpoint process and network activity, where Sysmon is configured.
- Suspicious access patterns requiring investigation.

## 6. Implementation Notes

The example network is a logical reference design, not a claim that all four systems have been deployed.

Before implementation, verify:

1. The virtual network allows the required communication between lab systems.
2. The domain controller uses a suitable static IP configuration.
3. The Windows endpoint can resolve the domain through the domain controller's DNS service.
4. The endpoint is successfully joined to the domain.
5. Splunk can receive and search the intended Windows event data.
6. Firewall rules permit only the required lab traffic.

## 7. Expected SOC Outcome

This architecture provides a foundation for investigating identity-related security events across domain infrastructure and endpoints.

A SOC analyst can use the collected telemetry to identify suspicious authentication patterns, investigate account changes, review privileged access activity, and correlate endpoint events with domain activity.

