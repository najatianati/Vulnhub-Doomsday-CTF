# Doomsday CTF — Enumeration and Practical Walkthrough

## 1. Introduction

This practical report documents the investigation of the Doomsday CTF environment. The work begins by obtaining and importing the virtual appliances, then checking the lab network, identifying available services, inspecting the web application, enumerating directories, testing exposed services, and reviewing network traffic. The aim is to explain what was done at each stage, why it was done, and what was learned from the result.

## 2. Lab environment

The evidence includes a Kali Linux machine and the Doomsday virtual appliances. The Kali interface shown in the terminal uses `192.168.56.103/24` on `eth1`. The target addresses investigated in the screenshots include `192.168.56.105` and `192.168.56.107`. These values are recorded as shown in the evidence and should be checked against the final running VM configuration if the lab is rebuilt.

## 3. Evidence-by-evidence procedure

Each evidence item below follows the order of the pictures in the supplied practical document. The figure number and caption are centered in GitHub's rendered view by using an HTML alignment wrapper. The explanation is written as an assignment discussion, while the screenshot itself is kept as the supporting evidence.


## Stage A — Obtaining and importing the virtual machines

### Evidence 01

<div align="center">

![Figure 1.1 — Finding the Doomsday CTF virtual machine](VulnhubDoomsday-evidence/figure-01.png)

**Figure 1.1: Finding the Doomsday CTF virtual machine**

</div>

**Action performed:**

Finding the Doomsday CTF virtual machine.

**Detailed explanation and observation:**

The practical work is establishing the lab environment. The purpose is to identify the correct challenge image and obtain the virtual machine supplied for the exercise. Starting from the challenge's own download page helps ensure that the lab uses the intended appliance.

Observation and significance: The screenshot shows the Doomsday: 1 virtual machine page on VulnHub. This is the starting point for obtaining the lab files. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 02

<div align="center">

![Figure 1.2 — Starting the Doomsday ZIP download](VulnhubDoomsday-evidence/figure-02.png)

**Figure 1.2: Starting the Doomsday ZIP download**
</div>

**Action performed:**

Starting the Doomsday ZIP download.

**Detailed explanation and observation:**

The practical work is establishing the lab environment. The download panel is checked to confirm that the archive is being transferred. Waiting for completion is important because extracting an incomplete archive could produce missing or damaged appliance files.

Observation and significance: The browser download panel shows Doomsday.zip downloading. This records the beginning of the download process. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 03

<div align="center">

![Figure 1.3 — Confirming the Doomsday ZIP download is complete](VulnhubDoomsday-evidence/figure-03.png)

**Figure 1.3: Confirming the Doomsday ZIP download is complete**

</div>

**Action performed:**

Confirming the Doomsday ZIP download is complete.

**Detailed explanation and observation:**

The practical work is establishing the lab environment. The completed status is checked before moving on. This verifies that the archive is available locally and can be extracted.

Observation and significance: The browser download panel shows Doomsday.zip marked as done. The archive is ready to be located and extracted. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 04

<div align="center">

![Figure 1.4 — Locating the downloaded Doomsday archive](VulnhubDoomsday-evidence/figure-04.png)

**Figure 1.4: Locating the downloaded Doomsday archive**

</div>

**Action performed:**

Locating the downloaded Doomsday archive.

**Detailed explanation and observation:**

The practical work is establishing the lab environment. The archive is located in File Explorer so that the correct file can be extracted. This also establishes where the extracted files will be stored.

Observation and significance: File Explorer shows the downloaded Doomsday compressed archive. This confirms where the downloaded file is stored. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 05

<div align="center">

![Figure 1.5 — Selecting the extraction destination](VulnhubDoomsday-evidence/figure-05.png)

**Figure 1.5: Selecting the extraction destination**

</div>

**Action performed:**

Selecting the extraction destination.

**Detailed explanation and observation:**

The practical work is establishing the lab environment. The extraction destination is reviewed before confirming the operation. Keeping the files in a known folder makes it easier to select the correct appliance files later.

Observation and significance: The Windows extraction dialog displays the destination folder for the archive contents. The extraction location is checked before proceeding. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 06

<div align="center">

![Figure 1.6 — Monitoring the extraction process](VulnhubDoomsday-evidence/figure-06.png)

**Figure 1.6: Monitoring the extraction process**

</div>

**Action performed:**

Monitoring the extraction process.

**Detailed explanation and observation:**

The practical work is establishing the lab environment. The progress window shows Windows copying the archive contents. The operation must finish before the extracted directory is inspected.

Observation and significance: The extraction progress window shows files being copied from the Doomsday archive. The process is still running in this screenshot. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 07

<div align="center">

![Figure 1.7 — Checking the extracted Doomsday files](VulnhubDoomsday-evidence/figure-07.png)

**Figure 1.7: Checking the extracted Doomsday files**

</div>

**Action performed:**

Checking the extracted Doomsday files.

**Detailed explanation and observation:**

The practical work is establishing the lab environment. The extracted contents are checked to identify the two virtual appliances and the README. Distinguishing the Doomsday Server from the Control Server helps avoid importing the wrong appliance.

Observation and significance: The extracted folder contains the Doomsday CTF Doomsday Server appliance, a README file, and the Doomsday CTF Control Server appliance. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 08

<div align="center">

![Figure 1.8 — Reviewing the virtual machines in VirtualBox Manager](VulnhubDoomsday-evidence/figure-08.png)

**Figure 1.8: Reviewing the virtual machines in VirtualBox Manager**

</div>

**Action performed:**

Reviewing the virtual machines in VirtualBox Manager.

**Detailed explanation and observation:**

