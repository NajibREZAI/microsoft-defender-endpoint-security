# Phase 8 — Endpoint Security Baseline Assessment

| Project Information | Details |
|---|---|
| Author | Najib Rezai |
| Organisation | Contoso Professional Services (Simulated) |
| Endpoint | Workstation-002 |
| Operating System | Windows 11 |
| Security Platform | Microsoft Defender for Endpoint |
| Scenario | Endpoint Protection and Hardening |

## 1. Business Objective

Before implementing additional endpoint security controls,
the organisation requires an assessment of its existing
security configuration to identify weaknesses and establish
a measurable security baseline.

The objective is to reduce exposure to malware, ransomware,
potentially unwanted applications and external threats
without unnecessarily disrupting business operations.

## 2. Microsoft Defender Antivirus Assessment

PowerShell was used to assess the endpoint's existing
antivirus configuration, including real-time protection,
behaviour monitoring, tamper protection, security intelligence
and antivirus scan history.

### Practical Evidence

![Antivirus Security Baseline](../screenshots-sanitised/scenario-2/08-01-antivirus-security-baseline.png)

**Business value:** Establishes whether essential malware
prevention controls are operational.

## 3. Advanced Endpoint Protection Assessment

The existing Microsoft Defender configuration was examined
to assess the following security controls:

- Cloud-delivered protection
- Automatic sample submission
- Block at first sight
- Network protection
- Potentially unwanted application protection

### Practical Evidence

![Advanced Protection Baseline](../screenshots-sanitised/scenario-2/08-02-advanced-protection-baseline.png)

**Business value:** Identifies opportunities to strengthen
protection against emerging threats, malicious websites
and unwanted software.

## 4. Attack Surface Reduction Assessment

PowerShell was used to inspect the currently reported
Attack Surface Reduction (ASR) rules and their configured
enforcement modes.

### Practical Evidence

![ASR Rules Baseline](../screenshots-sanitised/scenario-2/08-03-asr-rules-baseline.png)

**Business value:** Supports the identification of security
gaps associated with ransomware, malicious scripts and
application-based attacks.

## 5. Windows Firewall Assessment

The effective Windows Firewall configuration was reviewed
across the Domain, Private and Public network profiles.

No firewall configuration changes were made during
this assessment.

### Practical Evidence

![Windows Firewall Baseline](../screenshots-sanitised/scenario-2/08-04-windows-firewall-baseline.png)

**Business value:** Helps assess protection against
unnecessary network access while maintaining operational
connectivity.

## 6. Endpoint Exposure Assessment

Microsoft Defender XDR was used to assess the endpoint's
security posture, including device risk, exposure,
vulnerabilities and sensor health.

The endpoint was identified as an internet-facing device,
requiring additional exposure assessment.

### Practical Evidence

![Endpoint Exposure Baseline](../screenshots-sanitised/scenario-2/08-05-endpoint-exposure-baseline.png)

**Business value:** Provides centralised visibility of
endpoint security weaknesses and supports risk-based
remediation decisions.

## 7. Identified Security Weaknesses

Microsoft Defender reported 66 active security
recommendations for Workstation-002.

The following three findings were selected for
prioritised assessment and remediation.

| Security Finding | Proposed Priority | Recommended Action |
|---|---|---|
| Unnecessary inbound internet exposure | High | Review and restrict unnecessary inbound access |
| Microsoft Edge vulnerabilities | High | Apply relevant security updates |
| PUA protection not in block mode | Medium | Enable PUA protection in block mode |

Priorities represent the proposed lab remediation
approach rather than Microsoft's official severity ratings.

### Practical Evidence

![Identified Security Weaknesses](../screenshots-sanitised/scenario-2/08-06-security-recommendations-baseline.png)


### Consolidated Security Baseline Results

The following results were collected through PowerShell
and Microsoft Defender XDR during the pre-change
endpoint security assessment.

| Security Control | Observed Configuration |
|---|---|
| Microsoft Defender Antivirus | Active (Normal mode) |
| Real-Time Protection | Enabled |
| Behaviour Monitoring | Enabled |
| Tamper Protection | Enabled |
| Cloud-Delivered Protection | Enabled |
| Automatic Sample Submission | Safe samples |
| Block at First Sight | Enabled |
| Network Protection | Disabled |
| PUA Protection | Audit mode |
| Attack Surface Reduction | No configured rule entries returned |
| Windows Firewall | All three profiles disabled |
| Full Antivirus Scan | No scan recorded |

### Endpoint Security Metrics

| Security Metric | Baseline Result |
|---|---|
| Active Security Recommendations | 66 |
| Discovered Vulnerabilities | 246 |
| Critical Vulnerabilities | 52 |
| High Vulnerabilities | 137 |
| Medium Vulnerabilities | 52 |
| Low Vulnerabilities | 5 |
| Exposure Level | Medium |
| Internet-Facing Device | Yes |
| Sensor Health | Active |
| Onboarding Status | Onboarded |

### Additional Security Findings

| Finding | Proposed Priority | Recommended Action |
|---|---|---|
| Disabled Windows Firewall profiles | High | Review authorised access and restore firewall protection safely |
| Network protection disabled | High | Assess and implement network protection |
| ASR rule entries not returned | High | Assess and deploy appropriate ASR rules |
| Full antivirus scan not recorded | Medium | Perform and validate a full scan |

These findings establish measurable baseline values
for comparison following endpoint hardening.

No remediation is claimed at this stage.

[View All Supporting Evidence](../screenshots-sanitised/scenario-2/)

## 8. Assessment Outcome

The assessment establishes a pre-change security baseline
to support subsequent endpoint hardening activities.

Identified weaknesses will be addressed through controlled
security configuration changes, followed by validation
and comparison against the original baseline.

## 9. Demonstrated Technical Skills

- Microsoft Defender for Endpoint administration
- Endpoint security assessment
- PowerShell security auditing
- Attack Surface Reduction assessment
- Vulnerability management
- Security exposure analysis
- Risk prioritisation
- Evidence-based technical documentation

## 10. Lessons Learned

An endpoint can be actively monitored without being
fully protected. Reviewing its existing configuration
helps identify weaknesses before implementing additional
security controls.

