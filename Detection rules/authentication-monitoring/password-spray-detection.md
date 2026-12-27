

# Detection: Password Spraying Activity

## 1. Detection Overview

**Detection ID:** AD-AUTH-002

**Detection Name:** Multiple Account Authentication Failures from a Common Source

**Category:** Authentication Monitoring

**Severity:** High — subject to investigation and context

**Primary Event IDs:** 4625, 4771

**Platform:** Windows Active Directory

## 2. Objective

Identify authentication patterns in which a common source generates failed login attempts against multiple user accounts.

Password spraying is a credential attack in which an attacker attempts a small number of commonly used passwords across multiple accounts rather than repeatedly targeting a single account.

This detection focuses on identifying the resulting authentication pattern. It does not establish which password was attempted or prove malicious intent.

## 3. Relevant Windows Events

| Event ID | Description | Monitoring purpose |
|---|---|---|
| 4625 | Failed logon | Identify failed Windows authentication |
| 4771 | Kerberos pre-authentication failed | Identify Kerberos authentication failures |
| 4776 | NTLM credential validation | Review NTLM authentication failures |

The availability of these events depends on the authentication protocol, audit configuration, and system generating the event.

## 4. Detection Logic

Identify a common source address associated with failed authentication attempts against multiple distinct user accounts within a defined time window.

Suggested initial investigation criteria:

- At least 10 failed authentication events.
- At least 5 distinct targeted accounts.
- Activity within a 10-minute window.
- A common source address, where available.

These are illustrative thresholds, not universal indicators of password spraying.

## 5. Detection Workflow

```mermaid
flowchart TD
    A["Collect Authentication Failures"] --> B["Identify Source Addresses"]
    B --> C["Count Distinct Target Accounts"]
    C --> D["Evaluate Time Window"]
    D --> E{"Multiple Accounts Targeted?"}
    E -->|"No"| F["Continue Monitoring"]
    E -->|"Yes"| G["Review Related Events"]
    G --> H["Check for Successful Logons"]
    H --> I["Investigate Source and Accounts"]
    I --> J["Document Assessment"]
```

## 6. Investigation Checklist

The analyst should examine:

- Source IP address and source workstation.
- Number of unique targeted accounts.
- Total authentication failure count.
- Time distribution of the attempts.
- Whether accounts belong to privileged groups.
- Whether successful logons occurred from the same source.
- Whether account lockouts were generated.
- Whether the source is a known VPN, proxy, server, or administrative system.
- Whether similar activity occurred across other domain controllers.

## 7. False Positive Considerations

Potential benign explanations include:

- Misconfigured enterprise applications.
- Authentication problems in centralized services.
- Multiple users accessing a shared system.
- Incorrectly configured identity integrations.
- Authorized security assessments.
- Network address translation causing multiple users to share a source address.

A shared source address does not necessarily identify a single individual or device.

## 8. Recommended SOC Response

When the pattern appears suspicious:

1. Preserve the relevant authentication events.
2. Identify affected user accounts.
3. Correlate failures with successful logons and endpoint telemetry.
4. Review privileged account exposure.
5. Escalate to the identity or incident response team when warranted.
6. Follow approved credential-reset and account-protection procedures.

## 9. MITRE ATT&CK Mapping

**Technique:** T1110.003 — Password Spraying.

This mapping should be used when the observed pattern and supporting evidence are consistent with password spraying.

## 10. Validation Status

**Status:** Detection specification documented; implementation and testing pending.

The detection must be evaluated against actual authentication logs, including benign activity, before being considered validated.