The practical work is establishing the lab environment. VirtualBox Manager is opened to manage the lab machines. It provides the interface for importing appliances and checking their power state.

Observation and significance: VirtualBox Manager is open and displays the available virtual machines. This is the environment used to import and run the Doomsday appliances. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 09

<div align="center">

![Figure 1.9 — Selecting the Doomsday appliance for import](VulnhubDoomsday-evidence/figure-09.png)

**Figure 1.9: Selecting the Doomsday appliance for import**

</div>

**Action performed:**

Selecting the Doomsday appliance for import.

**Detailed explanation and observation:**

The practical work is establishing the lab environment. The import wizard is used to select the appliance file. An OVA appliance contains the virtual machine configuration and virtual disk information needed for import.

Observation and significance: The Import Virtual Appliance wizard is open and a Doomsday appliance file is selected. This begins the appliance import process. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 10

<div align="center">

![Figure 1.10 — Reviewing the appliance import settings](VulnhubDoomsday-evidence/figure-10.png)

**Figure 1.10: Reviewing the appliance import settings**

</div>

**Action performed:**

Reviewing the appliance import settings.

**Detailed explanation and observation:**

The practical work is establishing the lab environment. The proposed appliance settings are reviewed before import. Checking the machine name and import options reduces the chance of importing the wrong appliance.

Observation and significance: The appliance settings screen displays the virtual machine name and import options. These settings are reviewed before the appliance is imported. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 11

<div align="center">

![Figure 1.11 — Confirming the Doomsday Server appliance entry](VulnhubDoomsday-evidence/figure-11.png)

**Figure 1.11: Confirming the Doomsday Server appliance entry**

</div>

**Action performed:**

Confirming the Doomsday Server appliance entry.

**Detailed explanation and observation:**

The practical work is establishing the lab environment. The imported Doomsday Server entry is visible in VirtualBox. Its powered-off state indicates that it has been registered but is not running in this screenshot.

Observation and significance: VirtualBox Manager displays the Doomsday CTF Doomsday Server entry as powered off. This confirms that the appliance has been added. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 12

<div align="center">
  
![Figure 1.12 — Selecting the Doomsday Control Server appliance](VulnhubDoomsday-evidence/figure-12.png)

**Figure 1.12: Selecting the Doomsday Control Server appliance**

</div>

**Action performed:**

Selecting the Doomsday Control Server appliance.

**Detailed explanation and observation:**

The practical work is establishing the lab environment. The second appliance is selected separately. The lab includes a Doomsday Server and a Control Server, so both must be imported as distinct virtual machines.

Observation and significance: The Import Virtual Appliance wizard shows the Doomsday CTF Control Server appliance file selected for import. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 13

<div align="center">

![Figure 1.13 — Reviewing the Control Server appliance settings](VulnhubDoomsday-evidence/figure-13.png)

**Figure 1.13: Reviewing the Control Server appliance settings**

</div>

**Action performed:**

Reviewing the Control Server appliance settings.

**Detailed explanation and observation:**

The practical work is establishing the lab environment. The Control Server settings are reviewed before completing its import. This records the identity and configuration of the second appliance.

Observation and significance: The import settings identify the Doomsday CTF Control Server and show its virtual hardware and storage options before import. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 14

<div align="center">

![Figure 1.14 — Confirming the Control Server appliance entry](VulnhubDoomsday-evidence/figure-14.png)

**Figure 1.14: Confirming the Control Server appliance entry**

</div>

**Action performed:**

Confirming the Control Server appliance entry.

**Detailed explanation and observation:**

The practical work is establishing the lab environment. The Control Server appears in VirtualBox as a registered, powered-off machine. Both appliances have now been added; this screenshot does not itself prove network reachability.

Observation and significance: VirtualBox Manager displays the Doomsday CTF Control Server entry as powered off, confirming that the second appliance has been imported. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---


## Stage B — Checking the lab network and target reachability

### Evidence 15

<div align="center">

![Figure 1.15 — Checking Kali Linux network interface information](VulnhubDoomsday-evidence/figure-15.jpg)

**Figure 1.15: Checking Kali Linux network interface information**

</div>

**Action performed:**

Checking Kali Linux network interface information.

**Detailed explanation and observation:**

The practical work is checking communication on the isolated lab network. The interface listing helps identify the Kali adapter connected to the host-only lab network. Later scans and packet captures must use the correct lab-facing interface.

Observation and significance: The terminal displays network interface information from Kali Linux. This is used to identify the interface connected to the lab network. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 16

<div align="center">

![Figure 1.16 — Confirming the Kali eth1 address](VulnhubDoomsday-evidence/figure-16.jpg)

**Figure 1.16: Confirming the Kali eth1 address**

</div>

**Action performed:**

Confirming the Kali eth1 address.

**Detailed explanation and observation:**

The practical work is checking communication on the isolated lab network. The concise interface output confirms the IPv4 address assigned to eth1. The address 192.168.56.103/24 places Kali in the 192.168.56.0/24 subnet shown in the lab evidence.

Observation and significance: The command output shows eth1 configured with the address 192.168.56.103/24. This is the Kali machine's address on the host-only network. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 17

<div align="center">

![Figure 1.17 — Checking the route to the lab subnet](VulnhubDoomsday-evidence/figure-17.jpg)

**Figure 1.17: Checking the route to the lab subnet**

</div>

**Action performed:**

Checking the route to the lab subnet.

**Detailed explanation and observation:**

The practical work is checking communication on the isolated lab network. The route table confirms that traffic for 192.168.56.0/24 is sent through eth1. This helps identify the interface used for target testing.

Observation and significance: The routing table shows the 192.168.56.0/24 network reachable through eth1. This confirms the route Kali uses to communicate with lab machines. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 18

