# Remote Administrative Access Monitoring

## 1. Objective

Monitor remote authentication and privileged logon activity to identify potentially unexpected administrative access to Windows systems.

The detection design correlates selected Windows Security events:

- Event ID 4624 – Successful logon.
- Event ID 4648 – Logon attempted using explicit credentials.
- Event ID 4672 – Special privileges assigned to a new logon.

## 2. Security relevance

Unexpected remote administrative access may be associated with:

- Misuse of privileged accounts.
- Compromised administrator credentials.
- Unauthorized remote system management.
- Access from unapproved workstations.
- Unexpected administrative activity outside normal maintenance periods.

These events must be interpreted together with account permissions, host role, and approved administrative procedures.

## 3. Relevant telemetry

| Event ID | Description | Investigation purpose |
|---|---|---|
| 4624 | Successful logon | Identify the session |
| 4648 | Explicit credentials used | Investigate credential usage |
| 4672 | Special privileges assigned | Identify privileged logon context |

Event ID 4672 does not independently establish privilege escalation. It may occur during legitimate administrative logons.

## 4. Illustrative Splunk detection

```spl
index=* EventCode=4672
| stats count as privileged_logon_events
        values(SubjectUserName) as accounts
        values(Computer) as affected_hosts
        by SubjectUserName
| sort - privileged_logon_events
```

## 5. Correlation considerations

For a stronger investigation, review the related 4624 event and its:

- Account identity.
- Logon ID.
- Logon type.
- Source network address.
- Destination hostname.
- Timestamp.

Where available, correlate events using the logon ID and other reliable identifiers. Confirm the exact field names and event relationships in your collected data.

Event ID 4648 may provide additional context when explicit credentials were used. It does not establish that the credentials were stolen.

## 6. Analyst investigation workflow

1. Identify the account associated with the privileged event.
2. Determine whether the account is authorized for administration.
3. Identify the affected endpoint or server.
4. Review the corresponding successful logon event.
5. Examine the source system and logon type.
6. Check for explicit credential usage.
7. Compare the activity with approved administrative procedures.
8. Correlate with endpoint and network telemetry.
9. Document the investigation and escalation decision.

## 7. Potential MITRE ATT&CK mapping

- **T1078 – Valid Accounts:** Consider when evidence supports misuse of legitimate credentials.
- **T1021 – Remote Services:** Consider when evidence supports adversarial use of remote access services.

Do not map an ordinary privileged logon directly to either technique without supporting evidence.

## 8. Expected analyst output

- Account and privilege context.
- Source and destination systems.
- Related logon records.
- Logon type and timestamp.
- Administrative authorization assessment.
- Supporting evidence.
- Investigation conclusion.

## 9. Validation status

This is a documented monitoring design. Validate event correlation, field extraction, and the expected administrative baseline before deploying it as an alert.
