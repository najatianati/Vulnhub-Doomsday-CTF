
# Doomsday CTF – Vulnerability Analysis

**Course:** Vulnerability Analysis  
**Topic:** Doomsday CTF – Enumeration and Practical Walkthrough  
**Student:** Najati Anati Binti Mohd Yunus  
**Student ID:** 5222610054 (L01_B02)

## Overview

This repository contains the practical walkthrough and investigation of the Doomsday CTF virtual machine obtained from VulnHub.

The purpose of this lab is to investigate the target machine through network configuration, network connectivity testing, port scanning, service enumeration, web application inspection, directory enumeration, and network traffic analysis.

## Key Topics Covered

- **Virtual Machine Setup:** Configuring the Doomsday virtual machines using VirtualBox.
- **Network Configuration:** Configuring network interfaces and checking IP addresses.
- **Network Connectivity:** Using `ping` and `arping` to test connectivity.
- **Port and Service Enumeration:** Using Nmap to identify open ports and services.
- **Web Application Inspection:** Using `curl` to inspect HTTP responses and website resources.
- **Directory Enumeration:** Using Gobuster and SecLists to discover directories.
- **Login and Service Testing:** Investigating login functionality, session cookies, and exposed services.
- **SQL Injection Testing:** Using sqlmap to investigate potential SQL injection vulnerabilities.
- **Network Traffic Analysis:** Using tcpdump to capture and analyse ARP and HTTP traffic.

## Full Practical Report

The complete report provides the detailed procedures, explanations, observations, and screenshots collected throughout the Doomsday CTF investigation.

**Report:** [VulnhubDoomsday.md](./VulnhubDoomsday.md)

**Evidence Folder:** [VulnhubDoomsday-evidence](./VulnhubDoomsday-evidence/)

## Investigation Result

This practical investigation documents the configuration and examination of the Doomsday CTF environment, including network connectivity, service enumeration, web application behaviour, and network traffic analysis.

The investigation also records the response received from the `/flag.php` endpoint, which indicated that the Doomsday Device had gone off.

The report presents the actual investigation process and findings without claiming successful CTF completion.
