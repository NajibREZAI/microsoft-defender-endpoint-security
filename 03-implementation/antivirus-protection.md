# Phase 9 — Microsoft Defender Antivirus Protection

**Author:** Najib Rezai  
**Organisation:** Contoso Professional Services (Simulated)  
**Endpoint:** Workstation-002

## 1. Business Objective

Strengthen endpoint malware protection and address
the missing full antivirus scan record identified
during the security baseline assessment.

[View Phase 8 Security Baseline](../04-validation/endpoint-security-baseline.md)

## 2. Security Intelligence Maintenance

Microsoft Defender Antivirus security intelligence
was updated and reviewed using PowerShell.

![Security Intelligence](../screenshots-sanitised/scenario-2/09-01-antivirus-security-intelligence.png)

## 3. Antivirus Scan

A full antivirus scan was initiated as part
of an authorised endpoint security assessment.

![Antivirus Scan Request](../screenshots-sanitised/scenario-2/09-02-full-antivirus-scan-request.png)

## 4. Local Security Validation

PowerShell was used to assess scan completion
and verify the operational status of antivirus
and real-time protection.

![Antivirus Validation](../screenshots-sanitised/scenario-2/09-03-full-antivirus-scan-validation.png)

## 5. Security Event Investigation

Windows Defender operational logs were reviewed
to correlate antivirus scan initiation and
completion events.

![Security Event Validation](../screenshots-sanitised/scenario-2/09-04-antivirus-scan-event-validation.png)

## 6. Cloud Security Validation

Microsoft Defender XDR was reviewed to assess
the endpoint's reported antivirus scan status.

![Defender XDR Validation](../screenshots-sanitised/scenario-2/09-05-defender-cloud-scan-validation.png)

## 7. Antivirus Maintenance

The existing antivirus scanning schedule
was assessed to support ongoing endpoint
security maintenance.

![Antivirus Scan Schedule](../screenshots-sanitised/scenario-2/09-06-antivirus-scan-schedule.png)

## 8. Business Value

- Improved antivirus maintenance.
- Evidence-based security validation.
- Demonstrated endpoint response capabilities.
- Improved operational security visibility.
- Auditable Windows security event investigation.

## 9. Lessons Learned

Security software must be actively maintained
and its effectiveness regularly verified.
Simply enabling antivirus does not guarantee
that security maintenance activities are completing.

## Related Security Remediation

[Azure Network Security and Firewall Remediation](../05-remediation/azure-network-firewall-remediation.md)
