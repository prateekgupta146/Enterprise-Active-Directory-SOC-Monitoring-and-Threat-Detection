# Lateral Movement Correlation

## 1. Purpose

Provide a structured approach for correlating authentication events across Windows systems to identify potentially suspicious movement between endpoints and servers.

This detection design combines authentication context, source and destination systems, and privileged-access indicators.

## 2. Detection objectives

Identify patterns such as:

- One account authenticating to multiple unusual destinations.
- Unexpected remote access to sensitive servers.
- Privileged logons originating from unapproved workstations.
- Unusual RDP activity combined with other suspicious authentication events.
- Authentication patterns inconsistent with the user's normal role.

## 3. Relevant Windows Security events

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4648 | Explicit credential usage |
| 4672 | Special privileges assigned |
| 4778 | Session reconnected |
| 4779 | Session disconnected |

Additional endpoint and network telemetry can help establish the context of remote access.

## 4. Illustrative Splunk query: authentication relationships

```spl
index=* EventCode=4624
| eval logon_type=coalesce(Logon_Type, LogonType)
| where logon_type=3 OR logon_type=10
| stats count as successful_logons
        dc(Computer) as destination_count
        values(Computer) as destination_hosts
        values(logon_type) as logon_types
        by TargetUserName IpAddress
| where destination_count >= 3
| sort - destination_count
```

## 5. Query notes

- The query is an illustrative starting point for network and remote-interactive logons.
- Confirm the actual field names and data types in your Splunk environment.
- `Computer` should represent the destination system in the collected event.
- The destination-count threshold is illustrative and should be tuned.
- A source address can be missing, loopback, or otherwise unsuitable for reliable attribution.
- Review the raw event before drawing conclusions.

## 6. Correlation workflow

### Step 1 – Identify the account

Determine which identity generated the activity and whether it is a standard user, service account, or administrator.

### Step 2 – Identify source and destination

Establish the originating system and the systems receiving the authentication requests.

### Step 3 – Review authentication types

Determine whether the activity involves network logons, RDP, or other remote-access patterns.

### Step 4 – Review privileged activity

Check for related Event ID 4672 records and establish whether the privileges are expected.

### Step 5 – Compare with baseline

Evaluate the account's normal destination systems, authentication frequency, time of access, and administrative responsibilities.

### Step 6 – Correlate supporting evidence

Review relevant endpoint, network, and identity-management telemetry.

### Step 7 – Document the result

Record the event sequence, supporting evidence, uncertainty, and recommended next steps.

## 7. Potential MITRE ATT&CK mapping

| Technique | Investigation relevance |
|---|---|
| T1021 – Remote Services | Evidence of adversarial use of remote services |
| T1021.001 – Remote Desktop Protocol | Evidence of adversarial RDP use |
| T1078 – Valid Accounts | Evidence of legitimate-account misuse |

Technique mapping must be based on observed behavior, not merely the presence of an event ID.

## 8. Investigation outcome

Classify the activity as:

- **Benign:** Verified legitimate administrative or application activity.
- **Suspicious:** Evidence indicates unusual behavior requiring additional investigation.
- **Inconclusive:** Available telemetry does not establish the cause.
- **Escalated:** Evidence warrants incident-response handling.

## 9. Analyst documentation

Record:

- Case or alert identifier.
- Account name.
- Source system and address.
- Destination systems.
- Relevant event IDs.
- Authentication timeline.
- Privilege context.
- Baseline comparison.
- Supporting evidence.
- Investigation outcome.

## 10. Validation status

This document describes a correlation strategy and illustrative SPL query. Validate it with genuine Windows Security logs and authorized lab activity before presenting it as a tested detection.
