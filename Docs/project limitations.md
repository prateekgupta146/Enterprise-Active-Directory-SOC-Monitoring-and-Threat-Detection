# 08. Project Limitations and Future Improvements

## 1. Introduction

This document describes the technical limitations, implementation considerations, and potential future improvements associated with the Enterprise Active Directory SOC Monitoring and Threat Detection Lab.

Understanding limitations is important because security monitoring systems cannot identify every suspicious activity with complete accuracy.

## 2. Infrastructure Limitations

### Virtualized Environment

The laboratory uses a virtualized infrastructure rather than a full enterprise production environment.

Potential limitations include:

- Limited hardware resources.
- Reduced network complexity.
- Limited numbers of domain users and endpoints.
- Simplified enterprise authentication patterns.
- Differences from production infrastructure.

### Windows Event Logging

Security monitoring depends on the availability and configuration of Windows auditing.

Potential limitations include:

- Missing audit policies.
- Incomplete event collection.
- Log retention restrictions.
- Incorrect timestamps.
- Differences in event availability across systems.

## 3. SIEM Limitations

Splunk detection capabilities depend on the quality and completeness of collected telemetry.

Potential challenges include:

- Incorrect field extraction.
- Missing event sources.
- Inconsistent log formats.
- Indexing delays.
- Incorrect detection thresholds.
- High alert volumes.
- False-positive detections.

## 4. Detection Engineering Limitations

Detection rules are designed to identify specific patterns and behaviors.

However:

- Attackers may modify their techniques.
- Legitimate administrative activity may trigger alerts.
- Some attack behaviors require additional telemetry.
- Individual event IDs rarely provide complete context.
- Detection thresholds may require environment-specific tuning.

Therefore, detection rules require continuous validation and improvement.

## 5. MITRE ATT&CK Mapping Limitations

MITRE ATT&CK mapping is based on the observed behavior represented by the detection.

A security event does not automatically confirm that a particular attack technique occurred.

Technique mapping should consider:

- Actual observed behavior.
- Available evidence.
- Relevant technique descriptions.
- Supporting endpoint and authentication telemetry.

## 6. Security and Testing Limitations

All simulations are intended for authorized laboratory environments.

The project does not attempt to reproduce every enterprise attack scenario.

Some attack techniques may require additional infrastructure, specialized configurations, or telemetry sources that are outside the scope of the laboratory.

## 7. Future Improvements

Potential improvements include:

### Expanded Identity Monitoring

- Monitor additional Active Directory security events.
- Develop more detailed privileged account monitoring.
- Improve identity behavior baselining.

### Advanced Detection Engineering

- Implement additional Sigma rules.
- Develop correlation-based detections.
- Introduce detection quality metrics.
- Improve false-positive reduction.

### Automated Incident Response

- Integrate a SOAR platform.
- Automate alert enrichment.
- Introduce incident case management.
- Develop approved response playbooks.

### Threat Intelligence Integration

- Integrate external threat intelligence feeds.
- Enrich suspicious IP addresses and domains.
- Improve investigation context.

### Advanced Monitoring

- Expand endpoint telemetry.
- Introduce network monitoring.
- Investigate additional Kerberos attack patterns.
- Develop more comprehensive detection coverage.

## 8. Conclusion

This project provides a foundation for understanding enterprise identity security monitoring and SOC investigation practices.

The limitations identified in this document highlight areas where additional telemetry, infrastructure, detection engineering, and automation can improve monitoring effectiveness.

The project will evolve through implementation, validation, and continuous improvement.
