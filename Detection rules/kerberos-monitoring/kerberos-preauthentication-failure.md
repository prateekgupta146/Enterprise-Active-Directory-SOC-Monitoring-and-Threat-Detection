# Kerberos Pre-Authentication Failure Monitoring

## 1. Objective

Monitor repeated Kerberos pre-authentication failures to identify potentially suspicious authentication activity involving Active Directory accounts.

Windows Security Event ID **4771** records a Kerberos pre-authentication failure on a Domain Controller.

## 2. Security relevance

Repeated failures may be associated with:

- Incorrect passwords entered by users.
- Expired or outdated credentials stored by applications.
- Misconfigured services.
- Password guessing or other suspicious authentication attempts.

A failure event by itself does not establish malicious activity. Analysts should evaluate the account, client address, failure code, frequency, and surrounding events.

## 3. Relevant telemetry

| Field | Investigation use |
|---|---|
| Event ID | Confirm event 4771 |
| Target account | Identify the affected identity |
| Client address | Identify the originating system |
| Failure code | Understand the authentication failure |
| Timestamp | Establish frequency and sequence |
| Domain Controller | Identify the reporting system |

Field names may differ in the raw Windows event and the SIEM. Inspect the event's XML or parsed fields before using a query.

## 4. Illustrative Splunk detection

```spl
index=* EventCode=4771
| stats count as failure_count
        dc(TargetUserName) as unique_accounts
        values(TargetUserName) as affected_accounts
        values(Computer) as domain_controllers
        by IpAddress
| where failure_count >= 10
| sort - failure_count
```

**Query notes:**

- Replace `index=*` with the appropriate Windows Security event index.
- Confirm that `EventCode`, `TargetUserName`, `Computer`, and `IpAddress` match your actual field extractions.
- The threshold of 10 is an illustrative starting point, not a universal security threshold.
- Consider grouping by a time window and tuning the threshold to the environment.

## 5. Failure-code investigation

A pre-authentication failure code such as `0x18` can be consistent with invalid pre-authentication information, including an incorrect password.

Do not interpret a failure code in isolation. Verify the raw event and the applicable Windows event documentation.

## 6. Analyst investigation workflow

1. Identify the affected account or accounts.
2. Review the originating client address.
3. Determine whether the failures are isolated or repeated.
4. Check whether multiple accounts are affected by the same source.
5. Correlate with events 4624, 4625, and other relevant authentication activity.
6. Check whether the source is an approved application, service, or workstation.
7. Document the evidence and determine whether escalation is necessary.

## 7. Potential MITRE ATT&CK mapping

- **T1110 – Brute Force:** Consider when repeated authentication failures indicate password guessing.
- **T1110.003 – Password Spraying:** Consider when a source attempts authentication against multiple accounts using a limited number of passwords.

These mappings require supporting behavioral evidence. Event 4771 alone does not prove either technique.

## 8. Expected analyst output

- Affected account list.
- Source client address.
- Failure count and time range.
- Relevant failure codes.
- Related successful or failed logons.
- Analyst conclusion and recommended response.

## 9. Validation status

This document contains an illustrative detection design. Validate the query against actual Event ID 4771 telemetry and tune the threshold before treating it as an active alert.
