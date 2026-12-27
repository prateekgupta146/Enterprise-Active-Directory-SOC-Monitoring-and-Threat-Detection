# Suspicious Kerberos Service-Ticket Activity

## 1. Objective

Identify unusual Kerberos service-ticket request patterns that may warrant investigation for potential Kerberoasting or abnormal service-account access.

Windows Security Event ID **4769** records a Kerberos service-ticket request on a Domain Controller.

## 2. Security relevance

Kerberoasting is an attack technique in which an adversary requests service tickets associated with accounts that have Service Principal Names (SPNs) and attempts to recover account passwords offline.

Unusual service-ticket activity may be a useful investigation signal, particularly when it involves:

- An account requesting tickets for an unusual number of services.
- A client requesting service tickets outside its normal activity pattern.
- Unexpected access to sensitive service accounts.
- Unusual encryption-type patterns.
- Activity inconsistent with the user's normal role or workstation.

**Important:** A 4769 event, an RC4 encryption type, or a high request count alone does not prove Kerberoasting.

## 3. Relevant telemetry

| Field | Investigation use |
|---|---|
| Event ID | Confirm event 4769 |
| Account name | Identify the requesting identity |
| Service name | Identify the requested service |
| Client address | Identify the source system |
| Ticket encryption type | Review encryption characteristics |
| Timestamp | Establish request frequency |
| Domain Controller | Identify the reporting system |

Check the raw event XML and actual SIEM field extractions. Field names can differ by collection method and Windows version.

## 4. Illustrative Splunk detection: service-ticket request volume

```spl
index=* EventCode=4769
| stats count as ticket_requests
        dc(ServiceName) as unique_services
        values(ServiceName) as requested_services
        values(Computer) as domain_controllers
        by TargetUserName IpAddress
| where unique_services >= 5 AND ticket_requests >= 10
| sort - ticket_requests
```

**Query notes:**

- Replace the index and field names according to your data.
- `TargetUserName`, `IpAddress`, and `ServiceName` are example field names; verify them in your environment.
- The thresholds are illustrative and must be tuned using normal activity baselines.
- Run the search over a defined time range to avoid aggregating unrelated activity.

## 5. Encryption-type investigation

The ticket encryption type can provide additional context during a service-ticket investigation.

For example, RC4 encryption (`0x17`) may be worth reviewing when it appears unexpectedly in an environment that normally uses stronger encryption. However:

- RC4 usage is not proof of malicious activity.
- Legacy systems and application compatibility can explain RC4 usage.
- AES-based service-ticket activity can also be relevant to an investigation.
- Review account configuration, service ownership, and surrounding events.

## 6. Analyst investigation workflow

1. Identify the account requesting service tickets.
2. Review the source client address and host identity.
3. Determine which services received ticket requests.
4. Compare the activity with the account's historical baseline.
5. Review the encryption types in the raw events.
6. Check whether the requested services are associated with legitimate SPNs.
7. Correlate with other authentication and endpoint telemetry.
8. Record findings and escalate only when the combined evidence supports further action.

## 7. Potential MITRE ATT&CK mapping

- **T1558.003 – Kerberoasting:** Consider when service-ticket activity and supporting evidence are consistent with Kerberoasting behavior.

Do not map every Event ID 4769 occurrence to Kerberoasting.

## 8. Expected analyst output

- Requesting account.
- Source client address.
- Requested service names.
- Ticket encryption types.
- Event time range and request volume.
- Baseline comparison.
- Supporting evidence and investigation conclusion.

## 9. Validation status

This is an illustrative defensive detection design. Validate field extraction, event coverage, and thresholds against authorized lab or enterprise telemetry before describing it as tested.
