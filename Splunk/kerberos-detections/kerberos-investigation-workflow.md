# Kerberos Investigation Workflow

## 1. Objective

Provide a structured workflow for investigating unusual Kerberos authentication and ticket-related activity using Splunk.

## 2. Investigation triggers

- Repeated pre-authentication failures.
- Unusual service-ticket request volume.
- Unexpected service-ticket requests for sensitive accounts.
- Encryption-type patterns that differ from the environment's baseline.
- Unusual authentication activity involving a specific user or workstation.

## 3. Investigation procedure

### Step 1 – Identify the affected account

Record the account name, source address, reporting Domain Controller, and detection timestamp.

### Step 2 – Review Event ID 4771

Inspect pre-authentication failures, including the failure code and originating client.

### Step 3 – Review Event ID 4768

Examine TGT request activity and compare it with the account's normal authentication behavior.

### Step 4 – Review Event ID 4769

Identify the requested services, requesting account, source address, and ticket encryption type where available.

### Step 5 – Establish a timeline

Correlate relevant Kerberos events and establish whether the activity represents normal authentication or an unusual pattern.

### Step 6 – Investigate encryption characteristics

Review RC4 and AES usage in the context of service-account configuration, application requirements, and historical behavior.

### Step 7 – Correlate supporting evidence

Review related authentication, endpoint, and network telemetry where available.

### Step 8 – Document the outcome

Classify the investigation as:

- Benign
- Suspicious
- Inconclusive
- Escalated

## 4. Evidence documentation

| Evidence | Details |
|---|---|
| Affected account | `[ACCOUNT]` |
| Source address | `[IP ADDRESS]` |
| Event IDs | `[4768 / 4769 / 4771]` |
| Requested services | `[SERVICE NAMES]` |
| Encryption type | `[OBSERVED VALUE]` |
| Failure code | `[OBSERVED VALUE, IF APPLICABLE]` |
| Timeline | `[TIME RANGE]` |
| Investigation result | `[CONCLUSION]` |

## 5. Analyst recommendations

- Verify whether the account and requested services are expected.
- Review the source workstation or server.
- Compare encryption behavior with the normal environment baseline.
- Preserve relevant Domain Controller events.
- Escalate suspicious activity with supporting evidence.
- Document the investigation and final conclusion.

## 6. Important note

A 4769 event or RC4 encryption value alone does not prove Kerberoasting. Analysts must evaluate the complete authentication pattern, service-account context, and supporting evidence before assigning an attack classification.