<div align="center">

![Figure 1.18 — Testing connectivity to the Doomsday Server](VulnhubDoomsday-evidence/figure-18.png)

**Figure 1.18: Testing connectivity to the Doomsday Server**

</div>

**Action performed:**

Testing connectivity to the Doomsday Server.

**Detailed explanation and observation:**

The practical work is checking communication on the isolated lab network. Ping is used as an initial ICMP reachability test to 192.168.56.105. Replies indicate that the target responds to ICMP at the time of testing; packet-loss and timing statistics record connection quality.

Observation and significance: The ping output shows replies from 192.168.56.105. The replies confirm that the Doomsday Server is reachable at this point in the test. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 19

<div align="center">

![Figure 1.19 — Checking ARP resolution for the Doomsday Server](VulnhubDoomsday-evidence/figure-19.jpg)

**Figure 1.19: Checking ARP resolution for the Doomsday Server**

</div>

**Action performed:**

Checking ARP resolution for the Doomsday Server.

**Detailed explanation and observation:**

The practical work is checking communication on the isolated lab network. Arping checks address resolution on the local Ethernet segment. Replies associate the target IP with a MAC address, helping distinguish local-link reachability from application or TCP-port availability.

Observation and significance: The arping output shows replies associated with 192.168.56.105. This checks local-link reachability and confirms an address-to-MAC response. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 20

<div align="center">

![Figure 1.20 — Testing connectivity to the Control Server](VulnhubDoomsday-evidence/figure-20.jpg)

**Figure 1.20: Testing connectivity to the Control Server**

</div>

**Action performed:**

Testing connectivity to the Control Server.

**Detailed explanation and observation:**

The practical work is checking communication on the isolated lab network. The ping test is repeated against 192.168.56.107. The output records the ICMP result for the Control Server, which may differ from the Doomsday Server.

Observation and significance: The ping command targets 192.168.56.107. The screenshot records the ICMP connectivity result observed during this test. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 21

<div align="center">

![Figure 1.21 — Checking ARP resolution for the Control Server](VulnhubDoomsday-evidence/figure-21.jpg)

**Figure 1.21: Checking ARP resolution for the Control Server**

</div>

**Action performed:**

Checking ARP resolution for the Control Server.

**Detailed explanation and observation:**

The practical work is checking communication on the isolated lab network. Arping is useful because a host may respond to ARP even when it does not respond to ICMP echo requests. ARP replies indicate local-link presence, but do not establish that a TCP service is open.

Observation and significance: The arping output shows replies for 192.168.56.107. This indicates that the host responds at the local Ethernet layer even if ping does not receive ICMP replies. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---


## Stage C — Port and service enumeration

### Evidence 22

<div align="center">

![Figure 1.22 — Scanning the Doomsday Server for open services](VulnhubDoomsday-evidence/figure-22.png)

**Figure 1.22: Scanning the Doomsday Server for open services**

</div>

**Action performed:**

Scanning the Doomsday Server for open services.

**Detailed explanation and observation:**

The investigation is identifying exposed network services. Nmap examines TCP ports on 192.168.56.105. The results identify services for further investigation. An open port means a service accepted a connection at scan time; it does not by itself establish a vulnerability.

Observation and significance: The Nmap output records service and port enumeration against 192.168.56.105. The results identify reachable services for further investigation. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 23

<div align="center">

![Figure 1.23 — Performing an initial scan against the Control Server](VulnhubDoomsday-evidence/figure-23.png)

**Figure 1.23: Performing an initial scan against the Control Server**

</div>

**Action performed:**

Performing an initial scan against the Control Server.

**Detailed explanation and observation:**

The investigation is identifying exposed network services. The first scan against 192.168.56.107 records the port-state results. Filtered or no-response states mean Nmap could not complete the expected probe, not necessarily that the machine is absent.

Observation and significance: The Nmap output records a scan of 192.168.56.107. The displayed result is used to assess whether the target exposes reachable TCP services. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 24

<div align="center">

![Figure 1.24 — Checking selected ports on the Control Server](VulnhubDoomsday-evidence/figure-24.png)

**Figure 1.24: Checking selected ports on the Control Server**

</div>

**Action performed:**

Checking selected ports on the Control Server.

**Detailed explanation and observation:**

The investigation is identifying exposed network services. The selected-port scan narrows testing to specific common services. This checks whether a service might be available on the Control Server without scanning every TCP port.

Observation and significance: The scan lists selected ports on 192.168.56.107 and reports their observed states. This helps narrow the network-service investigation. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 25

<div align="center">

![Figure 1.25 — Expanding the Control Server port checks](VulnhubDoomsday-evidence/figure-25.jpg)

**Figure 1.25: Expanding the Control Server port checks**

</div>

**Action performed:**

Expanding the Control Server port checks.

**Detailed explanation and observation:**

The investigation is identifying exposed network services. The wider selection of common web and proxy ports broadens the service assessment. The observed states help determine whether another web interface or service is exposed.

Observation and significance: The screenshot shows another Nmap scan using a wider selection of common web and service ports. The results provide additional evidence about filtered or unavailable services. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---


## Stage D — Web application and source inspection

### Evidence 26

<div align="center">

![Figure 1.26 — Inspecting the Doomsday Server web page with curl](VulnhubDoomsday-evidence/figure-26.png)

**Figure 1.26: Inspecting the Doomsday Server web page with curl**

</div>

**Action performed:**

Inspecting the Doomsday Server web page with curl.

**Detailed explanation and observation:**

The investigation is examining the target web application and the information returned to a client. Curl requests the web page directly and prints its HTTP response and page content. This confirms that the web server responds and allows inspection of HTML and CSS without relying only on the browser view.

