# Phase 10 — Advanced Endpoint Threat Prevention

| Project Information | Details |
|---|---|
| Implemented by | Najib Rezai |
| Organisation | Contoso Professional Services (Simulated) |
| Endpoint | Workstation-002 |
| Infrastructure | Microsoft Azure |
| Operating System | Windows 11 |
| Security Platform | Microsoft Defender for Endpoint |
| Scenario | Endpoint Protection and Hardening |

## 1. Business Requirement

The organisation requires proactive endpoint security to protect employees against phishing websites, emerging malware and potentially unwanted software.

The objective is to prevent security threats before they compromise business systems while maintaining visibility for the Security Operations Centre (SOC).

## 2. Identified Security Weaknesses

The previous endpoint security assessment identified two opportunities for improvement:

- Network Protection was disabled.
- Potentially Unwanted Application (PUA) protection was configured in audit mode rather than block mode.

![Previous Security Baseline](../screenshots-sanitised/scenario-2/08-02-advanced-protection-baseline.png)

[View Complete Security Baseline Assessment](../04-validation/endpoint-security-baseline.md)

## 3. Cloud-Delivered Protection

Cloud-delivered protection uses Microsoft's cloud-based threat intelligence to help identify emerging and previously unknown threats.

The following configurations were selected for verification:

- Cloud-delivered protection
- Automatic safe sample submission
- Block at First Sight

### Configuration Evidence

![Cloud Protection Configuration](../screenshots-sanitised/scenario-2/10-01-cloud-protection-baseline.png)

### Cloud Connectivity Validation

Microsoft Defender cloud connectivity was tested using the built-in antivirus diagnostic utility.

**Observed result:

![Cloud Connectivity Validation](../screenshots-sanitised/scenario-2/10-02-cloud-connectivity-validation.png)

**Business value:** Supports rapid identification of emerging security threats.

## 4. Network Protection

Network Protection helps prevent users and applications from accessing known dangerous websites and network destinations.

The remediation objective was to move Network Protection from disabled to block mode.

### Configuration

```powershell
Set-MpPreference -EnableNetworkProtection Enabled
```

### Configuration Evidence

![Network Protection Block Mode](../screenshots-sanitised/scenario-2/10-03-network-protection-block-mode.png)

### Controlled Security Testing

A Microsoft-provided test destination was selected to validate Network Protection enforcement without interacting with genuine malicious infrastructure.

**Observed result:** Pending confirmation.

![Network Protection Test](../screenshots-sanitised/scenario-2/10-05-network-protection-test.png)

### Windows Security Event Investigation

Event ID 1126 was selected to investigate Network Protection blocking activity.

![Network Protection Event](../screenshots-sanitised/scenario-2/10-06-network-protection-event.png)

**Business value:** Reduces exposure to phishing, malicious websites and dangerous network destinations.

## 5. Potentially Unwanted Application Protection

PUA protection helps prevent unwanted applications, advertising software and software bundlers from compromising workstation security and performance.

The remediation objective was to move PUA protection from audit mode to block mode.

### Configuration

```powershell
Set-MpPreference -PUAProtection Enabled
```

### Configuration Evidence

![PUA Protection Configuration](../screenshots-sanitised/scenario-2/10-04-pua-protection-block-mode.png)

### Controlled Detection Testing

An authorised AMTSO security test was selected to assess unwanted application detection and prevention.

**Observed result:** Pending confirmation.

![PUA Detection Evidence](../screenshots-sanitised/scenario-2/10-07-pua-detection-test.png)

**Business value:** Reduces exposure to unwanted software and associated security and productivity risks.

## 6. SOC Investigation and Advanced Hunting

Microsoft Defender XDR Advanced Hunting was used to investigate endpoint security telemetry through Kusto Query Language (KQL).

### Network Protection Investigation

```kusto
DeviceEvents
| where Timestamp > ago(24h)
| where DeviceName startswith "workstation-002"
| where ActionType in (
    "ExploitGuardNetworkProtectionBlocked",
    "ExploitGuardNetworkProtectionAudited"
)
| project Timestamp, DeviceName, ActionType,
    RemoteUrl, InitiatingProcessFileName,
    AdditionalFields
| order by Timestamp desc
```

![Network Protection KQL Investigation](../screenshots-sanitised/scenario-2/10-08-kql-network-protection.png)

### PUA Detection Investigation

```kusto
DeviceEvents
| where Timestamp > ago(24h)
| where DeviceName startswith "workstation-002"
| where ActionType == "AntivirusDetection"
| extend Details = parse_json(AdditionalFields)
| extend ThreatName = tostring(Details.ThreatName),
         WasRemediated = tostring(Details.WasRemediated)
| where ThreatName startswith "PUA:"
| project Timestamp, DeviceName, ThreatName,
    FileName, FolderPath, WasRemediated
| order by Timestamp desc
```

![PUA Detection KQL Investigation](../screenshots-sanitised/scenario-2/10-09-kql-pua-detection.png)

**Business value:** Provides security analysts with visibility into endpoint protection activity and supports evidence-based investigations.

## 7. Security Improvements

| Security Control | Previous State | Target State |
|---|---|---|
| Cloud Protection | Enabled | Enabled |
| Automatic Sample Submission | Safe samples | Safe samples |
| Block at First Sight | Enabled | Enabled |
| Network Protection | Disabled | Block Mode |
| PUA Protection | Audit Mode | Block Mode |

Final enforcement and telemetry results must be confirmed against the practical validation evidence.

## 8. Demonstrated Technical Skills

- Microsoft Defender for Endpoint administration
- Advanced endpoint threat prevention
- PowerShell security configuration
- Proactive endpoint hardening
- Microsoft Defender XDR
- KQL threat hunting
- Windows security event investigation
- Security control validation
- Technical evidence documentation

## 9. Lessons Learned

Having antivirus installed does not necessarily mean a device is fully protected.

Additional security controls help prevent employees from accessing dangerous websites or downloading unwanted software.

Practical testing and security event investigation are important for understanding whether these controls are operating as intended.

## 10. Supporting Evidence

- [Endpoint Security Baseline](../04-validation/endpoint-security-baseline.md)
- [Azure Network and Firewall Remediation](../05-remediation/azure-network-firewall-remediation.md)
- [Microsoft Defender Antivirus Protection](antivirus-protection.md)
- [Explore All Scenario 2 Screenshots](../screenshots-sanitised/scenario-2/)

---

> Complted and Developed by Najib Rezai in an authorised simulated enterprise cybersecurity environment for professional portfolio and demonstration purposes.
