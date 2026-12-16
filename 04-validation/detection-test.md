# Phase 6 — Threat Detection and SOC Alert Investigation

**Author:** Najib Rezai  
**Organisation:** Contoso Professional Services  
**Date:** 16 December 2026  
**Scenario:** Enterprise Endpoint Onboarding  
**Platform:** Microsoft Defender XDR  

---

## 1. Executive Summary

This phase validates the ability of Microsoft Defender
for Endpoint to detect, block and report simulated
suspicious endpoint behaviour.

An authorised Microsoft behaviour monitoring
demonstration was performed on a Windows 11
lab endpoint.

Microsoft Defender successfully detected the test
behaviour, terminated the associated activity
and recorded successful remediation.

The resulting security alert was investigated using
the Defender alert story, process tree, device
timeline and Advanced Hunting.

### Key Security Achievements

| Metric | Observed Result |
|---|---|
| Pre-Test Active Alerts | 0 |
| Generated Test Alerts | 1 |
| Observed Detection Interval | Approximately 1 second |
| Behaviour Detection | Successful |
| Process Termination | Successful |
| Automated Remediation | Successful |

---

## 2. Business Objective

Contoso Professional Services requires its
Security Operations Centre to detect, investigate
and respond to suspicious endpoint activities
through a centralised security platform.

The objectives of this exercise were to:

- Validate endpoint threat detection.
- Confirm centralised security alert generation.
- Investigate affected devices and accounts.
- Analyse suspicious process relationships.
- Correlate security evidence using KQL.
- Assess automated remediation outcomes.
- Practise structured SOC alert triage.

---

## 3. Test Environment

| Attribute | Configuration |
|---|---|
| Endpoint | Workstation-002 |
| Operating System | Windows 11 Pro |
| Intended Employee | Daniel Silva |
| Actual User | Authorised local lab account |
| Security Platform | Microsoft Defender XDR |
| Device Tag | MDE-PILOT-SOC |
| Business Criticality | Medium |
| Onboarding Status | Onboarded |
| Sensor Health | Active |
| Deployment Scope | Single authorised lab VM |

---

## 4. Pre-Test Security Baseline

Before executing the detection demonstration,
the Microsoft Defender alert queue was reviewed.

The selected one-week view contained zero
alerts with New or In Progress status.

This established the initial security baseline
against which the detection results could
be compared.

### Practical Evidence

![Pre-Test Security Baseline](../screenshots-sanitised/scenario-1/06-01-pre-test-alert-baseline.png)

*Figure 1 — Microsoft Defender alert queue before
the controlled detection test.*

---

## 5. Safe Detection Test Execution

Microsoft's official behaviour monitoring
demonstration was selected to validate endpoint
detection and reporting capabilities.

The demonstration was executed using PowerShell
within the authorised Windows lab environment.

The exercise did not involve real malware,
unauthorised systems or production infrastructure.

### Practical Evidence

![Safe Detection Test Execution](../screenshots-sanitised/scenario-1/06-02-safe-detection-test-execution.png)

*Figure 2 — Execution of the authorised Microsoft
behaviour monitoring demonstration.*

### Security Considerations

- Existing endpoint protections remained enabled.
- Testing was restricted to one authorised VM.
- No real malicious software was introduced.
- Confidential test commands are excluded
  from public evidence.

---

## 6. Security Alert Generation

Following execution of the demonstration,
Microsoft Defender generated the following alert:

**Suspicious 'BmTestOfflineUI' behavior was blocked**

### Detection Results

| Attribute | Observed Result |
|---|---|
| Alert Title | Suspicious 'BmTestOfflineUI' behavior was blocked |
| Threat Name | Behavior:Win32/BmTestOfflineUI |
| Severity | Low |
| Category | Suspicious activity |
| Detection Source | Antivirus |
| Scan Source | Behavior monitoring |
| Affected Device | Workstation-002 |
| Associated Process | powershell.exe |
| Initial Alert Status | New |
| Detection Action | Blocked |

### Practical Evidence

![Defender Security Alert Generated](../screenshots-sanitised/scenario-1/06-03b-defender-alert-generated.png)

*Figure 3 — Successful generation of a centralised
Microsoft Defender security alert.*

### Validation Outcome

The appearance of the alert confirms that
the selected endpoint behaviour detection
was successfully reported to Microsoft Defender XDR.

---

## 7. SOC Alert Investigation

The generated alert was investigated to determine:

- What triggered the detection.
- Which endpoint was affected.
- Which process performed the activity.
- Which account was associated with the event.
- Whether Defender successfully blocked it.
- Whether remediation was successful.

### Alert Overview

![Alert Investigation Overview](../screenshots-sanitised/scenario-1/06-04a-alert-overview.png)

*Figure 4 — Detailed security alert investigation
within Microsoft Defender XDR.*

---

## 8. Process Tree Analysis

