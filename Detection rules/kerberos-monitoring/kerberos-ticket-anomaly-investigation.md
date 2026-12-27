# Kerberos Ticket Anomaly Investigation

## 1. Purpose

Provide a repeatable investigation procedure for analysts reviewing unusual Kerberos ticket activity in an Active Directory environment.

The procedure focuses on identifying the affected identity, source system, requested service, event sequence, and supporting evidence.

## 2. Relevant event types

| Event ID | Meaning | Investigation question |
|---|---|---|
| 4768 | TGT request | Is the authentication request expected? |
| 4769 | Service-ticket request | Is the requested service normal for this account? |
| 4771 | Pre-authentication failure | Are repeated failures occurring? |
| 4624 | Successful logon | Was there a related successful logon? |
| 4625 | Failed logon | Are there additional failed authentication attempts? |

These events may be distributed across different Domain Controllers and systems. Correlation requires consistent timestamps and appropriate event collection.

## 3. Investigation procedure

### Step 1 – Identify the alert

Record:

- Alert or case identifier.
- Detection name.
- Detection timestamp.
- Affected account.
- Source IP address or hostname.
- Reporting Domain Controller.

### Step 2 – Review the Kerberos events

Inspect the raw records for:

- Event ID.
- Account name.
- Source address.
- Service name, if applicable.
- Ticket encryption type, if available.
- Failure code, if applicable.
- Event timestamp.

Do not assume every field is present in every event.

### Step 3 – Establish the activity sequence

Build a timeline of relevant 4768, 4769, and 4771 events.

Determine whether the activity consists of:

- Normal authentication requests.
- Repeated pre-authentication failures.
- Unusual service-ticket requests.
- A change in the account's normal authentication behavior.

### Step 4 – Examine account and service context

Review:

- Whether the account is a standard user or service account.
- Whether the account is expected to request the identified services.
- Whether the service has a legitimate owner.
- Whether the source system is approved for the activity.
- Whether recent administrative or account changes may explain the behavior.

### Step 5 – Correlate supporting telemetry

Where available, examine:

- Events 4624 and 4625.
- Account-management events.
- Endpoint process telemetry.
- Relevant network activity.
- Change-management or administrative records.

A single Kerberos event should not be treated as conclusive evidence of compromise.

### Step 6 – Record the conclusion

Use one of the following investigation outcomes:

| Outcome | Meaning |
|---|---|
| Benign | Activity has a reasonable, verified explanation |
| Suspicious | Evidence warrants further investigation |
| Inconclusive | Available telemetry is insufficient |
| Escalated | Evidence has been referred for incident response |

## 4. Investigation report template

### Case information

- Case ID: `[CASE-ID]`
- Detection name: `[DETECTION-NAME]`
- Date/time: `[TIMESTAMP AND TIME ZONE]`
- Analyst: `[ANALYST NAME]`
- Affected account: `[ACCOUNT]`
- Source system: `[HOSTNAME / IP]`

### Evidence collected

| Evidence | Observation |
|---|---|
| Event IDs | `[4768 / 4769 / 4771 / OTHER]` |
| Authentication pattern | `[OBSERVATION]` |
| Requested services | `[SERVICE NAMES, IF AVAILABLE]` |
| Encryption type | `[VALUE, IF AVAILABLE]` |
| Related logons | `[4624 / 4625 FINDINGS]` |
| Baseline comparison | `[EXPECTED OR UNUSUAL]` |

### Analyst assessment

`[Document the observed behavior and explain why it is considered benign, suspicious, or inconclusive.]`

### Recommended next steps

`[Document evidence preservation, further telemetry collection, escalation, or closure rationale.]`

## 5. Potential MITRE ATT&CK mapping

Map a technique only when the investigation evidence supports it.

- T1558.003 – Kerberoasting.
- T1110 – Brute Force.
- T1110.003 – Password Spraying.
- T1078 – Valid Accounts.

## 6. Investigation quality checklist

- [ ] Raw event records reviewed.
- [ ] Account and source system identified.
- [ ] Event timestamps normalized.
- [ ] Relevant service-ticket details examined.
- [ ] Authentication activity correlated.
- [ ] Baseline and business context considered.
- [ ] Findings documented.
- [ ] Escalation or closure rationale recorded.

## 7. Validation status

This is a reusable investigation template. Populate it with genuine event evidence from an authorized environment. Do not present illustrative entries or AI-generated visuals as proof of an actual investigation.
