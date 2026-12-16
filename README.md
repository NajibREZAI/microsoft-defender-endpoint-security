# Microsoft Defender for Endpoint — Enterprise Security

### Endpoint Onboarding, Protection and Threat Detection

**Author:** Najib Rezai

![Microsoft](https://img.shields.io/badge/Microsoft-Defender_for_Endpoint-0078D4?style=for-the-badge)
![Windows](https://img.shields.io/badge/Platform-Windows_11-0078D4?style=for-the-badge)
![EDR](https://img.shields.io/badge/Security-EDR-663399?style=for-the-badge)
![ASR](https://img.shields.io/badge/Security-ASR-2E8B57?style=for-the-badge)
![Project](https://img.shields.io/badge/Project-In_Progress-orange?style=for-the-badge)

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
| Device | WIN11-SOC-01 |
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
| 07 | Offboarding and Rollback | In Progress |
| 08 | Endpoint Security Baseline | In Progress |
| 09 | Antivirus Protection | Planned |
| 10 | Cloud, Network and PUA Protection | Planned |
| 11 | Attack Surface Reduction | Planned |
| 12 | Tamper Protection and EDR | Planned |
| 13 | Validation and Remediation | Planned |
| 14 | Portfolio Completion | Planned |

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


## Project Disclaimer

This project is developed by Najib Rezai for
professional development, educational purposes
and practical cybersecurity portfolio demonstration.

All implementation and testing activities are
restricted to authorised lab environments.

Only sanitised evidence and verified outcomes
will be published. No production deployment
or unverified security outcome is claimed.



Cybersecurity Engineer| Security Operations | Endpoint Security |
Identity Security | Cloud Security

[View My GitHub Portfolio](https://github.com/NajibREZAI)
