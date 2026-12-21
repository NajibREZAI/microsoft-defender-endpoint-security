# Phase 12 — Tamper Protection and Endpoint Detection and Response

## Business Requirement

Contoso Professional Services requires protection against unauthorised changes to endpoint security controls while maintaining continuous threat detection and response capabilities.

## 1. Tamper Protection Assessment

Tamper Protection was assessed to determine whether critical Microsoft Defender security settings were protected against unauthorised modification.

### PowerShell Validation

![Tamper Protection Validation](../screenshots-sanitised/scenario-2/12-01-tamper-protection-powershell-validation.png)

### Windows Security Validation

![Windows Security Tamper Protection](../screenshots-sanitised/scenario-2/12-02-windows-tamper-protection.png)

### Tenant-Level Configuration

![Tenant Tamper Protection](../screenshots-sanitised/scenario-2/12-03-tenant-tamper-protection.png)

**Business value:** Helps prevent attackers and unauthorised applications from weakening critical endpoint security controls.

## 2. EDR in Block Mode Assessment

The organisation-level EDR in block mode configuration was reviewed alongside the existing endpoint antivirus configuration.

Microsoft Defender Antivirus was intended to remain in active mode to maintain existing preventive security capabilities.

![EDR Block Mode Assessment](../screenshots-sanitised/scenario-2/12-04-edr-block-mode-assessment.png)

**Business value:** Supports additional detection and remediation capabilities, particularly in environments using third-party antivirus solutions.

## 3. Security Event Investigation

Windows Defender operational logs were reviewed for Event ID 5013, which identifies security setting changes prevented by Tamper Protection.

![Tamper Protection Event Investigation](../screenshots-sanitised/scenario-2/12-05-tamper-protection-event-investigation.png)

## 4. Advanced Hunting

KQL was used to investigate potential endpoint security tampering attempts in Microsoft Defender XDR.

![KQL Tampering Investigation](../screenshots-sanitised/scenario-2/12-06-kql-tampering-attempt-investigation.png)

The investigation supports identification of suspicious processes, associated accounts and attempted security configuration changes.

## 5. Remediation History

Microsoft Defender Action Center was reviewed to assess available endpoint remediation activity.

![Endpoint Remediation History](../screenshots-sanitised/scenario-2/12-07-endpoint-remediation-history.png)

## 6. Technical Skills Demonstrated

- Microsoft Defender for Endpoint administration
- Tamper Protection assessment
- Endpoint Detection and Response
- PowerShell security validation
- Windows security event investigation
- KQL Advanced Hunting
- SOC remediation review

## 7. Validation and Limitations

Security configuration, recorded telemetry and historical remediation activity were reviewed separately.

Antivirus protection was not deliberately disabled, and no harmful tampering activity was performed.

Configuration assessment does not independently establish successful EDR block-mode enforcement.

## 8. Lessons Learned

Security tools must also be protected against interference.

Tamper Protection and EDR provide complementary capabilities that help organisations maintain effective endpoint protection and respond to suspicious activity.

## Supporting Evidence

- [Attack Surface Reduction](attack-surface-reduction.md)
- [Advanced Endpoint Threat Prevention](cloud-network-pua-protection.md)
- [Previous Threat Detection Investigation](../04-validation/detection-test.md)
- [All Scenario 2 Practical Evidence](../screenshots-sanitised/scenario-2/)

---
