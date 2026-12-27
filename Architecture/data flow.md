

# Security Telemetry and Data Flow Architecture

## 1. Overview

This document explains the proposed flow of security telemetry from Active Directory infrastructure and Windows endpoints into Splunk.

The objective is to centralize relevant security events so that a SOC analyst can search, correlate, detect, and investigate suspicious activity.

**Architecture status:** Proposed data-flow design. Actual ingestion, parsing, and detection must be validated in the deployed environment.

## 2. Data Sources

### A. Domain Controller

The domain controller can generate:

- Windows Security events.
- Domain authentication events.
- Account management events.
- Kerberos authentication events.
- Security group membership changes.
- Relevant system and service events.

### B. Windows Endpoint

The domain-joined workstation can generate:

- Windows Security events.
- System events.
- Application events.
- Sysmon process creation events, if configured.
- Sysmon network connection events, if configured.
- Other endpoint telemetry enabled in the lab.

### C. Sysmon

Sysmon provides detailed endpoint telemetry when correctly installed and configured.

Examples include:

| Sysmon Event ID | Description |
|---|---|
| 1 | Process creation |
| 3 | Network connection |
| 7 | Image loaded, if configured |
| 11 | File creation |
| 13 | Registry value set |

The events generated depend on the Sysmon configuration. Not every event category is necessarily enabled.

## 3. Proposed Telemetry Flow

```mermaid
flowchart TD
    DC["Domain Controller<br/>Windows Security Logs"]
    WIN["Windows Endpoint<br/>Security and System Logs"]
    SYS["Sysmon<br/>Endpoint Telemetry"]

    UF1["Splunk Universal Forwarder<br/>(if deployed)"]
    UF2["Splunk Universal Forwarder<br/>(if deployed)"]

    SPL["Splunk Enterprise<br/>Centralized Ingestion"]
    PARSE["Parsing and Field Extraction"]
    SEARCH["SPL Searches and Correlation"]
    DETECT["Detection Rules and Alerts"]
    SOC["SOC Analyst<br/>Triage and Investigation"]
    REPORT["Incident Findings<br/>and Documentation"]

    DC --> UF1
    WIN --> UF2
    SYS --> UF2
    UF1 --> SPL
    UF2 --> SPL
    SPL --> PARSE
    PARSE --> SEARCH
    SEARCH --> DETECT
    DETECT --> SOC
    SOC --> REPORT
```

The diagram represents one possible collection design. Depending on the lab setup, Windows event data may be collected through a Universal Forwarder or another supported collection method.

## 4. Collection and Ingestion

The proposed collection process consists of:

1. Generate Windows Security and endpoint events.
2. Configure the required event channels and audit policies.
3. Configure the collection method on the relevant systems.
4. Send selected telemetry to Splunk.
5. Verify that events arrive in the intended Splunk index.
6. Confirm timestamps, host information, and event identifiers.
7. Validate field extraction before creating detection searches.

Do not assume that installing a forwarder automatically means every event channel is being collected.

## 5. Data Processing and Detection

Once events reach Splunk, the monitoring workflow can include:

### Event Identification

Identify the event source, host, timestamp, event ID, and relevant user or account fields.

### Field Extraction

Verify that fields such as the following are available:

- `EventCode`
- `Computer`
- `TargetUserName`
- `SubjectUserName`
- `Source_Network_Address`
- `LogonType`
- `Account_Name`

Field names vary by input configuration, sourcetype, and extraction method. Validate them against the actual indexed events.

### Correlation

Correlate related events to identify patterns that may warrant investigation.

Examples:

- Multiple failed logons followed by a successful logon.
- Repeated account lockouts across multiple users.
- Unexpected privileged group membership changes.
- Unusual Kerberos service-ticket activity.
- Suspicious endpoint process activity near an authentication anomaly.

## 6. Example Splunk Search

The following is an illustrative starting point for identifying repeated failed logons by source address.

```spl
index=* EventCode=4625
| stats count as failed_attempts
    dc(TargetUserName) as unique_users
    values(Computer) as affected_systems
    by Source_Network_Address
| where failed_attempts >= 10
| sort - failed_attempts
```

**Important:** This search is a starting example, not a validated production detection. Confirm the index, sourcetype, field names, event coverage, and threshold against the actual environment. Consider time windows, exclusions, and known administrative activity before using it as an alert.

## 7. Detection and Alerting Workflow

A typical detection workflow is:

1. Ingest relevant telemetry.
2. Identify suspicious activity using SPL searches.
3. Apply suitable thresholds and exclusions.
4. Map the behavior to MITRE ATT&CK where evidence supports the mapping.
5. Generate an alert or investigation lead.
6. Review related events and affected accounts.
7. Determine whether the activity is benign, suspicious, or confirmed malicious.
8. Document evidence, impact, and recommended actions.

A detection alert is an investigation lead, not automatic proof of compromise.

## 8. SOC Investigation Output

For each investigated alert, document:

| Field | Description |
|---|---|
| Case ID | Unique investigation reference |
| Alert name | Detection that initiated the investigation |
| Timestamp | Relevant event time and timezone |
| Affected host | System associated with the activity |
| Affected account | User or service account involved |
| Source address | Source address, if available |
| Evidence | Relevant events and supporting observations |
| MITRE mapping | Technique mapping supported by evidence |
| Severity | Assessed investigation priority |
| Findings | Analyst's conclusion |
| Recommended action | Appropriate response or follow-up |

## 9. Data Quality and Validation

Before relying on detections, verify:

- Events are arriving consistently.
- Event timestamps and timezones are understood.
- Hostnames and account fields are populated.
- Duplicate events are not distorting counts.
- Required audit policies are enabled.
- Sysmon configuration captures the intended activity.
- Detection searches return expected results for known test events.
- False positives and benign administrative activity are considered.

## 10. Expected SOC Outcome

The proposed data-flow architecture connects identity and endpoint telemetry to centralized monitoring and investigation.

It provides a repeatable workflow for reviewing security events, detecting suspicious patterns, correlating evidence, and documenting incident findings.

