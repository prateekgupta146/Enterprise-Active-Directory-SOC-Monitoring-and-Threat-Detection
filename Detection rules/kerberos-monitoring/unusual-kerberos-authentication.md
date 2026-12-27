# Unusual Kerberos Authentication Detection

## 1. Objective

Identify deviations from normal Kerberos authentication behavior by correlating TGT requests, service-ticket requests, and pre-authentication failures.

This detection design uses:

- Event ID 4768 – Kerberos TGT requested.
- Event ID 4769 – Kerberos service ticket requested.
- Event ID 4771 – Kerberos pre-authentication failed.

## 2. Detection scenarios

Potentially suspicious patterns include:

- A user account generating an unusual number of authentication failures.
- A client requesting tickets for services it does not normally access.
- Authentication activity originating from an unexpected workstation.
- A sudden change in the volume or distribution of Kerberos requests.
- Repeated failures followed by an unexpected successful authentication.

These patterns are investigation leads, not standalone proof of compromise.

## 3. Illustrative Splunk query: Kerberos event activity

```spl
index=* EventCode IN (4768, 4769, 4771)
| eval event_type=case(
    EventCode=4768, "TGT Request",
    EventCode=4769, "Service Ticket Request",
    EventCode=4771, "Pre-Authentication Failure"
)
| stats count as event_count
        values(event_type) as event_types
        values(Computer) as domain_controllers
        by TargetUserName IpAddress
| sort - event_count
```

**Query notes:**

- Verify the event-code and account field names in your SIEM.
- Some event types may not expose identical account or address fields.
- Missing values can affect grouping and should be handled according to your ingestion format.
- Use a defined time range and compare results with historical activity.

## 4. Baseline comparison

A useful investigation compares current behavior with expected behavior for the same:

- User account.
- Source workstation or client address.
- Service account or SPN.
- Time of day and working schedule.
- Authentication frequency.
- Application or business function.

A high event count is not necessarily suspicious. Service accounts and application servers may generate substantial legitimate Kerberos traffic.

## 5. Investigation workflow

1. Identify the account and source system.
2. Determine which Kerberos event types occurred.
3. Review the timestamps and event sequence.
4. Inspect failure codes for Event ID 4771.
5. Review service names and encryption types for Event ID 4769.
6. Compare the activity with historical account and host behavior.
7. Correlate with events 4624 and 4625 where appropriate.
8. Check endpoint and network telemetry for supporting evidence.
9. Document whether the activity is expected, suspicious, or inconclusive.

## 6. Potential MITRE ATT&CK mapping

| Technique | When it may be relevant |
|---|---|
| T1110 – Brute Force | Evidence supports password-guessing behavior |
| T1110.003 – Password Spraying | One source targets multiple accounts in a spray-like pattern |
| T1078 – Valid Accounts | Evidence indicates misuse of a legitimate account |
| T1558.003 – Kerberoasting | Service-ticket behavior and supporting evidence indicate Kerberoasting |

Event IDs alone are insufficient to establish these techniques.

## 7. Expected analyst output

- Account and source system.
- Kerberos event types and timestamps.
- Service-ticket details, where available.
- Failure-code analysis.
- Baseline comparison.
- Related authentication activity.
- Investigation verdict and supporting evidence.

## 8. Validation status

This document describes a correlation strategy and illustrative SPL. It requires validation against actual Domain Controller telemetry and environment-specific baselines.
