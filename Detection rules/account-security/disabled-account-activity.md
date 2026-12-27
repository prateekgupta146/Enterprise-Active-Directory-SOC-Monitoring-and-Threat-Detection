

# Detection: Authentication Involving Disabled Accounts

## 1. Detection Overview

**Detection ID:** AD-ACC-004

**Detection Name:** Suspicious Activity Involving Disabled User Accounts

**Category:** Account Security Monitoring

**Severity:** High — subject to investigation

**Primary Event IDs:** 4624, 4625, 4725

## 2. Objective

Identify authentication activity involving accounts that have been disabled, and investigate unexpected account lifecycle or authentication behavior.

Disabled accounts should not normally be used for routine authentication. However, event interpretation requires care because authentication systems, cached credentials, replication delays, and event timing can affect what is observed.

## 3. Relevant Windows Events

| Event ID | Description |
|---|---|
| 4725 | A user account was disabled |
| 4624 | An account successfully logged on |
| 4625 | An account failed to log on |
| 4722 | A user account was enabled |

**Important:** Event 4624 does not by itself establish that the account was disabled at the time of authentication. The analyst must correlate the event with account state, timestamps, domain controller information, and relevant directory records.

## 4. Detection Logic

Identify successful or failed authentication events involving accounts believed to be disabled.

Investigate:

- Authentication occurring after a documented account disablement.
- Unexpected account re-enablement.
- Authentication involving recently disabled accounts.
- Repeated authentication failures involving disabled accounts.
- Activity associated with privileged or former employee accounts.

The detection requires a reliable source of account-state information. A simple sequence of 4725 and 4624 events should not be treated as definitive proof of authentication with a disabled account.

## 5. Detection Workflow

```mermaid
flowchart TD
    A["Collect Account Disablement Event 4725"] --> B["Identify Affected Account"]
    B --> C["Establish Account State and Timestamp"]
    C --> D["Review Authentication Events"]
    D --> E["Identify Event 4624 or 4625"]
    E --> F["Check Re-enablement Event 4722"]
    F --> G["Correlate Domain and Endpoint Evidence"]
    G --> H["Assess Whether Activity Was Expected"]
    H --> I["Document Findings"]
```

## 6. Investigation Checklist

- Which account was disabled?
- When was the account disabled?
- Which system recorded the disablement?
- Was the account later enabled?
- Was authentication observed after the disablement?
- Which domain controller handled the authentication?
- Is there evidence of replication or timing differences?
- Was the account associated with a service or scheduled task?
- Was the activity approved?

## 7. False Positive Considerations

- Account state changes occurring close to authentication events.
- Domain controller replication delays.
- Cached credentials and disconnected endpoints.
- Service accounts with unexpected dependencies.
- Approved account reactivation.
- Incorrect event correlation.

## 8. Recommended SOC Response

If the activity appears suspicious:

1. Verify the account's actual directory state.
2. Confirm the sequence of disablement and authentication events.
3. Review any subsequent account re-enablement.
4. Investigate the source workstation and authentication context.
5. Check for other suspicious account or group changes.
6. Escalate to the identity security team.
7. Document the evidence and response.

## 9. MITRE ATT&CK Mapping

Potential mapping:

- **T1078 — Valid Accounts**, where evidence supports unauthorized use of valid credentials.

Do not assign this technique solely because an authentication event is associated with an account that was previously disabled.

## 10. Validation Status

**Status:** Detection specification documented; implementation and testing pending.

Validation must confirm account state at the relevant time and correctly account for event ordering, replication, and authentication context.

