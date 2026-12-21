# Phase 11 — Attack Surface Reduction (ASR)

## Business Requirement

Contoso Professional Services requires additional endpoint security controls to reduce exposure to credential theft, malicious persistence and exploitation of vulnerable Windows drivers.

## Objective

Implement selected Microsoft Defender Attack Surface Reduction rules on Workstation-002 while maintaining operational compatibility.

## 1. Pre-Implementation Assessment

The previous endpoint security assessment returned no configured ASR rule entries.

![Existing ASR Configuration](../screenshots-sanitised/scenario-2/11-01-asr-pre-implementation-assessment.png)

## 2. Selected Security Controls

| Security Control | Business Purpose |
|---|---|
| Vulnerable driver protection | Prevent abuse of vulnerable signed drivers |
| Credential theft protection | Protect Windows authentication credentials |
| WMI persistence protection | Reduce opportunities for persistent malicious access |

## 3. Audit Mode Implementation

The selected rules were prepared for audit-mode deployment before enforcement.

![ASR Audit Mode](../screenshots-sanitised/scenario-2/11-02-asr-audit-mode.png)

### Audit Event Investigation

Windows security logs were reviewed for ASR-related audit activity.

![ASR Audit Events](../screenshots-sanitised/scenario-2/11-03-asr-audit-event-review.png)

## 4. Block Mode Implementation

The target configuration for the three selected rules was block mode.

![ASR Block Mode](../screenshots-sanitised/scenario-2/11-04-asr-block-mode.png)

## 5. Security Configuration Validation

The Microsoft Defender XDR portal and local Windows security logs were used to assess the reported security configuration.

![Microsoft Defender ASR Configuration](../screenshots-sanitised/scenario-2/11-05-asr-defender-configuration.png)

![ASR Configuration Events](../screenshots-sanitised/scenario-2/11-06-asr-configuration-event-validation.png)

## 6. SOC Investigation

KQL Advanced Hunting was used to investigate ASR-related telemetry.

![ASR Threat Hunting](../screenshots-sanitised/scenario-2/11-07-asr-kql-investigation.png)

![ASR Event Summary](../screenshots-sanitised/scenario-2/11-08-asr-kql-event-summary.png)

## 7. Security Improvement

| Security Control | Previous State | Target State |
|---|---|---|
| Vulnerable driver protection | Not configured | Block mode |
| Credential theft protection | Not configured | Block mode |
| WMI persistence protection | Not configured | Block mode |

### Validation and Limitations

Configuration results and observed security events are documented separately from attack prevention outcomes.

Actual credential theft, driver exploitation and malicious persistence were not attempted.

## 8. Business Value

Attack Surface Reduction provides additional preventive security controls that complement antivirus, firewall and network protection.

These controls help reduce opportunities for attackers to compromise employee workstations.

## 9. Technical Skills Demonstrated

- Microsoft Defender for Endpoint
- Attack Surface Reduction
- PowerShell security administration
- Audit and block mode deployment
- Windows security event analysis
- KQL Advanced Hunting
- Risk-based security implementation

## 10. Lessons Learned

Preventing dangerous system behaviour is just as important as detecting malicious files.

Security controls should be introduced carefully, assessed for operational compatibility and supported by practical validation evidence.

## Supporting Evidence

- [Previous Security Baseline](../04-validation/endpoint-security-baseline.md)
- [Advanced Threat Prevention](cloud-network-pua-protection.md)
- [All Scenario 2 Practical Evidence](../screenshots-sanitised/scenario-2/)
