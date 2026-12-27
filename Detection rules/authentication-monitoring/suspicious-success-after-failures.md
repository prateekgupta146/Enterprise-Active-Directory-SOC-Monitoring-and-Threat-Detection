

# Detection: Successful Logon Following Repeated Failures

## 1. Detection Overview

**Detection ID:** AD-AUTH-003

**Detection Name:** Successful Authentication Following Multiple Failed Attempts

**Category:** Authentication Monitoring

**Severity:** High — subject to investigation and context

**Primary Event IDs:** 4625, 4624

**Platform:** Windows Active Directory

## 2. Objective

Identify a successful authentication event that occurs after multiple failed authentication attempts involving the same account.

This pattern may indicate:

- A user eventually entering the correct password.
- A service recovering after an authentication issue.
- A possible brute-force attempt followed by successful access.
- Potential use of compromised credentials.

The detection is intended to identify activity for investigation, not to confirm account compromise.

## 3. Relevant Windows Events

| Event ID | Description |
|---|---|
| 4625 | Failed logon |
| 4624 | Successful logon |
| 4740 | Account locked out |
| 4648 | Explicit credentials used |

## 4. Detection Logic

Identify an account with multiple failed authentication events followed by a successful logon within a defined time period.

Suggested initial investigation criteria:

- At least 5 failed logon events for an account.
- A successful logon involving the same account within 15 minutes.
- Review whether the source address is consistent across events.
- Examine the destination host and logon type.

The source address may differ between events. A source mismatch can itself be useful context, but it should not automatically be treated as malicious.

## 5. Detection Workflow

```mermaid
flowchart TD
    A["Collect Failed Logon Events 4625"] --> B["Group by Target Account"]
    B --> C["Identify Repeated Failures"]
    C --> D["Look for Successful Logon 4624"]
    D --> E{"Success Within Defined Window?"}
    E -->|"No"| F["Continue Monitoring"]
    E -->|"Yes"| G["Correlate Source and Destination"]
    G --> H["Review Logon Type and Account Context"]
    H --> I["Check Endpoint and Domain Events"]
    I --> J["Document Investigation"]
```

## 6. Investigation Checklist

Review the following:

1. Target account involved in the failed attempts.
2. Number of failed authentication events.
3. Timestamp of the successful authentication.
4. Source addresses of failed and successful logons.
5. Destination computer.
6. Logon type associated with the successful event.
7. Whether the account is privileged.
8. Whether an account lockout occurred.
9. Whether the endpoint generated suspicious process activity.
10. Whether similar activity affected other accounts.

## 7. False Positive Considerations

Possible benign causes include:

- Users correcting an incorrectly entered password.
- Applications retrying authentication.
- Password synchronization issues.
- Remote access connectivity problems.
- Legitimate administrative activity.
- Multiple authentication sources associated with one account.

## 8. Recommended SOC Response

If the activity is suspicious:

- Review the successful logon in detail.
- Correlate the event with endpoint and domain controller telemetry.
- Check for unexpected account or group changes.
- Determine whether the account performed unusual actions after authentication.
- Escalate according to the organization's incident response process.
- Recommend account protection measures based on the evidence.

A successful login after failures is not sufficient evidence to declare a security incident without further investigation.

## 9. MITRE ATT&CK Mapping

Potential mappings:

- **T1110 — Brute Force**
- **T1078 — Valid Accounts**

Use these mappings only when the broader investigation supports the corresponding behavior.

## 10. Validation Status

**Status:** Detection specification documented; implementation and testing pending.

Validation should confirm that the correlation correctly identifies the same account across relevant events and does not incorrectly combine unrelated authentication activity.

