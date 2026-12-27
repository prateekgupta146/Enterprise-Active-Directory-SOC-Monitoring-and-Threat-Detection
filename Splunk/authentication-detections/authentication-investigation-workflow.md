# Authentication Investigation Workflow

## 1. Objective

Provide a structured workflow for investigating authentication-related alerts using Windows Security event data in Splunk.

## 2. Investigation triggers

An analyst may begin an investigation when observing:

- Repeated failed authentication attempts.
- Multiple accounts targeted from one source.
- Successful logons following unusual failed logon activity.
- Authentication from unexpected source systems.
- Unexpected account lockouts.
- Authentication behavior inconsistent with normal user activity.

## 3. Investigation procedure

### Step 1 – Identify the alert

Record the alert name, timestamp, affected account, source address, and destination system.

### Step 2 – Review failed logons

Examine Event ID 4625 and identify the affected accounts, source systems, failure status, and event frequency.

### Step 3 – Review successful logons

Examine Event ID 4624 to identify successful authentication activity related to the account or source.

### Step 4 – Identify account lockouts

Review Event ID 4740 to determine whether repeated failures resulted in account lockout.

### Step 5 – Review Kerberos and NTLM activity

Where relevant, examine Event IDs 4771 and 4776 to understand the authentication mechanism and failure context.

### Step 6 – Establish the timeline

Organize related events chronologically and identify significant changes in authentication behavior.

### Step 7 – Determine the outcome

Classify the investigation as:

- Benign
- Suspicious
- Inconclusive
- Escalated

## 4. Evidence documentation

| Evidence | Details |
|---|---|
| Account | `[ACCOUNT NAME]` |
| Source IP | `[SOURCE ADDRESS]` |
| Destination | `[HOSTNAME]` |
| Event IDs | `[RELEVANT EVENT IDS]` |
| Time range | `[START AND END TIME]` |
| Failed attempts | `[OBSERVED COUNT]` |
| Successful logons | `[OBSERVED COUNT]` |
| Investigation result | `[CONCLUSION]` |

## 5. Analyst recommendations

- Verify whether the source system is authorized.
- Check with the account owner or system administrator when appropriate.
- Review related authentication events.
- Preserve relevant logs.
- Escalate suspected account compromise according to incident-response procedures.
- Document the evidence supporting the final decision.

## 6. Important note

A high authentication failure count does not automatically indicate an attack. Legitimate application behavior, incorrect passwords, and configuration problems can produce similar patterns.

The analyst must validate the evidence and consider the operational context before escalating.
