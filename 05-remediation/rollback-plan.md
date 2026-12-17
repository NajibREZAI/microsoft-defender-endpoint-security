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