The alert process tree was examined to understand
the relationship between PowerShell execution,
behaviour detection and automated remediation.

### Observed Detection Sequence

| Time | Observed Activity |
|---|---|
| 19:53:25 | PowerShell test activity executed |
| 19:53:26 | Simulated suspicious behaviour detected |
| 19:53:26 | Associated activity terminated |
| 19:53:26 | Successful remediation recorded |

The displayed timestamps indicate an approximately
one-second interval between test execution
and detection.

This represents the observed endpoint detection
interval, not total cloud alert delivery latency.

### Practical Evidence

![Alert Process Tree Investigation](../screenshots-sanitised/scenario-1/06-04b-alert-process-tree.png)

*Figure 5 — Process tree demonstrating PowerShell
execution, behaviour detection, process termination
and successful remediation.*

### Investigation Findings

| Attribute | Observed Result |
|---|---|
| Executable | powershell.exe |
| Digital Signer | Microsoft Windows |
| VirusTotal Detection Ratio | 0/46 |
| Detected Behaviour | BmTestOfflineUI |
| Detection Method | Behaviour monitoring |
| Remediation Action | Remove |
| Remediation Result | Success |

### Security Interpretation

A digitally signed and legitimate application
can still perform suspicious behaviour.

PowerShell is a legitimate Windows administrative
tool that can also be abused by malicious actors.

Therefore, SOC analysts must investigate process
behaviour and context rather than relying solely
on executable reputation.

---

## 9. Evidence and Entity Investigation

The associated alert evidence was reviewed
to identify relevant processes, accounts,
devices and remote session information.

### Practical Evidence

![Alert Evidence Investigation](../screenshots-sanitised/scenario-1/06-04c-alert-evidence.png)

*Figure 6 — Associated security entities and
investigation evidence.*

The activity occurred within a remote session.

The source of that remote session was not
independently authenticated during this exercise.

This limitation is documented to avoid
unsupported conclusions about access legitimacy.

---

## 10. Device Timeline Correlation

The endpoint timeline was reviewed to correlate
recorded device activities with the generated
security alert.

The investigation focused on:

- PowerShell process execution.
- Behaviour detection.
- Process termination.
- Remediation activity.
- Associated alert timestamps.

### Practical Evidence

![Device Timeline Correlation](../screenshots-sanitised/scenario-1/06-05-alert-timeline-correlation.png)

*Figure 7 — Correlation of the security alert
with endpoint timeline activity.*

Timeline investigation helps SOC analysts
reconstruct the sequence of events associated
with a security incident.

---

## 11. Advanced Hunting Using KQL

Advanced Hunting was used to investigate
security alert information and associated
entities through Kusto Query Language.

### Query 1 — Retrieve Security Alert Information

```kusto
AlertInfo
| where Timestamp > ago(24h)
| where Title contains "BmTestOfflineUI"
| project Timestamp,
          AlertId,
          Title,
          Severity,
          Category,
          ServiceSource,
          DetectionSource
| order by Timestamp desc
```

### Objective

Retrieve the security alert and examine
its severity, category and detection source.

### Practical Evidence

![KQL Security Alert Investigation](../screenshots-sanitised/scenario-1/06-06a-kql-endpoint-alerts.png)

*Figure 8 — Security alert retrieval using
the AlertInfo table.*

---

### Query 2 — Investigate Associated Alert Evidence

```kusto
AlertEvidence
| where Timestamp > ago(24h)
| where Title contains "BmTestOfflineUI"
| project Timestamp,
          AlertId,
          Title,
          EntityType,
          EvidenceRole,
          DeviceName,
          FileName,
          AccountName,
          ProcessCommandLine
| order by Timestamp desc
```

### Objective

Identify devices, accounts, processes
and entities associated with the detection.

### Practical Evidence

![KQL Alert Evidence Investigation](../screenshots-sanitised/scenario-1/06-06b-kql-alert-evidence.png)

*Figure 9 — Investigation of security evidence
using the AlertEvidence table.*

---

### Query 3 — Correlate Alert Information and Evidence

```kusto
AlertInfo
| where Timestamp > ago(24h)
| where Title contains "BmTestOfflineUI"
| project AlertId, AlertTime = Timestamp,
          Title, Severity, Category
| join kind=inner (
    AlertEvidence
    | where Timestamp > ago(24h)
    | project AlertId, DeviceName,
              EntityType, EvidenceRole,
              FileName, AccountName
) on AlertId
| project AlertTime, Title, Severity,
          Category, DeviceName,
          EntityType, EvidenceRole,
          FileName, AccountName
| order by AlertTime desc
```

### Objective

Combine security alert metadata with
associated investigation evidence using
the common AlertId field.

### Practical Evidence

![KQL Alert Evidence Correlation](../screenshots-sanitised/scenario-1/06-06c-kql-alert-evidence-correlation.png)

