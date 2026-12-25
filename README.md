# Wazuh SOC Analyst Lab

**Project:** Security Monitoring, Threat Detection and File Integrity Monitoring  
**Author:** Dil Khush  
**Programme:** Labmentix Cybersecurity Training Program  
**Batch / Cohort:** 13 December 2026 – 13 June 2027

## Project Overview

This repository documents a hands-on, single-endpoint Security Operations Center (SOC) lab built with Wazuh. The project demonstrates endpoint onboarding, centralized security monitoring, alert review, File Integrity Monitoring (FIM), MITRE ATT&CK mapping, vulnerability inventory review and security configuration assessment.

## Lab Architecture

- **Host:** Windows 11 ASUS system
- **Virtualization:** Oracle VirtualBox
- **SIEM server:** Ubuntu Server 24.04.5 LTS
- **Wazuh:** Version 5.0.0 (all-in-one deployment)
- **Wazuh components:** Manager, Indexer and Dashboard
- **Monitored endpoint:** Windows 11 ASUS, Agent ID 001, agent v5.0.0
- **Dashboard access:** VirtualBox NAT port forwarding to host `127.0.0.1:8443`

## Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Wazuh | SIEM, endpoint monitoring, FIM, vulnerability inventory and configuration assessment |
| Ubuntu Server | Hosts the Wazuh server components |
| Windows 11 | Monitored endpoint |
| Oracle VirtualBox | Lab virtualization |
| MITRE ATT&CK | Tactic and technique context for detections |
| CIS Benchmark | Security configuration assessment baseline |

## Practical Work

1. Deployed the Wazuh all-in-one stack on Ubuntu Server.
2. Enrolled the Windows endpoint as Wazuh Agent 001 and reviewed its active status and inventory.
3. Reviewed failed-authentication findings in Wazuh Threat Hunting.
4. Configured real-time FIM monitoring for `C:\Users\Public`.
5. Created and modified a controlled test file, `soc-test.txt`, to validate FIM detection.
6. Reviewed Wazuh MITRE ATT&CK mappings.
7. Examined vulnerability inventory and CIS configuration assessment results.

## Observed Results

The values below are point-in-time observations from the submitted lab report and screenshots. They are not proof of a successful compromise or confirmed exploitability.

| Area | Observed result |
|---|---|
| Agent onboarding | ASUS endpoint, Agent 001, Active |
| Failed authentication | Two low-severity `Logon failed - dilkhush` findings; mapped to Brute Force |
| FIM validation | Controlled modification of `C:\Users\Public\soc-test.txt` detected; recorded size 196 bytes |
| CIS assessment | 124 passed, 349 failed, 9 not applicable; score 26.216% |
| Vulnerability inventory | 329 findings: 3 Critical, 231 High, 80 Medium, 15 Low |

**Assessment note:** Vulnerability counts require package/version and vendor-advisory validation. The CIS assessment used the Microsoft Windows 11 Enterprise Benchmark while the endpoint is identified as Windows 11 Home Single Language; applicability should be reviewed before interpreting individual failed checks.

## Project Report

The complete signed project report (32 pages) is available here:

[**Wazuh SOC Analyst Lab – Signed Project Report (PDF)**](Wazuh_SOC_Analyst_Final_Report_Signed_Dil_Khush-v2.pdf)

## Scope and Limitations

This is a personal learning lab covering one Windows endpoint and one Wazuh server VM. It is not a production SOC deployment. The documented failed-login findings and vulnerability inventory should be investigated in context and must not be represented as proof of compromise.

## Security and Privacy

Do not publish passwords, API keys, tokens, private certificates, sensitive logs, or unredacted personal data in this repository. Configuration examples should be sanitized before sharing.

---
**Author:** Dil Khush  
**Focus:** Cyber Security Student | Aspiring SOC Analyst
