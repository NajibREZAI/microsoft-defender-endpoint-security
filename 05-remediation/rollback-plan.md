# Phase 7 — Endpoint Rollback and Recovery

## Business Objective

Demonstrate the ability to safely manage the endpoint security lifecycle and restore security monitoring following an authorised offboarding exercise.

## Pre-Offboarding Assessment

![Device baseline](../screenshots-sanitised/scenario-1/07-01a-pre-offboarding-device-status07-01a-pre-offboarding-device-status.png)

![Local security baseline](../screenshots-sanitised/scenario-1/07-01b-pre-offboarding-local-status.png)

## Recovery Preparation

![Offboarding configuration](../screenshots-sanitised/scenario-1/07-02a-offboarding-configuration.png)

![Recovery configuration](../screenshots-sanitised/scenario-1/07-02b-recovery-onboarding-configuration.png)

## Controlled Offboarding

![Offboarding execution](../screenshots-sanitised/scenario-1/07-03-offboarding-execution-result.png)

![Local offboarding validation](../screenshots-sanitised/scenario-1/07-04a-post-offboarding-local-validation.png)

![Defender portal status](../screenshots-sanitised/scenario-1/07-04b-post-offboarding-portal-status.png)

## Endpoint Recovery

![Re-onboarding execution](../screenshots-sanitised/scenario-1/07-05-reonboarding-execution-result.png)

![Local recovery validation](../screenshots-sanitised/scenario-1/07-06a-local-recovery-validation.png)

![Cloud recovery validation](../screenshots-sanitised/scenario-1/07-06b-defender-recovery-validation.png)

![Fresh telemetry test](../screenshots-sanitised/scenario-1/07-06c-recovery-telemetry-test.png)

[View All Supporting Evidence](../screenshots-sanitised/scenario-1/)
## Post-Recovery Telemetry Validation

Following endpoint re-onboarding, Microsoft Defender for Endpoint was validated using Advanced Hunting.

Two KQL queries were performed:

- `DeviceProcessEvents` — confirmed that fresh process activity was received from the recovered endpoint.
- `DeviceInfo` — verified endpoint onboarding status, sensor health and device classification tags.
  

### Recovery Evidence

**Endpoint Telemetry Validation**

![Telemetry Validation](../screenshots-sanitised/scenario-1/07-06d-kql-recovery-telemetry-validation.png)

**Endpoint Health Validation**

![Device Health](../screenshots-sanitised/scenario-1/07-06e-kql-device-recovery-status.png)

### Outcome

The recovery exercise demonstrated that endpoint security monitoring could be restored and independently validated using local security checks, cloud-based monitoring and KQL queries.
