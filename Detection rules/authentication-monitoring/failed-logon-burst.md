

# Detection: Failed Logon Burst

## 1. Detection Overview

**Detection ID:** AD-AUTH-001

**Detection Name:** Repeated Failed Logon Attempts

**Category:** Authentication Monitoring

**Severity:** Medium — subject to investigation and context

**Primary Event ID:** 4625

**Platform:** Windows Active Directory

## 2. Objective

Identify repeated failed authentication attempts against Windows accounts within a defined time period.

A high volume of failed logons may indicate:

- Brute-force activity.
- Incorrectly configured applications or services.
- Stale credentials.
- Automated authentication attempts.
- User mistakes or legitimate operational issues.

The detection provides an investigation lead rather than a definitive conclusion.

## 3. Relevant Windows Event

**Event ID 4625 — An account failed to log on.**

Useful event fields include:

| Field | Description |
|---|---|
| TargetUserName | Account targeted by the logon attempt |
| IpAddress | Source IP address, if recorded |
| WorkstationName | Originating workstation, if available |
| LogonType | Type of attempted logon |
| Status | Failure status |
| SubStatus | Additional failure information |
| Computer | System where the event was recorded |

## 4. Detection Logic

Identify multiple failed logon events associated with the same source address within a short time window.

Suggested initial investigation criteria:

- At least 10 failed attempts.
- Occurring within a 5-minute window.
- Grouped by source address.
- Review the number of distinct targeted accounts.

These are illustrative starting thresholds. Tune them after examining normal authentication activity.

## 5. Detection Workflow

```mermaid
flowchart TD
    A["Collect Event ID 4625"] --> B["Group Failed Logons"]
    B --> C["Evaluate Count and Time Window"]
    C --> D{"Threshold Exceeded?"}
    D -->|"No"| E["Continue Monitoring"]
    D -->|"Yes"| F["Create Investigation Lead"]
    F --> G["Review Source and Target Accounts"]
    G --> H["Check Related Authentication Events"]
    H --> I["Document Findings"]
```

## 6. Investigation Checklist

When this detection is triggered, the SOC analyst should review:

1. Source IP address and originating workstation.
2. Number of failed logons.
3. Number of distinct targeted accounts.
4. Target account names.
5. Logon type and authentication context.
6. Failure status and substatus values.
7. Whether account lockout events occurred.
8. Whether successful authentication followed the failures.
9. Whether the source is a known application, server, or administrative system.

## 7. False Positive Considerations

Possible benign causes include:

- Incorrect passwords entered repeatedly.
- Applications using expired credentials.
- Scheduled tasks with outdated passwords.
- Misconfigured services.
- Authorized security testing.
- Shared workstations with multiple users.

## 8. Recommended SOC Response

If the activity appears suspicious:

- Preserve the relevant authentication events.
- Identify affected accounts and systems.
- Check for related successful logons.
- Review account lockout activity.
- Escalate according to organizational incident response procedures.
- Recommend credential protection or account investigation where justified.

Do not disable accounts or block addresses solely because a threshold was exceeded without considering operational impact and authorization.

## 9. MITRE ATT&CK Mapping

**Potential technique:** T1110 — Brute Force.

This mapping is appropriate when the surrounding evidence supports repeated attempts to guess or obtain valid credentials.

## 10. Validation Status

**Status:** Detection specification documented; implementation and testing pending.

A live detection should be marked validated only after testing against actual Windows events and confirming the expected results.