*Figure 10 — Multi-table security evidence
correlation using an inner join.*

### Technical Skills Demonstrated

- KQL filtering and projection.
- Security alert investigation.
- Entity and process analysis.
- Multi-table data correlation.
- Inner join operations.
- Evidence-based security investigation.

Completion of these queries was confirmed
by the lab operator. Exact results are
represented by the supporting screenshots.

---

## 12. Detection and Investigation Architecture

```mermaid
flowchart TD
    A[Authorised Windows Endpoint]
    A --> B[Microsoft Detection Demonstration]
    B --> C[Defender Behaviour Monitoring]
    C --> D[Detection and Process Termination]
    D --> E[Successful Remediation]
    C --> F[Microsoft Defender XDR]
    F --> G[Security Alert]
    G --> H[SOC Alert Investigation]
    H --> I[Process Tree Analysis]
    H --> J[Device Timeline]
    H --> K[Advanced Hunting]
    I --> L[Evidence Correlation]
    J --> L
    K --> L
    L --> M[Alert Classification]
    M --> N[Alert Resolution]

    style C fill:#0078D4,color:#ffffff
    style F fill:#663399,color:#ffffff
    style E fill:#166534,color:#ffffff
    style G fill:#B45309,color:#ffffff
    style K fill:#153b68,color:#ffffff
    style N fill:#166534,color:#ffffff
```

---

## 13. Alert Classification and Resolution

Following the investigation, the authorised
security demonstration was assessed as
expected security testing activity.

### Classification Decision

| Attribute | Proposed Classification |
|---|---|
| Classification | Informational, expected activity |
| Determination | Security testing |
| Containment Required | No, for the verified test |
| Final Status | Resolved |

The classification and resolution exercise
was completed by the lab operator.

### Classification Evidence

![SOC Alert Classification](../screenshots-sanitised/scenario-1/06-07a-alert-classification.png)

*Figure 11 — Classification of the authorised
security detection exercise.*

### Resolution Evidence

![Security Alert Resolution](../screenshots-sanitised/scenario-1/06-07b-alert-resolution.png)

*Figure 12 — Final alert resolution following
the SOC investigation.*

### Investigation Conclusion

The detection was associated with an authorised
Microsoft behaviour monitoring demonstration.

Microsoft Defender successfully identified
the simulated suspicious activity and
recorded successful remediation.

The authorised test did not require
additional endpoint containment.

---

## 14. Security Validation Matrix

| Validation Activity | Result |
|---|---|
| Pre-Test Alert Baseline | Verified |
| Safe Detection Demonstration | Verified |
| Cloud Alert Generation | Verified |
| Affected Device Identification | Verified |
| Process Tree Investigation | Verified |
| Behaviour Detection | Verified |
| Process Termination | Verified |
| Automated Remediation | Successful |
| Device Timeline Correlation | Operator confirmed |
| AlertInfo Investigation | Operator confirmed |
| AlertEvidence Investigation | Operator confirmed |
| KQL JOIN Correlation | Operator confirmed |
| Alert Classification | Operator confirmed |
| Alert Resolution | Operator confirmed |

---

## 15. Business Outcome

The exercise demonstrates that Contoso
Professional Services can receive and
investigate endpoint security detections
through Microsoft Defender XDR.

The selected demonstration successfully
validated:

- Centralised security alert generation.
- Endpoint behaviour monitoring.
- Process termination.
- Automated remediation.
- Structured SOC alert investigation.
- KQL-based evidence correlation.

The exercise establishes confidence in the
selected detection workflow but does not
guarantee protection against every possible
cyberattack.

---

## 16. Lessons Learned

- Successful onboarding alone does not
  prove threat detection capabilities.

- Security alerts require contextual
  investigation before classification.

- Legitimate and signed executables can
  perform suspicious activities.

- Process trees help identify relationships
  between applications and security events.

- Advanced Hunting enables analysts to
  correlate multiple security data sources.

- Automated remediation outcomes should
  be verified rather than assumed.

- Authorised security testing must be
  distinguished from genuine compromise.

---

## 17. Supporting Project Documentation

- [Pre-Onboarding Diagnostics](pre-onboarding-diagnostics.md)
- [Endpoint Onboarding Validation](onboarding-validation.md)
- [Device Health and Telemetry](device-health-and-telemetry.md)
- [Complete Scenario 1 Screenshot Evidence](../screenshots-sanitised/scenario-1/)

---

## 18. References

- [Microsoft Behaviour Monitoring Demonstration](https://learn.microsoft.com/en-us/defender-endpoint/demonstration-behavior-monitoring)
- [Microsoft Defender Alert Investigation](https://learn.microsoft.com/en-us/defender-xdr/investigate-alerts)
- [AlertInfo Schema](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-alertinfo-table)
- [AlertEvidence Schema](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-alertevidence-table)

