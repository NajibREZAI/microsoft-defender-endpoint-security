# Enterprise Endpoint Pilot Design

**Author:** Najib Rezai
**Organisation:** Contoso Professional Services

## 1. Pilot Configuration

| Attribute | Configuration |
|---|---|
| Pilot Name | MDE-Windows-Pilot |
| Employee | Daniel Silva |
| Device | Workstation-002 |
| Operating System | Windows 11 Pro |
| Deployment Scope | One authorised VM |
| Deployment Method | Local Script |
| Connectivity | Standard |
| Proposed Device Tag | MDE-PILOT-SOC |
| Proposed Device Value | Normal |
| Protection Platform | Defender for Endpoint |

## 2. Proposed Architecture

```mermaid
flowchart TD
    A["Daniel Silva"]
    A --> B["Windows 11 Lab Endpoint"]
    B --> C["Microsoft Defender Antivirus"]
    B --> D["Defender for Endpoint Sensor"]
    D --> E["Microsoft Defender XDR"]
    E --> F["Device Inventory"]
    E --> G["Alerts and Incidents"]
    E --> H["Security Recommendations"]
    G --> I["SOC Investigation"]
    H --> J["Security Remediation"]

    style B fill:#0078D4,color:#ffffff
    style E fill:#663399,color:#ffffff
    style I fill:#153b68,color:#ffffff
    style J fill:#166534,color:#ffffff
```

## 3. Design Decisions

### Single-Device Pilot

A controlled pilot limits operational disruption
and allows security controls to be validated
before a wider deployment.

### Local Script Deployment

The local script method was selected because
the pilot contains one authorised endpoint.

Microsoft Intune would be considered for
a larger enterprise deployment.

### Standard Connectivity

The MDE Client Analyzer identified an EDR
Sense compatibility issue with streamlined
connectivity.

Standard connectivity was therefore selected
as the proposed alternative.

### Device Naming

The existing lab hostname, Workstation-002,
will be retained to avoid unnecessary changes
to the lab infrastructure.

## 4. Success Criteria

- Successful onboarding script execution.
- Local onboarding state confirmed.
- Defender sensor service operational.
- Endpoint visible in Defender inventory.
- Recent endpoint telemetry available.
- Safe detection test successfully correlated.

## 5. Rollback Strategy

The supported Microsoft Defender offboarding
procedure will be used if authorised rollback
is required.

## 6. Known Limitations

The pre-onboarding assessment identified
an unresolved SmartScreen connectivity error
and streamlined connectivity warning.

These findings require further investigation.

## 7. Supporting Documentation

[Pre-Onboarding Diagnostics](../04-validation/pre-onboarding-diagnostics.md)
