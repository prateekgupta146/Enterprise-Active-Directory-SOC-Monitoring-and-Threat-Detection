

# Detection: Suspicious Account Creation

## 1. Detection Overview

**Detection ID:** AD-ACC-001

**Detection Name:** Unexpected Active Directory User Account Creation

**Category:** Account Security Monitoring

**Severity:** Medium to High, depending on context

**Primary Event ID:** 4720

## 2. Objective

Identify newly created user accounts that may represent unauthorized account provisioning or suspicious identity-management activity.

Unexpected account creation can be associated with unauthorized persistence, misuse of administrative privileges, or compromised administrative credentials.

## 3. Relevant Windows Event

**Event ID 4720 — A user account was created.**

Important investigation fields:

| Field | Description |
|---|---|
| SubjectUserName | Account that performed the creation |
| TargetUserName | Newly created account |
| SubjectDomainName | Domain of the initiating account |
| TargetDomainName | Domain of the new account |
| Computer | System recording the event |
| TimeCreated | Creation timestamp |

## 4. Detection Logic

Identify account-creation events and evaluate:

- Whether the creator is authorized.
- Whether the new account is expected.
- Whether the account name follows organizational naming standards.
- Whether the account was created outside normal provisioning procedures.
- Whether the account subsequently received privileged group membership.

Suggested investigation triggers:

- Account created by an unexpected administrative account.
- Account created outside an approved onboarding window.
- Account created without a corresponding change request.
- Newly created account added to a sensitive group.

These conditions are contextual indicators, not proof of malicious activity.

## 5. Detection Workflow

```mermaid
flowchart TD
    A["Collect Event ID 4720"] --> B["Identify New Account"]
    B --> C["Identify Account Creator"]
    C --> D["Verify Authorization"]
    D --> E["Review Account Attributes"]
    E --> F["Check Group Membership Changes"]
    F --> G["Determine Whether Creation Was Expected"]
    G --> H["Document Investigation"]
```

## 6. Investigation Checklist

1. Identify the newly created account.
2. Identify the account responsible for creating it.
3. Verify whether the creator had authorized administrative responsibilities.
4. Check the creation timestamp.
5. Review account attributes and naming conventions.
6. Look for subsequent account enablement or modification.
7. Check whether the account was added to privileged groups.
8. Review authentication activity involving the new account.

## 7. False Positive Considerations

- Employee onboarding.
- Service-account provisioning.
- Approved application deployments.
- Automated identity-management workflows.
- Authorized administrative maintenance.

## 8. Recommended SOC Response

If creation appears unauthorized:

- Preserve the relevant Windows Security events.
- Verify the new account with the identity administration team.
- Review subsequent authentication and group membership activity.
- Escalate according to incident response procedures.
- Recommend disabling or restricting the account only through an approved response process.

## 9. MITRE ATT&CK Mapping

**Potential technique:** T1136 — Create Account.

The mapping should be used when evidence supports account creation as part of unauthorized activity.

## 10. Validation Status

**Status:** Detection specification documented; implementation and testing pending.

