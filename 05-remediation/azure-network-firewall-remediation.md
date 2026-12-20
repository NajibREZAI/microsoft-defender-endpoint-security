# Azure Network Security and Firewall Remediation

**Author:** Najib Rezai  
**Organisation:** Contoso Professional Services (Simulated)  
**Endpoint:** Workstation-002  
**Infrastructure:** Microsoft Azure

## 1. Security Finding

During the endpoint security baseline assessment,
a significant network security weakness was identified.

All three Windows Firewall profiles were disabled.
Additionally, an Azure Network Security Group rule
permitted unrestricted inbound network traffic.

This increased the endpoint's potential exposure
to unauthorised access and network-based attacks.

## 2. Windows Firewall Assessment

PowerShell was used to assess network profiles,
firewall configuration and Remote Desktop rules.

![Firewall Assessment](../screenshots-sanitised/scenario-2/09-00a-remote-access-firewall-assessment.png)

![RDP Access Scope](../screenshots-sanitised/scenario-2/09-00b-rdp-access-scope.png)

## 3. Azure Network Security Assessment

The Azure NSG contained a priority-100 rule named
DANGER-AllowCustomInbound, permitting inbound traffic
across all ports, protocols and source addresses.

![Azure NSG Before Remediation](../screenshots-sanitised/scenario-2/09-00c-azure-nsg-inbound-assessment.png)

## 4. Recovery and Change Management

Azure Run Command was tested before making network
security changes to establish an alternative
administrative recovery method.

![Recovery Validation](../screenshots-sanitised/scenario-2/09-00d-azure-recovery-access-validation.png)

## 5. Azure Network Remediation

A restricted RDP rule was created to permit
administrative access from an authorised source.

The unrestricted inbound rule was subsequently removed.

![Restricted RDP Rule](../screenshots-sanitised/scenario-2/09-00e-azure-restricted-rdp-rule.png)

![Azure NSG After Remediation](../screenshots-sanitised/scenario-2/09-00f-azure-nsg-remediation.png)

## 6. Windows Firewall Remediation

Windows Firewall protection was restored across
the Domain, Private and Public network profiles.

![Firewall PowerShell Validation](../screenshots-sanitised/scenario-2/09-00g-windows-firewall-remediation.png)

![Windows Security Validation](../screenshots-sanitised/scenario-2/09-00h-windows-firewall-security-validation.png)

## 7. Before-and-After Assessment

| Security Control | Before | After |
|---|---|---|
| Azure inbound access | Unrestricted custom rule | Restricted RDP rule |
| Domain Firewall | Disabled | Enabled |
| Private Firewall | Disabled | Enabled |
| Public Firewall | Disabled | Enabled |
| Authorised RDP access | Available | Retained and tested |
| Recovery capability | Not validated | Azure Run Command tested |

## 8. Business Value

- Reduced unnecessary network exposure.
- Applied the principle of least privilege.
- Improved defence in depth.
- Maintained authorised administrative access.
- Demonstrated controlled security remediation.
- Established a documented recovery capability.

## 9. Lessons Learned

A cloud-hosted computer can remain vulnerable even
when antivirus and endpoint monitoring are enabled.

Effective security requires multiple layers of protection,
including cloud network controls, host-based firewalls
and endpoint threat detection.