Observation and significance: The curl output displays the HTTP response and part of the page source returned by 192.168.56.105. This confirms that the web server responds and allows inspection of its content. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 27

<div align="center">

![Figure 1.27 — Reviewing the returned web page source](VulnhubDoomsday-evidence/figure-27.jpg)

**Figure 1.27: Reviewing the returned web page source**

</div>

**Action performed:**

Reviewing the returned web page source.

**Detailed explanation and observation:**

The investigation is examining the target web application and the information returned to a client. The returned source is examined beyond the initial response. Reviewing markup and styling can reveal page elements and linked resources that are not obvious from the rendered page.

Observation and significance: The terminal shows additional HTML and CSS returned by the Doomsday Server. The source is examined to understand the page structure and visible countdown interface. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 28

<div align="center">

![Figure 1.28 — Inspecting the countdown page implementation](VulnhubDoomsday-evidence/figure-28.png)

**Figure 1.28: Inspecting the countdown page implementation**

</div>

**Action performed:**

Inspecting the countdown page implementation.

**Detailed explanation and observation:**

The investigation is examining the target web application and the information returned to a client. The countdown-related source is reviewed to understand how the page presents the Doomsday status. The visible code and element names connect the displayed message with page resources.

Observation and significance: The displayed source includes page styling and countdown-related elements. This helps identify how the web page presents the Doomsday status. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 29

<div align="center">

![Figure 1.29 — Reviewing the page title and countdown script reference](VulnhubDoomsday-evidence/figure-29.jpg)

**Figure 1.29: Reviewing the page title and countdown script reference**

</div>

**Action performed:**

Reviewing the page title and countdown script reference.

**Detailed explanation and observation:**

The investigation is examining the target web application and the information returned to a client. The additional source output records the page title, script reference, and countdown element. The script reference identifies a resource involved in the page, but does not prove its internal behaviour.

Observation and significance: The source output shows the page title and a reference to a JavaScript countdown resource. This identifies another resource involved in the page behaviour. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 30

<div align="center">

![Figure 1.30 — Extracting the countdown value from the response](VulnhubDoomsday-evidence/figure-30.jpg)

**Figure 1.30: Extracting the countdown value from the response**

</div>

**Action performed:**

Extracting the countdown value from the response.

**Detailed explanation and observation:**

The investigation is examining the target web application and the information returned to a client. The command filters the response for a countdown-related field. This targeted inspection makes the value easier to read than reviewing the full source repeatedly.

Observation and significance: The terminal command filters the web response for the countdown-related value. The displayed output records the value returned by the server. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 31

<div align="center">

![Figure 1.31 — Viewing the Doomsday page in a browser](VulnhubDoomsday-evidence/figure-31.png)

**Figure 1.31: Viewing the Doomsday page in a browser**

</div>

**Action performed:**

Viewing the Doomsday page in a browser.

**Detailed explanation and observation:**

The investigation is examining the target web application and the information returned to a client. The page is opened in a browser to compare the rendered result with the source inspected in the terminal. The screenshot shows the status message presented to a normal visitor.

Observation and significance: The browser displays the Doomsday page with the message that the Doomsday device is activated. This is the visible state presented by the target web application. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 32

<div align="center">

![Figure 1.32 — Repeating the countdown-value check](VulnhubDoomsday-evidence/figure-32.jpg)

**Figure 1.32: Repeating the countdown-value check**

</div>

**Action performed:**

Repeating the countdown-value check.

**Detailed explanation and observation:**

The investigation is examining the target web application and the information returned to a client. Repeated requests are used to observe the returned value over several checks. This can show whether the value changes between requests, based on the output captured.

Observation and significance: The loop runs repeated curl requests and extracts the value from the response. The output is used to observe whether the returned value changes between requests. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---


## Stage E — Directory and resource enumeration

### Evidence 33

<div align="center">

![Figure 1.33 — Running Gobuster with a medium directory wordlist](VulnhubDoomsday-evidence/figure-33.png)

**Figure 1.33: Running Gobuster with a medium directory wordlist**

</div>

**Action performed:**

Running Gobuster with a medium directory wordlist.

**Detailed explanation and observation:**

The investigation is enumerating web directories and resources. Gobuster requests likely directory and file names from a wordlist. Discovered paths provide leads for manual inspection. Timeout messages show that some requests did not complete, so the scan is not necessarily exhaustive.

Observation and significance: Gobuster begins directory enumeration against the Doomsday Server using a medium directory list. The results show discovered paths and also record timeout errors during the run. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 34

<div align="center">

![Figure 1.34 — Running Gobuster with the common wordlist](VulnhubDoomsday-evidence/figure-34.png)

**Figure 1.34: Running Gobuster with the common wordlist**

</div>

**Action performed:**

Running Gobuster with the common wordlist.

**Detailed explanation and observation:**

The investigation is enumerating web directories and resources. A second directory-enumeration run uses a common wordlist and records paths and HTTP status codes. Comparing it with the earlier scan helps identify repeat discoveries and additional paths.

Observation and significance: The second Gobuster run uses the common directory wordlist and displays discovered paths such as login, resources, and other entries. This provides a more focused enumeration result. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 35

<div align="center">

![Figure 1.35 — Enumerating PHP-related paths](VulnhubDoomsday-evidence/figure-35.png)

**Figure 1.35: Enumerating PHP-related paths**

</div>

**Action performed:**

Enumerating PHP-related paths.

**Detailed explanation and observation:**

The investigation is enumerating web directories and resources. The scan tests PHP extensions, which is relevant because the target serves PHP pages. Discovered names can be checked individually to determine whether they are accessible files or directories.

