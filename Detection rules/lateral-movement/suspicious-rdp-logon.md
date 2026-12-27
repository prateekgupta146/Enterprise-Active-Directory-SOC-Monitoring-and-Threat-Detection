# Suspicious RDP Logon Detection

## 1. Objective

Identify potentially unusual Remote Desktop Protocol (RDP) authentication activity involving Active Directory accounts and Windows endpoints.

Windows Security Event ID 4624 records successful logons. Logon Type 10 generally represents a RemoteInteractive logon, commonly associated with RDP.

## 2. Security relevance

Unexpected RDP access may indicate:

- Use of a compromised account.
- Remote access from an unauthorized workstation.
- Administrative access outside an approved maintenance window.
- Unexpected access to sensitive systems.

However, legitimate administrators and support personnel frequently use RDP. Investigation must consider approved access patterns.

## 3. Relevant telemetry

| Field | Investigation use |
|---|---|
| Event ID | Confirm successful logon event |
| Logon Type | Identify RemoteInteractive logon |
| Target account | Identify the authenticated identity |
| Source address | Identify the originating system |
| Destination hostname | Identify the accessed endpoint |
| Timestamp | Establish the session time |
| Authentication package | Add authentication context |

## 4. Illustrative Splunk detection

```spl
index=* EventCode=4624 Logon_Type=10
| stats count as rdp_logons
        values(TargetUserName) as accounts
        values(Computer) as destination_hosts
        by IpAddress
| sort - rdp_logons
```

## 5. Query notes

- Confirm that your event data uses `EventCode`, `Logon_Type`, `TargetUserName`, `Computer`, and `IpAddress`.
- Some Windows event inputs expose the logon type as `LogonType`.
- Verify that the source address is extracted from the correct raw event field.
- Use a defined time range and compare activity with approved remote-access patterns.
- This query identifies RDP-related logons for investigation; it does not independently classify them as malicious.

## 6. Analyst investigation workflow

1. Identify the account associated with the session.
2. Identify the destination endpoint.
3. Review the source IP address and hostname.
4. Determine whether the account is authorized to access the destination.
5. Check whether the session occurred during an expected time window.
6. Correlate with events 4625, 4648, and 4672 where relevant.
7. Review endpoint and remote-access logs for supporting evidence.
8. Document the investigation outcome.

## 7. Potential MITRE ATT&CK mapping

**T1021.001 – Remote Desktop Protocol**

Consider this mapping when evidence supports adversarial use of RDP for remote access or lateral movement. An ordinary RDP logon is not sufficient evidence.

## 8. Expected analyst output

- Account name.
- Source system and address.
- Destination endpoint.
- Logon timestamp.
- Authorization and baseline assessment.
- Supporting event records.
- Investigation conclusion.

## 9. Validation status

This is an illustrative detection design. Validate the query and event-field mappings against actual Windows Security logs before treating it as a tested detection.
