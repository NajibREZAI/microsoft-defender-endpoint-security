# Phase 5 — Device Classification and Telemetry

**Author:** Najib Rezai
**Organisation:** Contoso Professional Services
**Scenario:** Enterprise Endpoint Onboarding
**Device:** Workstation-002

---

## 1. Business Objective

Establish centralised endpoint visibility and
validate that the endpoint is correctly classified,
operational and reporting security telemetry.

## 2. Device Classification

| Attribute | Verified Result |
|---|---|
| Device | Workstation-002 |
| Operating System | Windows 11 |
| Device Tag | MDE-PILOT-SOC |
| Business Criticality | Medium |
| Onboarding Status | Onboarded |
| Sensor Health | Active |
| Defender Antivirus Mode | Active |
| Domain | Workgroup |

## 3. Endpoint Security Assessment

| Attribute | Observed Result |
|---|---|
| Risk Level | No Known Risk |
| Exposure Level | High |
| Active Security Recommendations | 64 |
| Discovered Vulnerabilities | 2,381 |
| Critical Vulnerability Entries | 59 |
| High Vulnerability Entries | 1,658 |
| Medium Vulnerability Entries | 653 |
| Low Vulnerability Entries | 11 |
| Internet Facing | Yes |

These values represent the observed assessment
at the time of validation.

IMPORTANT: The high exposure level will be investigated
during Scenario 2.

An active sensor and no known risk do not
guarantee that an endpoint is secure.

## 4. Authentication Investigation

The device overview initially displayed
zero logged-on users.

Advanced Hunting was used to investigate
endpoint authentication activity directly.

The DeviceLogonEvents query successfully
retrieved 75 authentication-related events.

Observed activity included:

- Successful remote interactive logon.
- Windows system-generated accounts.
- Authentication attempts.
- Activity associated with the local lab account.

The presence of authentication events does not
independently establish unauthorised access.

Remote login source validation remains outstanding.

## 5. Identity Considerations

Daniel Silva represents the fictional employee
provisioned for the enterprise scenario.

The actual Windows endpoint uses an authorised
local lab account.

The cloud employee identity and local endpoint
account are documented separately.

## 6. Endpoint Timeline Investigation

The device timeline was reviewed to investigate
recorded endpoint security activities.

A harmless Notepad exercise was performed to
validate endpoint process telemetry.

The exercise did not involve real malware,
malicious payloads or production systems.


## 7. Advanced Hunting

The following KQL tables were used or selected
for endpoint investigation:

- DeviceInfo
- DeviceProcessEvents
- DeviceLogonEvents

### Validation Matrix

| Validation | Result |
|---|---|
| Device onboarding | Verified |
| Sensor health | Verified |
| Device tagging | Verified |
| Business criticality | Verified |
| Authentication telemetry | 75 events retrieved |
| Device timeline | Operator confirmed |
| Notepad telemetry exercise | Operator confirmed |
| DeviceInfo query | Record actual result |
| General process query | Record actual result |

## 8. Outstanding Security Findings

- High endpoint exposure.
- Internet-facing endpoint classification.
- Previously identified SmartScreen issue.
- Previously identified streamlined connectivity issue.
- Unknown or unreported antivirus scan status.
- Remote logon source validation.

These findings require further assessment.

## 9. Supporting Evidence

[View Scenario 1 Evidence](../screenshots-sanitised/scenario-1/)

## 10. Business Outcome

The endpoint is successfully onboarded and
visible within Microsoft Defender XDR.

The security operations team can retrieve
endpoint authentication telemetry and review
device security information.

This establishes a foundation for controlled
threat detection testing, security investigation
and endpoint protection improvement.

---

All activities were performed within an
authorised lab environment for educational and demonstration purposes. 