Observation and significance: Gobuster is run with PHP extensions enabled. The output records discovered PHP files and directories that may be relevant to the web application. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 36

<div align="center">

![Figure 1.36 — Listing available SecLists discovery wordlists](VulnhubDoomsday-evidence/figure-36.png)

**Figure 1.36: Listing available SecLists discovery wordlists**

</div>

**Action performed:**

Listing available SecLists discovery wordlists.

**Detailed explanation and observation:**

The investigation is enumerating web directories and resources. The available SecLists discovery wordlists are listed to show which wordlists are installed locally. This documents the resources available for directory enumeration.

Observation and significance: The terminal lists wordlists available under the SecLists discovery directory. This supports the selection of wordlists for directory enumeration. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 37

<div align="center">

![Figure 1.37 — Reviewing additional available wordlists](VulnhubDoomsday-evidence/figure-37.jpg)

**Figure 1.37: Reviewing additional available wordlists**

</div>

**Action performed:**

Reviewing additional available wordlists.

**Detailed explanation and observation:**

The investigation is enumerating web directories and resources. The listing continues with additional wordlist names. This is supporting evidence about local testing resources, not evidence that the target contains those files.

Observation and significance: The screenshot shows more wordlist filenames, including web-content and directory-enumeration lists. It documents the available choices rather than a new target response. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 38

<div align="center">

![Figure 1.38 — Inspecting the resources directory](VulnhubDoomsday-evidence/figure-38.png)

**Figure 1.38: Inspecting the resources directory**

</div>

**Action performed:**

Inspecting the resources directory.

**Detailed explanation and observation:**

The investigation is enumerating web directories and resources. The resources directory is requested directly. Its returned index exposes file and folder names that may help identify assets or application components.

Observation and significance: The curl output displays an index of the server's resources directory. The listing exposes resource filenames and timestamps that can be investigated further. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 39

<div align="center">

![Figure 1.39 — Filtering resource links from the directory listing](VulnhubDoomsday-evidence/figure-39.png)

**Figure 1.39: Filtering resource links from the directory listing**

</div>

**Action performed:**

Filtering resource links from the directory listing.

**Detailed explanation and observation:**

The investigation is enumerating web directories and resources. The command extracts link references from the resources listing. Filtering the links makes filenames and paths easier to review than reading the complete HTML.

Observation and significance: The command extracts link references from the resources page. The output helps identify filenames and paths referenced by the web server. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---


## Stage F — Login page and service testing

### Evidence 40

<div align="center">


![Figure 1.40 — Inspecting the login page response](VulnhubDoomsday-evidence/figure-40.png)

**Figure 1.40: Inspecting the login page response**

</div>

**Action performed:**

Inspecting the login page response.

**Detailed explanation and observation:**

The investigation is examining the login functionality and other discovered services. The login endpoint is requested with curl to inspect its HTTP response and form markup. This reveals the form structure and provides information about fields and the submission endpoint.

Observation and significance: The curl output shows the HTTP response and HTML for the login page. The page source reveals the form structure and the fields expected by the application. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 41

<div align="center">

![Figure 1.41 — Reviewing the login form HTML](VulnhubDoomsday-evidence/figure-41.png)

**Figure 1.41: Reviewing the login form HTML**

</div>

**Action performed:**

Reviewing the login form HTML.

**Detailed explanation and observation:**

The investigation is examining the login functionality and other discovered services. The login page source is reviewed again so that the form fields and submission target can be read more clearly. Understanding the request structure is necessary before testing form handling.

Observation and significance: The terminal displays the login page source, including the username and password form fields and the form submission target. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 42

<div align="center">

![Figure 1.42 — Checking the saved HTTP cookie](VulnhubDoomsday-evidence/figure-42.png)

**Figure 1.42: Checking the saved HTTP cookie**

</div>

**Action performed:**

Checking the saved HTTP cookie.

**Detailed explanation and observation:**

The investigation is examining the login functionality and other discovered services. The cookie file is displayed to review the session cookie returned by the server. A session cookie is part of normal web-session handling; its presence alone does not indicate authentication bypass.

Observation and significance: The cookies.txt file displays a PHP session cookie associated with the Doomsday Server. This records the session information returned during web requests. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 43

<div align="center">

![Figure 1.43 — Connecting to the POP3 service](VulnhubDoomsday-evidence/figure-43.png)

**Figure 1.43: Connecting to the POP3 service**

</div>

**Action performed:**

Connecting to the POP3 service.

**Detailed explanation and observation:**

The investigation is examining the login functionality and other discovered services. Netcat connects to TCP port 110 and interacts with the POP3 command interface. The greeting and command responses document service behaviour. The authentication failure is recorded as a failed login attempt, not successful access.

Observation and significance: Netcat connects to port 110 and displays the POP3 server greeting and command responses. The interaction records the service behaviour during enumeration. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 44

<div align="center">

![Figure 1.44 — Connecting to the service on port 30109](VulnhubDoomsday-evidence/figure-44.png)

**Figure 1.44: Connecting to the service on port 30109**

</div>

**Action performed:**

Connecting to the service on port 30109.

**Detailed explanation and observation:**

The investigation is examining the login functionality and other discovered services. A direct connection is made to TCP port 30109 to read its banner. The text 'Verison Out Of Date' is the visible response. It suggests a version-related message, but does not establish that the service can be updated or exploited.

Observation and significance: Netcat connects to TCP port 30109 and returns the message 'Verison Out Of Date'. This records the banner presented by the service. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 45

<div align="center">

![Figure 1.45 — Inspecting the port 30109 response in hexadecimal](VulnhubDoomsday-evidence/figure-45.png)

**Figure 1.45: Inspecting the port 30109 response in hexadecimal**

