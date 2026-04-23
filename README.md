# 🌩️ CloudNimbus Penetration Test

![Role](https://img.shields.io/badge/Role-Red_Team-darkred?style=for-the-badge)
![Type](https://img.shields.io/badge/Assessment-External_Black--Box-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

## 🎯 Project Overview
This repository contains the executive summary, full technical report, and presentation for the **External Black-Box Penetration Test** conducted against the **CloudNimbus** infrastructure. 

The primary objective of this engagement was to explore security vulnerabilities, demonstrate the potential for unauthorized access, and execute lateral movement within the target network to capture the internal management flag.

## ⛓️ The Attack Chain Narrative
The engagement successfully demonstrated a complete compromise of both the external web application and the isolated internal management subnet. The attack chain was executed in the following phases:

1. **Reconnaissance & Enumeration:** Discovered hidden development scripts (`force_admin.php`) and sensitive endpoints using `ffuf`.
2. **Initial Access:** Exploited an Unrestricted File Upload vulnerability to deploy a custom PHP Webshell, achieving Remote Code Execution (RCE).
3. **Data Exfiltration:** Identified an exposed SQLite database backup (`app.txt`) and subsequently dumped the live database (`app.db`), revealing plaintext administrative credentials.
4. **Lateral Movement (Pivoting):** Weaponized the compromised web server as a proxy to bypass perimeter firewalls. Crafted a complex, automated `SSH-to-Netcat` payload to pivot into the internal network (`172.19.0.4`).
5. **Objective Achieved:** Successfully authenticated against the internal administrative service and captured the target flag.

## 🚨 Top Findings
* **[CRITICAL]** RCE via Unrestricted File Upload
* **[CRITICAL]** Zero-Click Authentication Bypass
* **[CRITICAL]** Internal Network Pivoting (Egress Filtering Failure)
* **[HIGH]** Plaintext Credential Storage & Exposed DB Backups
* **[HIGH]** Directory Traversal (LFI)

## 📂 Repository Contents
* 📄 `CloudNimbus_External_BlackBox_PenetrationTest_Report.pdf`: The comprehensive technical write-up, including detailed vulnerability breakdowns, CVSS v3.1 scoring, and remediation strategies.
* 📊 `CloudNimbus_PenTest_ppt.pptx`: The executive presentation designed for stakeholders, summarizing the attack narrative, business impact, and strategic recommendations.

## 🛠️ Tools & Techniques
`Nmap` • `ffuf` • `cURL` • `SQLite3` • `Netcat (nc)` • `SSH Tunneling` • `URL Encoding` • `LotL (Living off the Land)`

## ⚠️ Disclaimer
*This repository and its contents are for educational and professional portfolio purposes only. The assessment was conducted in a controlled, authorized environment. Do not use these methodologies against systems you do not have explicit permission to test.*

---
**Prepared By:** Ahmed Mo'men Ahmed (FkRed)  
**Date:** April 2026
