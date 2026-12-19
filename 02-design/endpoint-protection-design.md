# Scenario 2 — Endpoint Protection Architecture

**Author:** Najib Rezai
**Organisation:** Contoso Professional Services (Simulated)
**Endpoint:** Workstation-002

## Design Objective

Implement a layered endpoint security architecture that
prevents malicious activity, reduces security weaknesses
and maintains centralised security visibility.

## Proposed Security Controls

| Security Layer | Technology | Purpose |
|---|---|---|
| Malware prevention | Microsoft Defender Antivirus | Detect and prevent malware |
| Cloud intelligence | Cloud-delivered protection | Respond to emerging threats |
| Network security | Network protection | Prevent access to malicious destinations |
| Application protection | PUA protection | Block potentially unwanted software |
| Attack prevention | Attack Surface Reduction | Restrict dangerous application behaviours |
| Configuration protection | Tamper protection | Protect critical security settings |
| Threat monitoring | Defender for Endpoint EDR | Detect and investigate threats |
| Vulnerability management | Defender Vulnerability Management | Identify and prioritise security weaknesses |

## Proposed Endpoint Security Architecture

```mermaid
flowchart TD
    A[Windows 11 Endpoint] --> B[Microsoft Defender Antivirus]
    A --> C[Cloud and Network Protection]
    A --> D[Attack Surface Reduction]
    A --> E[Tamper Protection]
    A --> F[EDR Sensor]

    B --> G[Preventive Security]
    C --> G
    D --> G
    E --> G

    F --> H[Microsoft Defender XDR]
    H --> I[SOC Monitoring]
    H --> J[Vulnerability Management]
    J --> K[Security Remediation]
    K --> L[Validation and Continuous Improvement]

    style A fill:#0078D4,color:#fff
    style G fill:#166534,color:#fff
    style H fill:#663399,color:#fff
    style L fill:#166534,color:#fff
```

## Implementation Approach

1. Assess the existing security configuration.
2. Identify and prioritise security weaknesses.
3. Implement appropriate preventive controls.
4. Perform authorised security validation.
5. Compare results against the original baseline.
6. Document evidence and remaining risks.

The architecture represents the proposed target state.
Individual controls will be validated during implementation.

## Supporting Evidence

[Security Baseline Assessment](../04-validation/endpoint-security-baseline.md)

[Scenario 2 Practical Screenshots](../screenshots-sanitised/scenario-2/)