</div>

**Action performed:**

Inspecting the port 30109 response in hexadecimal.

**Detailed explanation and observation:**

The investigation is examining the login functionality and other discovered services. The response is piped through a hexadecimal viewer to inspect raw bytes. This helps confirm the exact text and any bytes that may not display as ordinary characters.

Observation and significance: The response is examined with xxd so that the raw bytes and readable text can be viewed. This helps verify the exact banner returned by the service. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 46

<div align="center">

![Figure 1.46 — Repeating the raw service-response inspection](VulnhubDoomsday-evidence/figure-46.png)

**Figure 1.46: Repeating the raw service-response inspection**

</div>

**Action performed:**

Repeating the raw service-response inspection.

**Detailed explanation and observation:**

The investigation is examining the login functionality and other discovered services. The raw response inspection is repeated as supporting evidence. Comparing byte-level output with the readable banner helps verify the service response.

Observation and significance: The terminal records another inspection of the service response. This preserves the observed output for comparison with the earlier connection. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---


## Stage G — SQL injection checks and flag-page response

### Evidence 47

<div align="center">

![Figure 1.47 — Testing the login form with sqlmap](VulnhubDoomsday-evidence/figure-47.png)

**Figure 1.47: Testing the login form with sqlmap**

</div>

**Action performed:**

Testing the login form with sqlmap.

**Detailed explanation and observation:**

The investigation is checking application security behaviour and recording the flag-page result. Sqlmap is run against the login endpoint with username and password POST parameters. It sends test requests to assess whether the parameters may be injectable; the output must be interpreted according to its warnings and findings.

Observation and significance: Sqlmap is run against the login endpoint with POST parameters. The output shows the initial tests performed to check whether the parameters may be injectable. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 48

<div align="center">

![Figure 1.48 — Reviewing the sqlmap test result](VulnhubDoomsday-evidence/figure-48.png)

**Figure 1.48: Reviewing the sqlmap test result**

</div>

**Action performed:**

Reviewing the sqlmap test result.

**Detailed explanation and observation:**

The investigation is checking application security behaviour and recording the flag-page result. The remaining sqlmap output is reviewed for its conclusion. The warnings indicate that the tested parameters were not confirmed as injectable in this run. This is a negative result worth recording.

Observation and significance: The remaining sqlmap output records warnings and the conclusion of the test. The screenshot is evidence of the test performed, not proof that SQL injection was successful. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 49

<div align="center">

![Figure 1.49 — Requesting the CTF flag page](VulnhubDoomsday-evidence/figure-49.png)

**Figure 1.49: Requesting the CTF flag page**

</div>

**Action performed:**

Requesting the CTF flag page.

**Detailed explanation and observation:**

The investigation is checking application security behaviour and recording the flag-page result. The flag page is requested directly with curl. The server returns a message that the CTF has failed because the Doomsday Device has gone off. No flag is returned in this attempt.

Observation and significance: The curl request to /flag.php returns the message that the CTF has failed because the Doomsday Device has gone off. This records the observed flag-page response. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 50

<div align="center">

![Figure 1.50 — Displaying the flag-page response with control characters](VulnhubDoomsday-evidence/figure-50.png)

**Figure 1.50: Displaying the flag-page response with control characters**

</div>

**Action performed:**

Displaying the flag-page response with control characters.

**Detailed explanation and observation:**

The investigation is checking application security behaviour and recording the flag-page result. The response is displayed with visible line-ending characters. This does not change the server result; it makes whitespace and line endings easier to inspect.

Observation and significance: The response is displayed with cat -A. The output confirms the same failure message and makes line-ending characters visible. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---


## Stage H — Packet capture and VirtualBox network verification

### Evidence 51

<div align="center">

![Figure 1.51 — Capturing ARP traffic for the Control Server](VulnhubDoomsday-evidence/figure-51.jpg)

**Figure 1.51: Capturing ARP traffic for the Control Server**

</div>

**Action performed:**

Capturing ARP traffic for the Control Server.

**Detailed explanation and observation:**

The practical work is validating the network setup and collecting traffic. Tcpdump listens on eth1 with an ARP filter involving the Control Server address. Capturing ARP traffic helps observe local address resolution and which MAC address responds.

Observation and significance: Tcpdump listens on eth1 for ARP traffic involving 192.168.56.107. The capture records local network address-resolution activity. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 52

<div align="center">

![Figure 1.52 — Repeating the ARP reachability test](VulnhubDoomsday-evidence/figure-52.jpg)

**Figure 1.52: Repeating the ARP reachability test**

</div>

**Action performed:**

Repeating the ARP reachability test.

**Detailed explanation and observation:**

The practical work is validating the network setup and collecting traffic. Arping is run again against 192.168.56.107. This provides another local-link reachability observation that can be compared with the earlier ping result.

Observation and significance: Arping sends requests to 192.168.56.107 and receives replies. This provides a second record of local-link reachability. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 53

<div align="center">

![Figure 1.53 — Checking the saved packet-capture files](VulnhubDoomsday-evidence/figure-53.jpg)

**Figure 1.53: Checking the saved packet-capture files**

</div>

**Action performed:**

Checking the saved packet-capture files.

**Detailed explanation and observation:**

The practical work is validating the network setup and collecting traffic. The directory listing shows saved packet-capture files and their sizes. This verifies that capture output was written to disk and identifies files available for later analysis.

Observation and significance: The ls output lists packet-capture files and their sizes. This confirms that capture files were saved in the working directory. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 54

<div align="center">

![Figure 1.54 — Listing registered VirtualBox virtual machines](VulnhubDoomsday-evidence/figure-54.jpg)

