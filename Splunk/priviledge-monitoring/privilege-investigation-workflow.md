# Privilege Investigation Workflow

## 1. Objective

Provide a structured approach for investigating privileged access and account-management alerts using Splunk and Windows Security event data.

## 2. Investigation triggers

An investigation may be initiated by:

- Unexpected privileged-group membership changes.
- Unusual privileged logon activity.
- Unexpected account creation.
- Account enablement or password-reset events.
- Administrative activity outside approved maintenance windows.

## 3. Investigation procedure

### Step 1 – Identify the event

Record the event ID, timestamp, reporting Domain Controller, initiating account, and affected account.

### Step 2 – Review the change initiator

Identify the account responsible for the modification and determine whether it is authorized to perform the action.

### Step 3 – Identify the affected identity or group

Determine which account or security group was modified and assess its privilege level.

### Step 4 – Review the event context

Examine the raw event details and correlate relevant account-management and authentication records.

### Step 5 – Verify authorization

Compare the activity with approved change requests, identity lifecycle processes, and administrative procedures.

### Step 6 – Correlate supporting evidence

Review relevant events such as 4624, 4672, 4720, 4728, 4732, and 4756, as applicable.

### Step 7 – Determine the outcome

Classify the activity as:

- Benign
- Suspicious
- Inconclusive
- Escalated

## 4. Evidence documentation

| Evidence | Details |
|---|---|
| Event ID | `[EVENT ID]` |
| Initiating account | `[ACTOR]` |
| Affected account/group | `[TARGET]` |
| Domain Controller | `[HOSTNAME]` |
| Timestamp | `[TIMESTAMP]` |
| Approved change reference | `[REFERENCE OR NONE]` |
| Investigation result | `[CONCLUSION]` |

## 5. Analyst recommendations

- Verify the legitimacy of the administrative action.
- Review the affected account's current permissions.
- Preserve relevant Windows Security events.
- Escalate unauthorized privilege changes according to incident-response procedures.
- Document all findings and supporting evidence.

## 6. Important note

An account-management event does not automatically indicate malicious activity. Administrative changes, employee onboarding, service maintenance, and approved identity-management operations can generate similar events.

Always validate the initiator, target, group sensitivity, and authorization context.
