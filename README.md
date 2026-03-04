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

---