**Figure 1.54: Listing registered VirtualBox virtual machines**

</div>

**Action performed:**

Listing registered VirtualBox virtual machines.

**Detailed explanation and observation:**

The practical work is validating the network setup and collecting traffic. VBoxManage lists the virtual machines registered with VirtualBox. The output confirms the names of the imported Doomsday appliances alongside other registered machines.

Observation and significance: VBoxManage list vms displays the registered virtual machines, including the Doomsday appliances. This checks the VM names and registration state. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 55

<div align="center">

![Figure 1.55 — Listing currently running VirtualBox machines](VulnhubDoomsday-evidence/figure-55.jpg)

**Figure 1.55: Listing currently running VirtualBox machines**

</div>

**Action performed:**

Listing currently running VirtualBox machines.

**Detailed explanation and observation:**

The practical work is validating the network setup and collecting traffic. The running-VM list is checked separately from the full VM list. A VM can be registered but powered off; this command identifies machines currently active.

Observation and significance: VBoxManage list runningvms shows which virtual machines are currently running. This helps verify the lab's runtime state. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 56

<div align="center">

![Figure 1.56 — Checking the Doomsday Server VM network configuration](VulnhubDoomsday-evidence/figure-56.jpg)

**Figure 1.56: Checking the Doomsday Server VM network configuration**

</div>

**Action performed:**

Checking the Doomsday Server VM network configuration.

**Detailed explanation and observation:**

The practical work is validating the network setup and collecting traffic. The Doomsday Server's VM information is filtered to inspect its network adapter settings. This helps verify that the appliance is attached to the intended virtual network.

Observation and significance: The VBoxManage showvminfo output is filtered for network-adapter details. It is used to inspect the Doomsday Server's adapter configuration. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 57

<div align="center">
  
![Figure 1.57 — Checking the Control Server VM network configuration](VulnhubDoomsday-evidence/figure-57.jpg)

**Figure 1.57: Checking the Control Server VM network configuration**

</div>

**Action performed:**

Checking the Control Server VM network configuration.

**Detailed explanation and observation:**

The practical work is validating the network setup and collecting traffic. The same network-adapter inspection is performed for the Control Server. Comparing both configurations helps determine whether the appliances are attached consistently.

Observation and significance: The command checks the Control Server's network-adapter details. This allows the two appliance configurations to be compared. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 58

<div align="center">

![Figure 1.58 — Listing VirtualBox host-only interfaces](VulnhubDoomsday-evidence/figure-58.png)

**Figure 1.58: Listing VirtualBox host-only interfaces**

</div>

**Action performed:**

Listing VirtualBox host-only interfaces.

**Detailed explanation and observation:**

The practical work is validating the network setup and collecting traffic. The host-only interface listing provides details about the host-side virtual network adapter. It helps verify the network name and IP configuration used by the lab.

Observation and significance: VBoxManage list hostonlyifs displays the host-only network interfaces and their configuration, including the network address information. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 59

<div align="center">

![Figure 1.59 — Reviewing the VirtualBox DHCP server configuration](VulnhubDoomsday-evidence/figure-59.png)

**Figure 1.59: Reviewing the VirtualBox DHCP server configuration**

</div>

**Action performed:**

Reviewing the VirtualBox DHCP server configuration.

**Detailed explanation and observation:**

The practical work is validating the network setup and collecting traffic. The DHCP server information is reviewed to understand the address pool and host-only network settings. This can help explain how virtual machines obtain their IP addresses.

Observation and significance: The DHCP server listing shows the host-only network's DHCP configuration and address range. This helps verify how addresses are assigned on the lab network. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 60

<div align="center">

![Figure 1.60 — Reviewing the host-only network adapter details](VulnhubDoomsday-evidence/figure-60.jpg)

**Figure 1.60: Reviewing the host-only network adapter details**

</div>

**Action performed:**

Reviewing the host-only network adapter details.

**Detailed explanation and observation:**

The practical work is validating the network setup and collecting traffic. Further VirtualBox output records host-only network and DHCP configuration details. These details help troubleshoot address assignment and distinguish the relevant virtual network adapters.

Observation and significance: The screenshot continues the VirtualBox host-only interface inspection and records the adapter configuration used by the lab machines. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---


## Stage I — Reviewing captured traffic and final observations

### Evidence 61

<div align="center">

![Figure 1.61 — Checking the DHCP server and assigned address information](VulnhubDoomsday-evidence/figure-61.png)

**Figure 1.61: Checking the DHCP server and assigned address information**

</div>

**Action performed:**

Checking the DHCP server and assigned address information.

**Detailed explanation and observation:**

The investigation is reviewing captured communication and confirming later responses. Tcpdump displays packet-level details involving the lab hosts. The output provides evidence of communication observed on eth1, including protocol and endpoint information.

Observation and significance: The output shows further DHCP configuration details for the host-only network, including the configured network and individual address information. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 62

<div align="center">

![Figure 1.62 — Inspecting captured traffic between Kali and the target](VulnhubDoomsday-evidence/figure-62.png)

**Figure 1.62: Inspecting captured traffic between Kali and the target**

</div>

**Action performed:**

Inspecting captured traffic between Kali and the target.

**Detailed explanation and observation:**

The investigation is reviewing captured communication and confirming later responses. The capture output is reviewed further to follow the exchange between Kali and the target. It helps correlate the earlier curl request with traffic observed on the interface.

Observation and significance: Tcpdump displays packet details involving the lab machines. The output includes traffic associated with HTTP requests and responses and supports analysis of the observed communication. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 63

<div align="center">

![Figure 1.63 — Continuing the packet-capture inspection](VulnhubDoomsday-evidence/figure-63.png)

