
# Doomsday CTF – Vulnerability Analysis

**Course:** Vulnerability Analysis  
**Topic:** Doomsday CTF – Enumeration, Vulnerability Analysis and Practical Walkthrough  
**Student:** Najati Anati Binti Mohd Yunus  
**Student ID:** 5222610054 (L01_B02)

---

## Overview

This repository contains the practical investigation and complete walkthrough of the Doomsday CTF virtual machine obtained from VulnHub.

The purpose of this practical lab is to identify security weaknesses, investigate exposed services, analyse network and web application behaviour, and document the exploitation process within a controlled virtual environment.

The investigation covers the process from the initial virtual machine setup and network configuration to vulnerability identification, flag discovery and root access.

---

## Key Topics Covered

- **Virtual Machine Setup:** Importing and configuring the Doomsday virtual machine using VirtualBox.
- **Network Configuration:** Configuring network interfaces and identifying IP addresses.
- **Network Connectivity:** Using `ping` to verify connectivity.
- **Port and Service Enumeration:** Using Nmap to identify open ports, running services and potential entry points.
- **Web Application Inspection:** Using `curl` to examine HTTP responses and website resources.
- **Directory Enumeration:** Using Gobuster and SecLists to discover hidden directories and files.
- **Login and Service Testing:** Investigating login functionality, session cookies and exposed services.
- **SQL Injection Testing:** Using sqlmap to investigate potential SQL injection vulnerabilities.
- **Network Traffic Analysis:** Using tcpdump to capture and analyse ARP and HTTP traffic.
- **Flag Discovery:** Identifying and documenting the flags obtained during the investigation.
- **Root Access:** Documenting the process of obtaining privileged access to the target machine.

---

## Full Practical Report

The complete report provides detailed procedures, commands, explanations, observations and screenshot evidence collected throughout the Doomsday CTF investigation.

**Practical Report:** [VulnhubDoomsday.md](./VulnhubDoomsday.md)

**Evidence Folder:** [VulnhubDoomsday-evidence](./VulnhubDoomsday-evidence/)

---

## Investigation Result

The investigation demonstrates how network enumeration, service analysis and vulnerability assessment can be combined to identify potential security weaknesses within a target environment.

Throughout the practical investigation, eight flags were recovered and root access was obtained. Each stage of the investigation is supported by commands, explanations and screenshot evidence in the complete practical report.

The findings highlight the importance of proper service configuration, secure web application development and regular vulnerability assessments in reducing potential security risks.

---

