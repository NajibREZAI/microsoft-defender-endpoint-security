# Phase 13 — Final Endpoint Security Validation and Remediation

## Executive Summary

This phase evaluates the security posture of Workstation-002 following the implementation of layered endpoint security controls.

The objective is to assess improvements, verify security configurations and identify residual risks requiring further attention.

## 1. Remaining Security Recommendations

Microsoft Defender Vulnerability Management was reviewed to identify and prioritise outstanding endpoint security weaknesses.

![Remaining Security Recommendations](../screenshots-sanitised/scenario-2/13-01-remaining-security-recommendations.png)

## 2. Vulnerability Remediation

### Microsoft Edge

The browser version and available security updates were assessed to address previously identified software vulnerabilities.

![Microsoft Edge Security Update](../screenshots-sanitised/scenario-2/13-02-microsoft-edge-remediation.png)

### Windows Security Updates

Windows Update was reviewed to identify available operating system security updates.

![Windows Security Updates](../screenshots-sanitised/scenario-2/13-03-windows-security-update-status.png)

## 3. Final Security Configuration Validation

### Antivirus and Firewall

![Final Antivirus and Firewall Validation](../screenshots-sanitised/scenario-2/13-04-final-antivirus-and-firewall-validation.png)

### Advanced Endpoint Protection

![Final Advanced Protection Validation](../screenshots-sanitised/scenario-2/13-05-final-advanced-protection-validation.png)

## 4. Security Control Comparison

| Security Control | Original Baseline | Target Configuration |
|---|---|---|
| Windows Firewall | Disabled | Enabled |
| Network Protection | Disabled | Block mode |
| PUA Protection | Audit mode | Block mode |
| ASR Rules | No configured entries returned | Three selected rules in block mode |
| Cloud Protection | Enabled | Retained |
| Tamper Protection | Enabled | Retained |
| Defender Antivirus | Active | Retained |

## 5. Final Endpoint Security Posture

![Final Endpoint Security Posture](../screenshots-sanitised/scenario-2/13-06-final-endpoint-security-posture.png)

![Final Security Recommendations](../screenshots-sanitised/scenario-2/13-07-final-security-recommendations.png)

![Final Vulnerability Assessment](../screenshots-sanitised/scenario-2/13-08-final-vulnerability-assessment.png)

## 6. Measurable Security Outcomes

The original endpoint security assessment was
compared with the final assessment following
the implementation of layered security controls.

| Security Metric | Baseline | Final | Reduction |
|---|---:|---:|---:|
| Active security recommendations | 66 | 60 | 9.1% |
| Total reported vulnerabilities | 246 | 24 | 90.2% |
| Critical vulnerabilities | 52 | 0 | 100% |
| High vulnerabilities | 137 | 14 | 89.8% |
| Medium vulnerabilities | 52 | 6 | 88.5% |
| Low vulnerabilities | 5 | 4 | 20% |

The final assessment reported 222 fewer
vulnerabilities than the original baseline.

### Final Vulnerability Assessment

![Final Vulnerability Assessment](../screenshots-sanitised/scenario-2/13-08-final-vulnerability-assessment.png)

### KQL-Based Vulnerability Validation

![KQL Investigation](../screenshots-sanitised/scenario-2/13-09-kql-vulnerability-investigation.png)

These figures represent observed assessment
results within the simulated environment.

## 7. Security Operations Investigation

KQL Advanced Hunting was used to identify software vulnerabilities and support risk-based remediation priorities.

![KQL Vulnerability Investigation](../screenshots-sanitised/scenario-2/13-09-kql-vulnerability-investigation.png)

## 8. Residual Risk and Remediation Register

Although the endpoint security posture improved,
several risks require ongoing attention.

| Remaining Risk | Recommended Action | Status |
|---|---|---|
| OpenSSL vulnerabilities | Update affected applications and reassess | Outstanding |
| Internet-facing endpoint | Review remaining external exposure | Ongoing |
| 60 active security recommendations | Prioritise and assign remediation actions | Ongoing |
| Medium exposure level | Continue endpoint hardening and monitoring | Ongoing |

No critical vulnerabilities were reported in
the final assessment. However, continuous
monitoring and vulnerability management remain
necessary at this stage. 

![Remaining Security Recommendations](../screenshots-sanitised/scenario-2/13-07-final-security-recommendations.png)

## 9. Business Value

The project demonstrates a structured approach to endpoint security hardening, vulnerability management and evidence-based security assurance.

Remaining risks are documented rather than assumed to be eliminated.

## 10. Technical Skills Demonstrated

- Microsoft Defender for Endpoint
- Defender Vulnerability Management
- Security posture assessment
- Risk-based vulnerability remediation
- PowerShell security validation
- KQL Advanced Hunting
- Technical reporting

## Previous Implementation Evidence

- [Original Security Baseline](endpoint-security-baseline.md)
- [Azure Firewall Remediation](../05-remediation/azure-network-firewall-remediation.md)
- [Antivirus Protection](../03-implementation/antivirus-protection.md)
- [Advanced Threat Prevention](../03-implementation/cloud-network-pua-protection.md)
- [Attack Surface Reduction](../03-implementation/attack-surface-reduction.md)
- [Tamper Protection and EDR](../03-implementation/tamper-protection-and-edr.md)
- [All Scenario 2 Screenshots](../screenshots-sanitised/scenario-2/)