**Figure 1.63: Continuing the packet-capture inspection**

</div>

**Action performed:**

Continuing the packet-capture inspection.

**Detailed explanation and observation:**

The investigation is reviewing captured communication and confirming later responses. The flag endpoint is requested again and its HTTP response is recorded. The repeated failure message shows that the result remained unsuccessful during this later check.

Observation and significance: The terminal shows further captured packets and their protocol details. This evidence continues the examination of traffic exchanged with the Doomsday Server. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 64

<div align="center">

![Figure 1.64 — Checking the final flag-page HTTP response](VulnhubDoomsday-evidence/figure-64.png)

**Figure 1.64: Checking the final flag-page HTTP response**

</div>

**Action performed:**

Checking the final flag-page HTTP response.

**Detailed explanation and observation:**

The investigation is reviewing captured communication and confirming later responses. The screenshot returns to the page source and shows countdown-page implementation details. This provides another record of the content served during the later investigation.

Observation and significance: The curl output shows the HTTP response from /flag.php and the failure message returned by the application. This confirms the page's response at this stage of testing. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 65

<div align="center">

![Figure 1.65 — Reviewing the Doomsday page source from the capture investigation](VulnhubDoomsday-evidence/figure-65.png)

**Figure 1.65: Reviewing the Doomsday page source from the capture investigation**

</div>

**Action performed:**

Reviewing the Doomsday page source from the capture investigation.

**Detailed explanation and observation:**

The investigation is reviewing captured communication and confirming later responses. The source output is inspected further, including countdown markup and resource references. It preserves the page structure for comparison with the browser display.

Observation and significance: The screenshot shows further page-source output, including the countdown-related markup and script reference. It supports the analysis of the web page's behaviour. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 66

<div align="center">

![Figure 1.66 — Inspecting the captured countdown-page content](VulnhubDoomsday-evidence/figure-66.png)

**Figure 1.66: Inspecting the captured countdown-page content**

</div>

**Action performed:**

Inspecting the captured countdown-page content.

**Detailed explanation and observation:**

The investigation is reviewing captured communication and confirming later responses. Arping is used once more to test the Control Server's local-link response. This repeat check determines whether an ARP response can still be observed later in the practical.

Observation and significance: The terminal output displays additional HTML and JavaScript-related content from the target page. This records the content inspected during the packet and web investigation. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 67

<div align="center">

![Figure 1.67 — Checking ARP replies from the Control Server again](VulnhubDoomsday-evidence/figure-67.png)

**Figure 1.67: Checking ARP replies from the Control Server again**

</div>

**Action performed:**

Checking ARP replies from the Control Server again.

**Detailed explanation and observation:**

The investigation is reviewing captured communication and confirming later responses. The flag endpoint is checked again. The same failure message is retained as the actual response; it must not be described as a successful flag capture.

Observation and significance: The arping output shows another successful local-link response from 192.168.56.107. It provides a final connectivity check in this sequence. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 68

<div align="center">

![Figure 1.68 — Confirming the flag-page failure response again](VulnhubDoomsday-evidence/figure-68.png)

**Figure 1.68: Confirming the flag-page failure response again**

</div>

**Action performed:**

Confirming the flag-page failure response again.

**Detailed explanation and observation:**

The investigation is reviewing captured communication and confirming later responses. Tcpdump filters ARP traffic involving both 192.168.56.105 and 192.168.56.107. Monitoring both addresses makes it possible to observe address-resolution activity for the two target machines together.

Observation and significance: The curl request again returns the message that the Doomsday Device has gone off. This is retained as a repeated observation, not presented as a successful flag retrieval. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 69

<div align="center">

![Figure 1.69 — Capturing ARP traffic involving both target addresses](VulnhubDoomsday-evidence/figure-69.png)

**Figure 1.69: Capturing ARP traffic involving both target addresses**

</div>

**Action performed:**

Capturing ARP traffic involving both target addresses.

**Detailed explanation and observation:**

The investigation is reviewing captured communication and confirming later responses. The verbose curl request connects to port 30109 and displays the service response. The version message and invalid response-header warning indicate that the response is not a normal valid HTTP response. This is protocol-identification evidence, not proof of a vulnerability.

Observation and significance: Tcpdump listens for ARP traffic involving 192.168.56.105 and 192.168.56.107. The output records address-resolution requests and replies on the lab interface. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

### Evidence 70

<div align="center">

![Figure 1.70 — Testing the version response on port 30109 with verbose curl](VulnhubDoomsday-evidence/figure-70.png)

**Figure 1.70: Testing the version response on port 30109 with verbose curl**

</div>

**Action performed:**

Testing the version response on port 30109 with verbose curl.

**Detailed explanation and observation:**

The investigation is reviewing captured communication and confirming later responses. The final screenshot records the verbose connection test to port 30109 and its returned message. It closes this evidence sequence by preserving the behaviour observed during the final check.

Observation and significance: The verbose curl output shows the connection attempt and the service's response, including 'Verison Out Of Date' and an invalid response-header message. This records the exact behaviour observed when probing the service. This is recorded as the result visible in the evidence. It is important to distinguish an observation from a conclusion: for example, a responding host does not automatically mean that a particular service is vulnerable, and a service banner does not prove that an exploit is available. The next evidence item continues the practical investigation in the order shown in the supplied document.

---

## 4. Conclusion

The evidence records the setup of the Doomsday CTF virtual machines, network checks, service and directory enumeration, inspection of the web application, testing of the login and exposed services, and packet-capture analysis. The web server responded during the investigation, while the flag page returned a failure message stating that the Doomsday Device had gone off. The screenshots therefore document the investigation and its observed results; they do not demonstrate successful completion of the CTF.


