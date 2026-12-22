# Microsoft Defender for Endpoint — Enterprise Security

### Endpoint Onboarding, Protection and Threat Detection

**Author:** Najib Rezai

![Microsoft](https://img.shields.io/badge/Microsoft-Defender_for_Endpoint-0078D4?style=for-the-badge)
![Windows](https://img.shields.io/badge/Platform-Windows_11-0078D4?style=for-the-badge)
![EDR](https://img.shields.io/badge/Security-EDR-663399?style=for-the-badge)
![ASR](https://img.shields.io/badge/Security-ASR-2E8B57?style=for-the-badge)
![Project](https://img.shields.io/badge/Project-Completed-success?style=for-the-badge)

---

## Executive Summary

This project focuses on the practical implementation
of enterprise endpoint security using Microsoft
Defender for Endpoint.

It addresses endpoint onboarding, device monitoring,
antivirus protection, attack surface reduction,
threat detection, security validation and remediation
within an authorised simulated enterprise environment.

The objective is to demonstrate how an organisation
can protect its devices while maintaining operational
visibility and business continuity.

## Project Achievements

This project demonstrates the end-to-end
implementation, investigation and validation
of enterprise endpoint security.

| Measurable Outcome | Result |
|---|---|
| Project phases completed | 14 |
| Practical evidence screenshots | 114 |
| Reported vulnerabilities | 246 reduced to 24 |
| Reported vulnerability reduction | 90.2% |
| Reported critical vulnerabilities | 52 reduced to 0 |
| Controlled threat detection test | Successful |
| Endpoint recovery and telemetry validation | Completed |

### Practical Security Evidence

![Microsoft Defender Threat Detection](screenshots-sanitised/scenario-1/06-03b-defender-alert-generated.png)

*Controlled endpoint threat detection and
Microsoft Defender XDR investigation.*

![Final Security Assessment](screenshots-sanitised/scenario-2/13-08-final-vulnerability-assessment.png)

*Final vulnerability assessment following
endpoint hardening.*

### Explore the Project

I invite cybersecurity professionals and
prospective employers to explore the documented
implementation, security investigations and
supporting practical evidence.

- [Scenario 1 — Practical Evidence](screenshots-sanitised/scenario-1/)
- [Scenario 2 — Practical Evidence](screenshots-sanitised/scenario-2/)
- [Final Security Assessment](04-validation/final-endpoint-security-validation.md)
- [Lessons Learned](06-lessons-learned/lessons-learned.md)

## Business Scenario

Contoso Professional Services requires a secure
Windows 11 endpoint for Daniel Silva, a Cybersecurity
Analyst within the Security Operations team.

Before the employee begins work, the device must
be onboarded, monitored and protected against
common cybersecurity threats.

| Business Requirement | Details |
|---|---|
| Organisation | Contoso Professional Services |
| Employee | Daniel Silva |
| Department | Security Operations |
| Device | Workstation-002 |
| Operating System | Windows 11 |
| Pilot | MDE-Windows-Pilot |
| Device Tag | MDE-PILOT-SOC |

## Project Objectives

- Establish a controlled endpoint security pilot.
- Onboard an authorised Windows endpoint.
- Validate endpoint sensor health and telemetry.
- Configure layered endpoint protection.
- Reduce exposure to ransomware and credential theft.
- Implement appropriate attack surface reduction rules.
- Perform authorised benign security tests.
- Investigate alerts and endpoint activity.
- Prioritise security recommendations.
- Document practical evidence and limitations.

## Proposed Security Architecture

```mermaid
flowchart TD
    A["Windows 11 Pilot Device"]
    A --> B["Microsoft Defender Antivirus"]
    A --> C["Defender for Endpoint Sensor"]

    D["Endpoint Security Policies"] --> A

    D --> E["Attack Surface Reduction"]
    D --> F["Network and Cloud Protection"]
    D --> G["Tamper Protection"]

    B --> H["Endpoint Protection"]
    E --> H
    F --> H
    G --> H

    C --> I["Microsoft Defender XDR"]
    H -->|"Supported Telemetry"| I

    I --> J["Device Inventory"]
    I --> K["Alerts and Incidents"]
    I --> L["Security Recommendations"]

    J --> M["SOC Investigation"]
    K --> M
    L --> N["Security Remediation"]

    style A fill:#0078D4,color:#ffffff
    style I fill:#663399,color:#ffffff
    style M fill:#153b68,color:#ffffff
    style N fill:#166534,color:#ffffff
```

The diagram represents the proposed target
architecture for the practical lab.

## Project Scenarios

### Scenario 1 — Endpoint Onboarding

- Tenant and licensing prerequisites.
- Endpoint pilot design.
- Advanced feature assessment.
- Windows endpoint onboarding.
- Device inventory and sensor health.
- Safe detection testing.
- Offboarding and rollback.

### Scenario 2 — Endpoint Protection

- Pre-change security baseline.
- Microsoft Defender Antivirus.
- Cloud and network protection.
- Potentially unwanted application protection.
- Attack surface reduction rules.
- Tamper protection.
- EDR in block mode assessment.
- Security recommendations.
- Practical security validation.

## Project Roadmap

| Phase | Activity | Status |
|---|---|---|
| 01 | Lab Preparation and Licensing | Completed |
| 02 | Endpoint Pilot Design | Completed |
| 03 | Advanced Features | Completed |
| 04 | Windows Endpoint Onboarding | Completed |
| 05 | Device Health and Telemetry | Completed |
| 06 | Safe Detection Testing | Completed |
| 07 | Offboarding and Rollback | Completed |
| 08 | Endpoint Security Baseline | Completed |
| 09 | Antivirus Protection | Completed  |
| 10 | Cloud, Network and PUA Protection | Completed  |
| 11 | Attack Surface Reduction | Completed  |
| 12 | Tamper Protection and EDR | Completed |
| 13 | Validation and Remediation | Completed  |
| 14 | Portfolio Completion | Completed |

## Supporting Cybersecurity Projects

This project complements my previous work in
identity security and enterprise cybersecurity architecture.

- [Microsoft Entra Identity Security](https://github.com/NajibREZAI/microsoft-entra-identity-security)
- [Enterprise Security Architecture](https://github.com/NajibREZAI/enterprise-security-architecture)
- [Previous Practical Security Evidence](https://github.com/NajibREZAI/microsoft-entra-identity-security/tree/main/screenshots-sanitised)

## Practical Achievement — Threat Detection and Response

Successfully validated Microsoft Defender for
Endpoint behaviour detection through an
authorised Microsoft security demonstration.

| Security Metric | Observed Result |
|---|---|
| Pre-Test Active Alerts | 0 |
| Generated Test Alerts | 1 |
| Observed Detection Interval | Approximately 1 second |
| Threat Detection | Successful |
| Process Termination | Successful |
| Automated Remediation | Successful |

### Demonstrated Technical Skills

- Endpoint threat detection and response
- Microsoft Defender XDR investigation
- SOC alert triage
- Process tree analysis
- Device timeline investigation
- Advanced Hunting with KQL
- Multi-table security evidence correlation
- Alert classification and resolution

[View Full SOC Investigation](04-validation/detection-test.md)


## Scenario 1 — Practical Implementation and Evidence

This scenario demonstrates the deployment, monitoring, investigation and recovery of a Windows 11 endpoint using Microsoft Defender for Endpoint in an authorised simulated enterprise environment.

### Implementation Portfolio

| Implementation Area | Demonstrated Skills | Technical Evidence |
|---|---|---|
| Endpoint readiness | Licensing, connectivity and troubleshooting | [View assessment](04-validation/pre-onboarding-diagnostics.md) |
| Endpoint onboarding | Defender deployment and sensor verification | [View validation](04-validation/onboarding-validation.md) |
| Endpoint monitoring | Device classification, authentication and process telemetry | [View investigation](04-validation/device-health-and-telemetry.md) |
| Threat detection | SOC alert triage, process analysis and KQL | [View investigation](04-validation/detection-test.md) |
| Endpoint recovery | Controlled offboarding, re-onboarding and recovery validation | [View recovery](05-remediation/rollback-plan.md) |

### Practical Evidence Repository

The implementation is supported by sanitised screenshots documenting configuration, security testing, investigation and validation activities.

[Explore Scenario 1 Implementation Screenshots](screenshots-sanitised/scenario-1/)

### Technologies Demonstrated

- Microsoft Defender for Endpoint
- Microsoft Defender XDR
- Microsoft Entra ID
- Windows 11
- PowerShell
- Kusto Query Language (KQL)
- Endpoint Detection and Response (EDR)
- Security Operations and Incident Investigation

 
## Scenario 2 — Endpoint Protection and Hardening

Building upon the endpoint onboarding and threat detection
capabilities established in Scenario 1, this scenario focuses
on reducing security weaknesses and implementing preventive
endpoint security controls.

### Implementation Portfolio

| Implementation Area | Objective | Status |
|---|---|---|
| Security baseline | Assess existing security controls | Completed |
| Antivirus protection | Strengthen malware prevention | Completed |
| Cloud and network protection | Prevent emerging and web-based threats | Completed |
| Attack Surface Reduction | Reduce dangerous application behaviours | Completed |
| Tamper protection and EDR | Protect security controls and maintain visibility | Completed |
| Security remediation | Reduce identified security weaknesses | Completed |

### Architecture and Practical Evidence

- [Business Requirements](01-requirements/business-requirements.md)
- [Endpoint Protection Architecture](02-design/endpoint-protection-design.md)
- [Security Baseline Assessment](04-validation/endpoint-security-baseline.md)
- [Explore Practical Implementation Screenshots](screenshots-sanitised/scenario-2/)
- [Azure Network Security and Firewall Remediation](05-remediation/azure-network-firewall-remediation.md)
- [Microsoft Defender Antivirus Protection](03-implementation/antivirus-protection.md)
- [Advanced Endpoint Threat Prevention — Cloud, Network and PUA Protection](03-implementation/cloud-network-pua-protection.md)
- [Attack Surface Reduction — Implementation and Security Validation](03-implementation/attack-surface-reduction.md)
- [Tamper Protection and EDR Security Assessment](03-implementation/tamper-protection-and-edr.md)
- [Final Endpoint Security Validation and Remediation — Before and After Results](04-validation/final-endpoint-security-validation.md)

### Initial Security Assessment

Microsoft Defender identified 66 active security
recommendations during the baseline assessment.

Priority findings included unnecessary internet exposure,
browser security weaknesses and PUA protection configuration.

These findings will inform the subsequent endpoint
hardening and remediation activities.

![Endpoint Security Assessment](screenshots-sanitised/scenario-2/08-06-security-recommendations-baseline.png)


### Practical Implementation — Advanced Threat Prevention

Strengthened the security posture of a Windows 11 endpoint hosted in Microsoft Azure by implementing additional Microsoft Defender protection capabilities.

| Security Control | Before | After |
|---|---|---|
| Network Protection | Disabled | Block Mode |
| PUA Protection | Audit Mode | Block Mode |
| Cloud Protection | Enabled | Retained |
| Block at First Sight | Enabled | Retained |

The implementation incorporates PowerShell security administration, controlled security testing, Windows security event analysis and KQL-based threat hunting.

![Advanced Endpoint Protection](screenshots-sanitised/scenario-2/10-03-network-protection-block-mode.png)

**[Explore Full Technical Implementation and Practical Evidence](03-implementation/cloud-network-pua-protection.md)**

## Project Conclusion

This project strengthened my practical understanding
of enterprise endpoint security, from initial device
onboarding through threat detection, security hardening,
remediation and final validation.

The final assessment reported a reduction in
vulnerabilities from 246 to 24 within the simulated
environment. Remaining security risks were documented
for ongoing remediation.

Please review the following evidence:

- [Final Security Assessment](04-validation/final-endpoint-security-validation.md)
- [Scenario 1 Practical Evidence](screenshots-sanitised/scenario-1/)
- [Scenario 2 Practical Evidence](screenshots-sanitised/scenario-2/)
- [Lessons Learned](06-lessons-learned/lessons-learned.md)

## Project Disclaimer

This project is developed by Najib Rezai for
professional development, educational purposes
and practical cybersecurity portfolio demonstration.

Cybersecurity Engineer| Security Operations | Endpoint Security |
Identity Security | Cloud Security

[View My GitHub Portfolio](https://github.com/NajibREZAI)
