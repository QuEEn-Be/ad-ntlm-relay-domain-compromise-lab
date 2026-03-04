# ad-ntlm-relay-domain-compromise-lab
Demonstrate exploitation of SMB misconfigurations within an Active Directory environment, leading to full domain compromise.

# Active Directory NTLM Relay & Domain Compromise Lab

## Overview

This project documents a simulated penetration test conducted against a custom Active Directory lab environment.
The objective was to analyze SMB authentication behavior, identify misconfigurations in domain hosts, and demonstrate how privilege escalation and lateral movement can lead to full domain compromise.

The engagement focused on SMB protocol analysis, NTLM relay troubleshooting, privilege discovery, and credential extraction using commonly used offensive security tooling.

This repository contains the technical findings, attack chain documentation, and diagrams illustrating the compromise of the MARVEL.local domain environment.

---

# Executive Summary

During testing, multiple hosts were discovered with SMB signing disabled, making them susceptible to NTLM relay attacks. Initial authentication attempts failed due to authorization issues, which led to further investigation into local administrator group membership.

A privileged domain account was identified with administrative rights on a domain workstation. Using these credentials, remote command execution was obtained and privilege levels confirmed. The compromised account was found to be a member of the Domain Admins group, allowing the extraction of domain credential material from the domain controller.

The exercise demonstrates how improper privilege management and SMB configuration can enable attackers to escalate from a single compromised credential to complete domain control.

## Attack Path Overview

Reconnaissance
      │
      ▼
SMB Enumeration
      │
      ▼
NTLM Relay Attempt
      │
      ▼
Authentication Failure Investigation
      │
      ▼
Local Administrator Enumeration
      │
      ▼
Privileged Account Discovery
      │
      ▼
Credential Validation
      │
      ▼
Remote Command Execution
      │
      ▼
Domain Administrator Access
      │
      ▼
Domain Credential Extraction

## Reconnaissance

Initial network enumeration was performed to identify SMB services and domain membership.

crackmapexec smb 192.168.120.0/24

Results revealed multiple hosts with SMB signing disabled, indicating potential relay targets.

SMB Configuration Analysis

SMB signing configuration was verified using:

nmap --script smb2-security-mode -p445 <target>

Workstations were found to allow unsigned SMB authentication, while the domain controller enforced signing.

This configuration prevented relay to the DC but allowed potential relay between workstations.


## Authentication Troubleshooting

An initial relay attempt failed due to authorization restrictions.
Manual authentication testing confirmed that the original user account lacked administrative privileges on the target system.

This led to investigation of the local administrators group on the workstation.


## Privilege Discovery

Local administrator enumeration revealed that another domain user account had administrative privileges on the system.

Testing this credential confirmed that it had remote administrative access.

This allowed remote command execution and verification of privilege level.


## Lateral Movement

Remote execution confirmed the account possessed Domain Administrator privileges, enabling access to the domain controller.

Credential material from the domain database was extracted to demonstrate the impact of domain compromise.

MITRE ATT&CK Mapping
Phase	Technique	ID
Network Discovery	SMB Enumeration	T1046
Credential Access	NTLM Relay	T1557
Privilege Escalation	Misconfigured Admin Groups	T1068
Lateral Movement	Windows Remote Management / WMI	T1047
Credential Dumping	Domain Credential Extraction	T1003
Key Security Findings
SMB Signing Disabled

# Multiple domain hosts allowed unsigned SMB authentication.
Impact:

Enables NTLM relay attacks
Allows credential forwarding between hosts
Recommendation:
Enforce SMB signing across all domain hosts
Excessive Administrative Privileges

# A domain administrator account was granted local administrative privileges on a workstation.
## Impact:

Allows attackers to escalate privileges from workstation compromise to domain compromise
Recommendation:
Restrict Domain Admin usage on workstations
Implement a tiered administrative access model

# Lessons Learned

This lab highlights the importance of proper privilege segmentation and SMB configuration within Active Directory environments.

Key takeaways include:

SMB signing should be enforced across domain systems
Administrative privileges should follow the principle of least privilege
Domain administrator accounts should never be used for workstation logins
Monitoring authentication patterns can help detect relay attacks

# Skills Demonstrated
Active Directory Enumeration  --
SMB Protocol Analysis --
Authentication Troubleshooting  --
Privilege Escalation Discovery  --
Lateral Movement Techniques  --
Credential Extraction  --
Security Reporting and Documentation  --

## Repository Contents - in-progress

   
Disclaimer

This project was conducted in a controlled lab environment for educational purposes only.
All testing was performed on systems owned by the researcher.

