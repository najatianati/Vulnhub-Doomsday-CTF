# VulnHub Doomsday Device – Week 9 CTF Report

## 1. Introduction

This report presents my practical investigation of the Doomsday Device virtual machine from VulnHub. The main objective was to identify the services exposed by the target, discover hidden information, recover eight flags and obtain root-level access. Rather than treating each flag as an independent task, I followed the clues in the order they were discovered. This allowed the information recovered at one stage to guide the next stage of the investigation.

The assessment started with identifying the target and enumerating its network services. The results showed that several services were available for further testing, including multiple web services and FTP. I then examined web directories, HTML source code, encoded messages and files exposed by the applications. When these methods revealed additional clues, I used packet analysis, document inspection and password recovery to continue the investigation.

Later stages involved analysing image metadata, recovering credentials, accessing the target through SSH and investigating the privileges available to the compromised account. The final objective was to verify that the privilege escalation was successful by reading the protected root flag.

Each investigation figure explains the purpose of the action, the important result and its relevance to the following stage. The report includes explanations for the lab setup, target discovery and investigation screenshots to show how the evidence supports each stage. The target address used throughout the assessment was `192.168.56.106`, and the Kali address was `192.168.56.103`.

## 2. Tools used

- VirtualBox and Kali Linux for the isolated lab.
- Nmap and Gobuster for network and web enumeration.
- Curl, wget and browser tools for retrieving web content.
- Tshark and capinfos for packet capture analysis.
- Strings, grep, file and ExifTool for file inspection.
- Hydra, fcrackzip and John the Ripper for password recovery.
- Burp Suite for HTTP request testing.
- FTP, SSH and Netcat for access and privilege escalation.

## 3. Investigation and evidence

### 3.1 Lab setup and target discovery

<p align="center"><strong>Figure 3.1.1: VulnHub target page</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/01-lab-setup/evidence-001.png" alt="Figure 3.1.1: VulnHub target page" width="850"></p>

The VulnHub page shows the Doomsday Device virtual machine selected for this assessment. This is the starting point of the lab because it identifies the target that will be downloaded and tested. I used the provided virtual machine as the system under investigation.

<p align="center"><strong>Figure 3.1.2: RAR download</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/01-lab-setup/evidence-002.png" alt="Figure 3.1.2: RAR download" width="850"></p>

The browser download history shows the Doomsday_Device RAR archive being downloaded. I downloaded this archive because it contains the virtual machine needed for the practical assessment. The download progress also shows that the target was obtained before the installation and network configuration steps.

<p align="center"><strong>Figure 3.1.3: Downloaded archive</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/01-lab-setup/evidence-003.png" alt="Figure 3.1.3: Downloaded archive" width="850"></p>

The file explorer shows the downloaded Doomsday_Device archive stored on the host computer. I checked that the archive was available locally before extracting it. This confirms that the downloaded file could be used for the next stage of preparing the virtual machine.

<p align="center"><strong>Figure 3.1.4: Extracting the archive</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/01-lab-setup/evidence-004.png" alt="Figure 3.1.4: Extracting the archive" width="850"></p>

The extraction window shows the contents of the downloaded archive being copied to a local folder. I extracted the archive to obtain the virtual machine appliance inside it. This step is necessary because the compressed RAR file cannot be used directly as the target virtual machine in VirtualBox.

<p align="center"><strong>Figure 3.1.5: Extracted OVA file</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/01-lab-setup/evidence-005.png" alt="Figure 3.1.5: Extracted OVA file" width="850"></p>

The extracted folder contains the Doomsday_Device Open Virtualization Format appliance. This confirms that the archive extraction produced a virtual machine file that can be imported into VirtualBox. The extracted appliance is the target used for the remaining investigation.

<p align="center"><strong>Figure 3.1.6: Doomsday network adapter</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/01-lab-setup/evidence-006.png" alt="Figure 3.1.6: Doomsday network adapter" width="850"></p>

The VirtualBox network settings show that the Doomsday Device network adapter is enabled and attached to the Host-only Adapter. I selected this network type so that the target could communicate with Kali on the isolated lab network. This configuration is important because the later discovery and scanning steps depend on both machines being able to reach each other.

<p align="center"><strong>Figure 3.1.7: Kali network adapter</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/01-lab-setup/evidence-007.png" alt="Figure 3.1.7: Kali network adapter" width="850"></p>

The Kali Linux network settings show that its adapter is also connected to the VirtualBox Host-only Adapter. Using the same host-only network for Kali and the target allows them to communicate directly during the assessment. This configuration supports the IP address check and ARP discovery performed after both machines are running.

<p align="center"><strong>Figure 3.1.8: Target boot screen</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/01-lab-setup/evidence-008.png" alt="Figure 3.1.8: Target boot screen" width="850"></p>

The Doomsday Device virtual machine has been started and its console is visible in VirtualBox. This shows that the imported target is running and ready for network discovery. I did not need to log in through this console at this stage because the investigation continues from the Kali machine.

### 3.2 Flag 1 – Hidden homepage message

**Recorded flag:** `8CAF9C64F9D1181206FEC7F40A7524B3`

<p align="center"><strong>Figure 3.2.1: Kali IP address</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/02-flag-1/evidence-009.png" alt="Figure 3.2.1: Kali IP address" width="850"></p>

The ip -br addr output shows the Kali host-only interface and its address, 192.168.56.103/24. This confirms the attacking machine is on the correct subnet. The `/24` prefix also shows the network range in which the target should be reachable. Establishing this first avoids confusing the host-only interface with another network interface.

<p align="center"><strong>Figure 3.2.2: ARP target discovery</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/02-flag-1/evidence-010.png" alt="Figure 3.2.2: ARP target discovery" width="850"></p>

The ARP scan identifies the live target as 192.168.56.106. I used this address for the remaining investigation. The discovered address is on the same subnet as Kali, so the result provides a reliable starting point for the port scan. The ARP result identifies a host, but it does not yet explain which services are running.

<p align="center"><strong>Figure 3.2.3: Full TCP port scan</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/02-flag-1/evidence-011.png" alt="Figure 3.2.3: Full TCP port scan" width="850"></p>

The Nmap scan checks all TCP ports rather than only the default ports. It identifies FTP, SSH, HTTP and the additional web services that need further inspection. Scanning the full port range matters because the target exposes services on non-standard ports. These findings explain why the later web enumeration includes ports other than port 80.

<p align="center"><strong>Figure 3.2.4: Service version scan</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/02-flag-1/evidence-012.png" alt="Figure 3.2.4: Service version scan" width="850"></p>

The follow-up Nmap scan checks the services on ports 21, 22, 80, 18888 and 65533. The service information helps me choose what to investigate next. This more focused scan provides information about the software behind each service. Knowing the service type helps distinguish the standard web server from the other web applications and guides the next requests.

<p align="center"><strong>Figure 3.2.5: Web homepage</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/02-flag-1/evidence-013.png" alt="Figure 3.2.5: Web homepage" width="850"></p>

Opening the web server shows an under-construction page. The visible content does not contain the first flag, so I inspected the source. The page appears ordinary when viewed in the browser, but that does not mean the server has no useful information. Checking the source is a logical next step because HTML comments are not shown in the rendered page.

<p align="center"><strong>Figure 3.2.6: Initial web path response</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/02-flag-1/evidence-014.png" alt="Figure 3.2.6: Initial web path response" width="850"></p>

The requested path returns a 404 response. This shows that guessing a path without evidence does not immediately reveal useful content. A 404 response means that the requested resource was not found at that location. It is useful to record this result because it prevents treating an invalid path as a successful discovery.

<p align="center"><strong>Figure 3.2.7: Checking the HTTP response</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/02-flag-1/evidence-015.png" alt="Figure 3.2.7: Checking the HTTP response" width="850"></p>

The curl output confirms the HTTP 404 response. I checked the response directly from the terminal to distinguish the server response from a browser display issue. Using curl makes it possible to inspect the response without relying on the browser. The result confirms that the server itself returned the error, so the next step is to examine a known valid page.

<p align="center"><strong>Figure 3.2.8: Reading the response with less</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/02-flag-1/evidence-016.png" alt="Figure 3.2.8: Reading the response with less" width="850"></p>

The response is displayed in the terminal for closer inspection. This makes it easier to read the returned content and identify any useful clues. Displaying the response in a terminal makes it easier to review its structure and search for unexpected content. This is particularly helpful when a browser presents only the rendered output.

<p align="center"><strong>Figure 3.2.9: Saving the homepage source</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/02-flag-1/evidence-017.png" alt="Figure 3.2.9: Saving the homepage source" width="850"></p>

The curl command saves the homepage HTML locally. Keeping a local copy makes it easier to inspect the source repeatedly. Saving the response also means that the same evidence can be searched without repeatedly requesting the page. The local HTML becomes the input for the subsequent source inspection.

<p align="center"><strong>Figure 3.2.10: Inspecting the HTML source</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/02-flag-1/evidence-018.png" alt="Figure 3.2.10: Inspecting the HTML source" width="850"></p>

The cat command displays the downloaded HTML. I looked for content that was hidden from the rendered homepage. The source view includes markup and comments that the browser normally hides. I therefore examined the raw file rather than assuming the visible homepage was the complete response.

<p align="center"><strong>Figure 3.2.11: Long HTML comment</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/02-flag-1/evidence-019.png" alt="Figure 3.2.11: Long HTML comment" width="850"></p>

The source contains a long encoded HTML comment. This is important because comments are not normally displayed to website visitors. The unusual length and encoded appearance of the comment distinguish it from ordinary developer notes. This provides a specific clue to investigate rather than guessing unrelated directories.

<p align="center"><strong>Figure 3.2.12: Finding the comment with grep</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/02-flag-1/evidence-020.png" alt="Figure 3.2.12: Finding the comment with grep" width="850"></p>

The grep output isolates the comment in the HTML. This reduces the amount of source text I need to inspect. Isolating the comment makes it easier to copy the encoded data accurately. It also demonstrates that the interesting information came from the downloaded homepage source.

<p align="center"><strong>Figure 3.2.13: Base64 decoding</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/02-flag-1/evidence-021.png" alt="Figure 3.2.13: Base64 decoding" width="850"></p>

The encoded comment is passed through a Base64 decoder. The decoded output still contains another representation, so the decoding process is not finished yet. Base64 decoding changes the representation of the comment, but the result is not yet ordinary prose. The remaining symbols suggest that a second decoding stage is needed.

<p align="center"><strong>Figure 3.2.14: Morse code decoding and Flag 1</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/02-flag-1/evidence-022.png" alt="Figure 3.2.14: Morse code decoding and Flag 1" width="850"></p>

The Python decoding step converts the Morse-style output into readable text. The resulting message contains Flag 1. This completes the two-stage decoding process. The readable result establishes that the first flag was hidden in the homepage source rather than in the visible web content.

### 3.3 Flag 2 – Hidden directory and follow-up enumeration

**Recorded flag:** `0a9025f72493da059a26db3acb0e2c42`

<p align="center"><strong>Figure 3.3.1: Enumerating port 65533</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/03-flag-2/evidence-023.png" alt="Figure 3.3.1: Enumerating port 65533" width="850"></p>

Gobuster checks for hidden directories on the web service running on port 65533. The output identifies the secret path to investigate. Directory enumeration is important here because the service uses an uncommon port and its hidden content is not linked from the main page. The discovered path gives a concrete location to request directly.

<p align="center"><strong>Figure 3.3.2: Reading the secret directory and Flag 2</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/03-flag-2/evidence-024.png" alt="Figure 3.3.2: Reading the secret directory and Flag 2" width="850"></p>

The curl request displays the response from the discovered secret directory. The flag is visible in the returned HTML, confirming the directory enumeration result. The response verifies that the path identified by Gobuster contains the expected flag. This is stronger evidence than a directory listing alone because the actual flag content is returned.

<p align="center"><strong>Figure 3.3.3: Enumerating port 80</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/03-flag-2/evidence-025.png" alt="Figure 3.3.3: Enumerating port 80" width="850"></p>

Gobuster is run against the main web server. The output provides additional directories to investigate after recovering the second flag. The main web server can have different content from the service on port 65533. Enumerating it separately reveals other paths that are relevant to the investigation after Flag 2.

<p align="center"><strong>Figure 3.3.4: Testing network reachability</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/03-flag-2/evidence-026.png" alt="Figure 3.3.4: Testing network reachability" width="850"></p>

The ping command checks whether the target responds on the lab network. This confirms basic connectivity before continuing with the next web requests. The reachability check is useful before continuing because a failed request could otherwise be mistaken for a missing resource. A response confirms that the target is still accessible on the lab network.

<p align="center"><strong>Figure 3.3.5: Checking the nick directory headers</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/03-flag-2/evidence-027.png" alt="Figure 3.3.5: Checking the nick directory headers" width="850"></p>

The curl header request checks how the nick directory responds. This helps determine whether the directory exists and whether the server redirects or returns content. Checking the response headers is a quick way to determine how the server handles the directory request. The result helps decide whether to inspect the response body or follow a redirect.

<p align="center"><strong>Figure 3.3.6: Inspecting the nick directory HTML</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/03-flag-2/evidence-028.png" alt="Figure 3.3.6: Inspecting the nick directory HTML" width="850"></p>

The HTML response from the nick directory is displayed. I examined the page source for file references that could lead to further evidence. The raw HTML is more useful than the rendered page when the objective is to identify linked files. This inspection leads towards the farewell text and the packet capture used in the next stage.

<p align="center"><strong>Figure 3.3.7: Saving and reading the nick page</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/03-flag-2/evidence-029.png" alt="Figure 3.3.7: Saving and reading the nick page" width="850"></p>

The nick page is saved locally and then read from the terminal. This makes the file references easier to inspect and preserve. Keeping the page locally makes it easier to search the references and document the source of the clues. It also provides a clear link between the web enumeration and the file downloads.

<p align="center"><strong>Figure 3.3.8: Reading farewell.txt</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/03-flag-2/evidence-030.png" alt="Figure 3.3.8: Reading farewell.txt" width="850"></p>

The farewell text file contains a clue that leads to the packet capture investigation. I used this clue to continue following the target story. The farewell message provides context for the next investigation rather than simply revealing a flag. Its reference to network-related evidence explains why the packet capture was downloaded and examined.

<p align="center"><strong>Figure 3.3.9: Downloading nick.pcap</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/03-flag-2/evidence-031.png" alt="Figure 3.3.9: Downloading nick.pcap" width="850"></p>

The wget command downloads the packet capture file from the nick directory. The local copy can then be analysed with packet inspection tools. Downloading the capture locally allows repeated analysis without depending on the web service. The file becomes an important source of information about the target’s earlier network activity.

<p align="center"><strong>Figure 3.3.10: Confirming the packet capture file</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/03-flag-2/evidence-032.png" alt="Figure 3.3.10: Confirming the packet capture file" width="850"></p>

The ls output confirms that nick.pcap exists in the working directory. This verifies the download before running packet analysis. The listing confirms that the expected file was saved under the correct name. This prevents later analysis from accidentally using an empty or incorrectly downloaded file.

<p align="center"><strong>Figure 3.3.11: Inspecting capture metadata</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/03-flag-2/evidence-033.png" alt="Figure 3.3.11: Inspecting capture metadata" width="850"></p>

The capinfos command displays information about the capture file. This confirms the file is readable and provides basic details about its packet contents. Capture metadata helps establish that the file contains network traffic and can be parsed by analysis tools. It is a preliminary check before filtering individual protocols.

<p align="center"><strong>Figure 3.3.12: Extracting packet information</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/03-flag-2/evidence-034.png" alt="Figure 3.3.12: Extracting packet information" width="850"></p>

The tshark output shows network traffic from the capture. I used it to identify relevant protocols and recover information transferred over the network. Reviewing the traffic gives a broader view of the protocols present in the capture. The useful traffic can then be narrowed down to the FTP-related activity that contains the next clues.

<p align="center"><strong>Figure 3.3.13: Enumerating the Koken web service</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/03-flag-2/evidence-035.png" alt="Figure 3.3.13: Enumerating the Koken web service" width="850"></p>

Gobuster is run against the web service on port 18888. This identifies paths associated with the Koken application and its content. The service on port 18888 is investigated independently because it runs a separate web application. Its paths and returned content help connect the network clues with the Koken application.

<p align="center"><strong>Figure 3.3.14: Inspecting Koken source output</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/03-flag-2/evidence-036.png" alt="Figure 3.3.14: Inspecting Koken source output" width="850"></p>

The terminal displays content returned by the Koken service. I checked this output for references to user profiles and files. Reviewing the returned content in the terminal allows raw links and references to be examined. This is useful when the application contains information that is not immediately obvious in the browser.

<p align="center"><strong>Figure 3.3.15: Investigating Angela references</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/03-flag-2/evidence-037.png" alt="Figure 3.3.15: Investigating Angela references" width="850"></p>

The web response is inspected for references associated with Angela. This helps connect the web content to the clues found elsewhere in the lab. Angela’s name is important because it reappears in later files and application content. Keeping track of this connection helps explain why her profile and related metadata are examined later.

<p align="center"><strong>Figure 3.3.16: Reviewing further Koken output</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/03-flag-2/evidence-038.png" alt="Figure 3.3.16: Reviewing further Koken output" width="850"></p>

Additional Koken output is displayed to continue checking the application content. This preserves the investigation trail rather than assuming the first result was complete. The additional output is checked to avoid overlooking relevant links or user information. This provides continuity between the Koken enumeration and the packet analysis.

<p align="center"><strong>Figure 3.3.17: Filtering FTP data packets</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/03-flag-2/evidence-039.png" alt="Figure 3.3.17: Filtering FTP data packets" width="850"></p>

The tshark filter focuses on FTP data in the packet capture. This is useful because transferred files can reveal more than the FTP command channel alone. Filtering FTP data traffic reduces the amount of unrelated information that must be inspected. It focuses the analysis on transferred content, where filenames and file contents may be recoverable.

<p align="center"><strong>Figure 3.3.18: Reviewing packet output</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/03-flag-2/evidence-040.png" alt="Figure 3.3.18: Reviewing packet output" width="850"></p>

The packet listing shows the network traffic being inspected. I compared the relevant packets to understand what files and commands were involved. The packet list provides context about the sequence of FTP communication. Reviewing it helps distinguish the control traffic from the data transfers that contain useful evidence.

<p align="center"><strong>Figure 3.3.19: Examining additional packet records</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/03-flag-2/evidence-041.png" alt="Figure 3.3.19: Examining additional packet records" width="850"></p>

The next packet listing continues the inspection of the capture. This helps confirm that the interesting data belongs to the same FTP activity. Comparing the related records helps confirm that the traffic belongs to the same investigation. This reduces the risk of attributing unrelated packet data to the clue being followed.

<p align="center"><strong>Figure 3.3.20: Identifying the relevant packet content</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/03-flag-2/evidence-042.png" alt="Figure 3.3.20: Identifying the relevant packet content" width="850"></p>

The packet analysis output is narrowed down to the useful traffic. This supports the decision to inspect the recovered files directly. Narrowing the packet selection makes the subsequent file extraction more focused. The result supports moving from general traffic inspection to examining the actual recovered files.

<p align="center"><strong>Figure 3.3.21: Listing recovered FTP files</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/03-flag-2/evidence-043.png" alt="Figure 3.3.21: Listing recovered FTP files" width="850"></p>

The ls command shows the files obtained from the FTP data. This confirms which files were available for the next stage of analysis. The recovered file listing confirms that the FTP traffic contained usable file data. Examining the files directly is more reliable than trying to infer their meaning from packet headers alone.

<p align="center"><strong>Figure 3.3.22: Reading new_identity</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/03-flag-2/evidence-044.png" alt="Figure 3.3.22: Reading new_identity" width="850"></p>

The cat command displays the contents of the recovered new_identity file. This provides a direct clue from the transferred FTP data. Reading the file in plain text reveals the clue contained in the transfer. This connects the packet capture to the next stage of the investigation and preserves the original evidence trail.

<p align="center"><strong>Figure 3.3.23: Inspecting the identity file in hexadecimal</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/03-flag-2/evidence-045.png" alt="Figure 3.3.23: Inspecting the identity file in hexadecimal" width="850"></p>

The hex dump shows the raw contents of the recovered file. This is useful for checking whether the file contains hidden bytes or formatting not obvious in plain text. A hexadecimal view is useful because it shows the actual byte representation of the file. This can reveal hidden characters or unusual formatting that a normal text display would not make obvious.

### 3.4 Flag 3 – Hidden Word document

**Recorded flag:** `50f1ff7bc72bb24c0082be83a8b8c497`

<p align="center"><strong>Figure 3.4.1: Web enumeration with file extensions</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/04-flag-3/evidence-046.png" alt="Figure 3.4.1: Web enumeration with file extensions" width="850"></p>

Gobuster is run with extension checks to locate files as well as directories. This is useful when the next clue is stored in a document rather than a normal web page. Adding extension checks changes the search from directory-only enumeration to looking for likely files. This is relevant because the next clue is stored in a document on the web server.

<p align="center"><strong>Figure 3.4.2: Checking FTP service scripts</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/04-flag-3/evidence-047.png" alt="Figure 3.4.2: Checking FTP service scripts" width="850"></p>

The Nmap FTP script scan checks the service for additional information. The result helps confirm the FTP service and whether further enumeration is worthwhile. The FTP script scan provides further information about the service rather than relying only on its open port. This helps establish which parts of the FTP service deserve closer inspection.

<p align="center"><strong>Figure 3.4.3: Finding the staff blog document</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/04-flag-3/evidence-048.png" alt="Figure 3.4.3: Finding the staff blog document" width="850"></p>

The curl request against port 80 reveals the staff blog path and document reference. This provides the location of the file used to recover the next flag. The staff blog is useful because it exposes a reference to a downloadable document. The file location becomes the next concrete lead for recovering the third flag.

<p align="center"><strong>Figure 3.4.4: Testing the document on port 65533</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/04-flag-3/evidence-049.png" alt="Figure 3.4.4: Testing the document on port 65533" width="850"></p>

The request on port 65533 returns a 404 response. This shows that the document is not available from that service and prevents using the wrong port. This negative result distinguishes the document’s location from the other web service. Testing the correct port is important because the same target address hosts different applications.

<p align="center"><strong>Figure 3.4.5: Checking the document on port 18888</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/04-flag-3/evidence-050.png" alt="Figure 3.4.5: Checking the document on port 18888" width="850"></p>

The response from port 18888 shows a redirect rather than the expected document. I therefore continued using the path that actually served the file. The redirect indicates that this service does not return the expected document directly. Recording this response helps explain why the investigation returned to the staff blog location.

<p align="center"><strong>Figure 3.4.6: Downloading CreedThoughts.doc</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/04-flag-3/evidence-051.png" alt="Figure 3.4.6: Downloading CreedThoughts.doc" width="850"></p>

The wget command downloads CreedThoughts.doc from the staff blog. The document is saved locally for file type and string analysis. Downloading the document provides a local copy that can be analysed with file inspection tools. The next task is to determine its actual format and how the hidden text is stored.

<p align="center"><strong>Figure 3.4.7: Confirming the downloaded document</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/04-flag-3/evidence-052.png" alt="Figure 3.4.7: Confirming the downloaded document" width="850"></p>

The ls output confirms that the Word document exists locally. This is a simple check before analysing the file contents. Confirming the file exists locally is a simple but necessary check before running analysis commands. It also records the exact filename used for the following steps.

<p align="center"><strong>Figure 3.4.8: Identifying the Word document format</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/04-flag-3/evidence-053.png" alt="Figure 3.4.8: Identifying the Word document format" width="850"></p>

The file command identifies the downloaded document format. This helps determine how the readable text may be stored inside the file. Identifying the document format helps choose an appropriate method for extracting readable content. A binary Word file should not be treated as ordinary text.

<p align="center"><strong>Figure 3.4.9: Rechecking the document type</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/04-flag-3/evidence-054.png" alt="Figure 3.4.9: Rechecking the document type" width="850"></p>

The file output is inspected again to confirm the document is not simply a plain text file. This supports using an appropriate strings extraction method. The second format check supports using a different strings option for the document. This is important because the text may be stored in Unicode rather than in a simple ASCII representation.

<p align="center"><strong>Figure 3.4.10: Extracting readable document text</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/04-flag-3/evidence-055.png" alt="Figure 3.4.10: Extracting readable document text" width="850"></p>

The strings -el command extracts little-endian Unicode text from the Word document. This reveals text that is not visible through a normal plain-text cat command. The `-el` option targets little-endian Unicode strings, which can reveal text missed by a default extraction. This is a useful example of adapting the analysis method to the file format.

<p align="center"><strong>Figure 3.4.11: Inspecting extracted Unicode document strings</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/04-flag-3/evidence-056.png" alt="Figure 3.4.11: Inspecting extracted Unicode document strings" width="850"></p>

The extracted Unicode strings contain the document clue. This confirms that the flag was embedded in the Word document content. The result demonstrates that useful information was embedded in the document rather than displayed through the website itself. This shows why downloading and analysing the file was necessary.

<p align="center"><strong>Figure 3.4.12: Recovering Flag 3 from additional document strings</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/04-flag-3/evidence-057.png" alt="Figure 3.4.12: Recovering Flag 3 from additional document strings" width="850"></p>

A further strings command is used to inspect the document output. This helps confirm the recovered content and provides another view of the embedded text. Checking the output again helps distinguish the relevant document text from other binary content. The additional view supports the reliability of the extracted result.

### 3.5 Flag 4 – FTP credential investigation and reminder

**Recorded flag:** `4955cbee5a6a5a48ce79624932bd1374`

<p align="center"><strong>Figure 3.5.1: Recovering FTP credential clues</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/05-flag-4/evidence-058.png" alt="Figure 3.5.1: Recovering FTP credential clues" width="850"></p>

The packet analysis shows FTP login information involving Creed. This provides the username needed for the password testing stage. The FTP traffic provides a username and authentication context for the next stage. Rather than guessing an account, I used the packet evidence to identify Creed as the relevant user.

<p align="center"><strong>Figure 3.5.2: Building the password candidate list</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/05-flag-4/evidence-059.png" alt="Figure 3.5.2: Building the password candidate list" width="850"></p>

The seq and sed commands generate a candidate password list. I used the clues from the capture rather than starting with an unrelated large wordlist. A targeted candidate list reduces unnecessary password attempts. The important point is that the candidates were based on clues already recovered from the investigation.

<p align="center"><strong>Figure 3.5.3: Checking the candidate list size</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/05-flag-4/evidence-060.png" alt="Figure 3.5.3: Checking the candidate list size" width="850"></p>

The wc output shows how many password candidates were generated. This confirms that the list was created and is ready for Hydra. The number of lines gives a quick indication of the size of the search space. This is useful for checking that the list is neither empty nor unexpectedly large before testing it.

<p align="center"><strong>Figure 3.5.4: Testing Creed FTP credentials</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/05-flag-4/evidence-061.png" alt="Figure 3.5.4: Testing Creed FTP credentials" width="850"></p>

Hydra tests the candidate passwords against FTP and reports a successful login. This provides working credentials for the Creed account. A successful Hydra result provides evidence that the candidate list contained a valid credential. The credential can then be checked by opening an actual FTP session rather than relying only on the automated output.

<p align="center"><strong>Figure 3.5.5: Logging in and downloading FTP files</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/05-flag-4/evidence-062.png" alt="Figure 3.5.5: Logging in and downloading FTP files" width="850"></p>

The FTP session lists the available files and downloads the reminder and archive. The successful login confirms the credential discovered by Hydra. Listing the remote directory shows what the recovered account can access. Downloading the files also demonstrates how valid credentials can expose further sensitive information.

<p align="center"><strong>Figure 3.5.6: Reading reminder.txt and Flag 5</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/05-flag-4/evidence-063.png" alt="Figure 3.5.6: Reading reminder.txt and Flag 5" width="850"></p>

The reminder file is displayed in the terminal and contains Flag 5. The archive remains available for the next investigation stage. The reminder file contains the fifth flag, while the archive provides a separate lead for the following stage. This is a good example of one authenticated service yielding more than one useful item.

### 3.6 Flag 5 – Archive and Koken database investigation

**Recorded flag:** `d2d1b5f66d0e00b35fe2bdee7ffcb398`

<p align="center"><strong>Figure 3.6.1: Confirming the downloaded archive</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/06-flag-5/evidence-064.png" alt="Figure 3.6.1: Confirming the downloaded archive" width="850"></p>

The ls output shows the downloaded archive file. This confirms that the FTP transfer completed before attempting to recover its contents. Checking the archive locally confirms that it is available for analysis. The next step is to recover its contents without assuming that the archive is unprotected.

<p align="center"><strong>Figure 3.6.2: Generating archive password candidates</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/06-flag-5/evidence-065.png" alt="Figure 3.6.2: Generating archive password candidates" width="850"></p>

The Python command builds a password candidate list from the available clues. This keeps the archive password testing focused on information already recovered. The password candidates are generated from known clue material instead of an arbitrary list. This makes the archive recovery process more focused and easier to justify in the report.

<p align="center"><strong>Figure 3.6.3: Cracking the ZIP password</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/06-flag-5/evidence-066.png" alt="Figure 3.6.3: Cracking the ZIP password" width="850"></p>

The fcrackzip command tests the candidate list against the archive. The output identifies a working password that allows the contents to be extracted. The successful password test explains how the protected archive was opened. It is important to distinguish recovering the password from actually verifying that the extracted content is readable.

<p align="center"><strong>Figure 3.6.4: Extracting the email from the archive</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/06-flag-5/evidence-067.png" alt="Figure 3.6.4: Extracting the email from the archive" width="850"></p>

The unzip command extracts the archive and reveals an email file. The successful extraction confirms the archive password was correct. Successful extraction verifies that the password was correct and reveals the next evidence file. The email becomes the source for the subsequent Michael and Angela clues.

<p align="center"><strong>Figure 3.6.5: Reading the email clue</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/06-flag-5/evidence-068.png" alt="Figure 3.6.5: Reading the email clue" width="850"></p>

The email is displayed with cat. It provides clues related to Michael, Angela and the next part of the investigation. The email connects several pieces of information that were previously discovered separately. Reading it in context helps explain why the investigation returns to the Koken application.

<p align="center"><strong>Figure 3.6.6: Reviewing the Angela-related candidate list</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/06-flag-5/evidence-069.png" alt="Figure 3.6.6: Reviewing the Angela-related candidate list" width="850"></p>

The terminal displays a list of names associated with Angela. I used these names as clue material for the Koken login investigation. The list is retained because the names provide potential account or password clue material. It also documents the reasoning behind the next authentication tests.

<p align="center"><strong>Figure 3.6.7: Checking Angela profile information</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/06-flag-5/evidence-070.png" alt="Figure 3.6.7: Checking Angela profile information" width="850"></p>

The curl request retrieves Angela-related metadata from the Koken service. This helps connect the account information to the available clues. The profile metadata provides a way to compare the names found in the email with actual application information. This helps narrow the investigation to relevant values.

<p align="center"><strong>Figure 3.6.8: Filtering Angela metadata</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/06-flag-5/evidence-071.png" alt="Figure 3.6.8: Filtering Angela metadata" width="850"></p>

The curl output is filtered to isolate Angela-related information. This reduces the amount of HTML and makes the relevant values easier to compare. Filtering the response makes it easier to identify the relevant profile fields. This is more efficient than manually reviewing a large amount of unrelated HTML.

<p align="center"><strong>Figure 3.6.9: Inspecting the metadata values</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/06-flag-5/evidence-072.png" alt="Figure 3.6.9: Inspecting the metadata values" width="850"></p>

The terminal displays the relevant metadata lines. I checked these values for information that could help with the login and content discovery. The selected metadata values are checked against the previously recovered clues. This supports the next step of inspecting how the application handles authentication.

<p align="center"><strong>Figure 3.6.10: Finding the Koken JavaScript file</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/06-flag-5/evidence-073.png" alt="Figure 3.6.10: Finding the Koken JavaScript file" width="850"></p>

The curl and wget commands identify and download the Koken JavaScript file. This allows the client-side login behaviour to be inspected locally. Downloading the JavaScript provides a local copy of the application logic for inspection. Client-side files can reveal request structure even though they do not replace server-side validation.

<p align="center"><strong>Figure 3.6.11: Reading the downloaded JavaScript</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/06-flag-5/evidence-074.png" alt="Figure 3.6.11: Reading the downloaded JavaScript" width="850"></p>

The terminal displays the downloaded JavaScript source. I examined it to understand how the Koken application handles login and requests. Reading the source helps identify functions and endpoints used by the application. This information is useful when examining login requests and possible application weaknesses.

<p align="center"><strong>Figure 3.6.12: Searching JavaScript and exploit information</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/06-flag-5/evidence-075.png" alt="Figure 3.6.12: Searching JavaScript and exploit information" width="850"></p>

The source is searched for login-related functions and Searchsploit identifies a Koken arbitrary file upload issue. This links the application version to a relevant weakness. The combination of source inspection and exploit research connects the application behaviour to a potentially relevant weakness. The exploit information is treated as a lead that still needs to be tested on the lab target.

<p align="center"><strong>Figure 3.6.13: Inspecting the Searchsploit result</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/06-flag-5/evidence-076.png" alt="Figure 3.6.13: Inspecting the Searchsploit result" width="850"></p>

The Searchsploit output provides the exploit entry and its local path. I checked the entry before attempting to use the upload weakness. Checking the exploit entry before testing it helps establish that the identified weakness is relevant to the application being investigated. The local path also records where the reference was obtained.

<p align="center"><strong>Figure 3.6.14: Preparing the PHP upload test</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/06-flag-5/evidence-077.png" alt="Figure 3.6.14: Preparing the PHP upload test" width="850"></p>

The terminal creates and reads a small PHP file disguised with an image-style extension. This is the test file used to check whether uploaded PHP content is executed. The small test file is used to determine whether the application accepts and executes server-side code. A minimal test is useful because it isolates the upload behaviour from other complications.

<p align="center"><strong>Figure 3.6.15: Reviewing the Koken API response</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/06-flag-5/evidence-078.png" alt="Figure 3.6.15: Reviewing the Koken API response" width="850"></p>

The curl output shows the Koken API response and its JSON content. This helps identify available application data and the file paths used by Koken. The JSON response reveals application information in a structured format. This makes it easier to identify paths and values that can be used to verify where the uploaded content is stored.

<p align="center"><strong>Figure 3.6.16: Executing the uploaded PHP test</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/06-flag-5/evidence-079.png" alt="Figure 3.6.16: Executing the uploaded PHP test" width="850"></p>

The request to the uploaded file returns the web-server user identity. This confirms that the uploaded PHP content is being executed by the server. The returned identity demonstrates that the uploaded file was processed by the server rather than merely stored as an image. This confirms the practical impact of the upload weakness within the lab.

<p align="center"><strong>Figure 3.6.17: Reading the Koken database configuration</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/06-flag-5/evidence-080.png" alt="Figure 3.6.17: Reading the Koken database configuration" width="850"></p>

The command output displays the database configuration, including connection settings. This provides the information needed to inspect the application database. Configuration information is sensitive because it may allow access to the application’s data store. The result explains how the investigation progressed from file execution to database inspection.

<p align="center"><strong>Figure 3.6.18: Listing Koken database tables</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/06-flag-5/evidence-081.png" alt="Figure 3.6.18: Listing Koken database tables" width="850"></p>

The database query output lists the Koken tables. I looked through the table names for content relevant to the flag and the application. Listing the tables establishes the structure of the database before attempting to identify the relevant records. This is a systematic way to avoid guessing where the flag might be stored.

<p align="center"><strong>Figure 3.6.19: Recovering the database flag</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/06-flag-5/evidence-082.png" alt="Figure 3.6.19: Recovering the database flag" width="850"></p>

The database query output displays the flag value. This confirms that the Koken database investigation produced the flag recorded for this stage. The database output confirms the flag value recorded in the report. It also shows that the application’s exposed configuration and database access had a direct impact on confidentiality.

<p align="center"><strong>Figure 3.6.20: Launching Burp Suite</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/06-flag-5/evidence-083.png" alt="Figure 3.6.20: Launching Burp Suite" width="850"></p>

The terminal shows Burp Suite starting. I used Burp to inspect and test the web login requests rather than relying only on browser behaviour. Burp Suite provides a way to observe and compare the actual HTTP requests. This is useful because a browser alone does not clearly show the submitted parameters or differences between responses.

<p align="center"><strong>Figure 3.6.21: Koken login page</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/06-flag-5/evidence-084.png" alt="Figure 3.6.21: Koken login page" width="850"></p>

The browser shows the Koken login form. This is the authentication point used for the next part of the investigation. The login form identifies the authentication interface being tested. It provides the starting point for examining how the application processes credentials.

<p align="center"><strong>Figure 3.6.22: Rechecking the login form</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/06-flag-5/evidence-085.png" alt="Figure 3.6.22: Rechecking the login form" width="850"></p>

The login page is displayed again before testing the request. This confirms the form and target application are still available. Reopening the form confirms that the same application endpoint is still available before request testing. This avoids interpreting a connection or page-loading issue as an authentication result.

<p align="center"><strong>Figure 3.6.23: Burp login request</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/06-flag-5/evidence-086.png" alt="Figure 3.6.23: Burp login request" width="850"></p>

Burp captures the Koken login request. This allows the submitted parameters and response to be examined directly. Capturing the request makes the login parameters visible and allows them to be tested consistently. This is important when comparing automated attempts with a manual verification.

<p align="center"><strong>Figure 3.6.24: Inspecting login parameters</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/06-flag-5/evidence-087.png" alt="Figure 3.6.24: Inspecting login parameters" width="850"></p>

The captured request is displayed with the login fields. I checked how the credentials are submitted before sending the request to Intruder. Understanding the request format is necessary before changing any values. The captured parameters show which fields are relevant to the authentication process.

<p align="center"><strong>Figure 3.6.25: Intruder password testing</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/06-flag-5/evidence-088.png" alt="Figure 3.6.25: Intruder password testing" width="850"></p>

Burp Intruder displays a set of password attempts and their response codes. The response differences help identify a candidate that may have authenticated successfully. The automated results are compared using response characteristics rather than assuming every request succeeded. Differences in status or length can indicate which candidate deserves closer inspection.

<p align="center"><strong>Figure 3.6.26: Reviewing Intruder results</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/06-flag-5/evidence-089.png" alt="Figure 3.6.26: Reviewing Intruder results" width="850"></p>

The Intruder result list is inspected more closely. I compared response length and status to identify the most promising login attempt. A closer comparison helps separate promising responses from ordinary failures. This narrows the next manual test and reduces the chance of relying on a false positive.

<p align="center"><strong>Figure 3.6.27: Testing the candidate in Repeater</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/06-flag-5/evidence-090.png" alt="Figure 3.6.27: Testing the candidate in Repeater" width="850"></p>

The request is sent to Repeater for a manual check. This lets me verify the selected candidate independently of the automated Intruder results. Manual verification in Repeater is useful because automated response differences can be misleading. The selected request can be reviewed in detail before proceeding to the application content.

<p align="center"><strong>Figure 3.6.28: Opening the Koken library</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/06-flag-5/evidence-091.png" alt="Figure 3.6.28: Opening the Koken library" width="850"></p>

The browser shows the Koken media library after the login investigation. Access to this page confirms that the application content is available for further inspection. Access to the library provides evidence that the application content can be inspected after the authentication stage. The next objective is to identify the specific media item containing the clue.

<p align="center"><strong>Figure 3.6.29: Inspecting the library content</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/06-flag-5/evidence-092.png" alt="Figure 3.6.29: Inspecting the library content" width="850"></p>

The Koken library displays the available media items and folders. I used this view to identify the image files relevant to the next flag. The library view helps connect the application account to the available image files. This leads directly to selecting the image that is examined in the next section.

### 3.7 Flag 6 – Koken media and hidden image clue

**Recorded flag:** `c9db6b7cad326cab2bcf0d2a26f7832d`

<p align="center"><strong>Figure 3.7.1: Reviewing the file request in Burp</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/07-flag-6/evidence-093.png" alt="Figure 3.7.1: Reviewing the file request in Burp" width="850"></p>

Burp displays the request and response for the selected Koken file. This helps connect the media library entry to the actual stored file path. Inspecting the file request helps establish the location of the media item. This is important because the file path can be used to retrieve the original image for offline analysis.

<p align="center"><strong>Figure 3.7.2: Downloading knockknock2.jpg</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/07-flag-6/evidence-094.png" alt="Figure 3.7.2: Downloading knockknock2.jpg" width="850"></p>

The wget command downloads the selected image from the target. The transfer output confirms the file was saved locally. Downloading the image allows the original file to be inspected rather than relying only on the browser display. This is necessary for metadata analysis.

<p align="center"><strong>Figure 3.7.3: Opening the image clue</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/07-flag-6/evidence-095.png" alt="Figure 3.7.3: Opening the image clue" width="850"></p>

The image displays a knock-knock joke with a KGB reference. I treated the image as a clue and checked its metadata for information that was not visible in the picture. The visible image provides a thematic clue, but it does not expose all the information stored in the file. This is why the investigation proceeds to metadata inspection.

<p align="center"><strong>Figure 3.7.4: Confirming the downloaded image</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/07-flag-6/evidence-096.png" alt="Figure 3.7.4: Confirming the downloaded image" width="850"></p>

The ls output confirms the image file exists locally. This verifies that the metadata tool will inspect the intended file. Checking the local file ensures that ExifTool is run against the intended image. It also confirms that the download completed successfully.

<p align="center"><strong>Figure 3.7.5: Extracting image metadata and Flag 7</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/07-flag-6/evidence-097.png" alt="Figure 3.7.5: Extracting image metadata and Flag 7" width="850"></p>

The exiftool output displays metadata from the image, including the hidden flag and a clue about the next access stage. This shows why checking metadata is important even when the image itself looks ordinary. The metadata result demonstrates that hidden information can be stored outside the visible image content. The flag and access clue provide a direct connection to the next stage of the investigation.

### 3.8 Flag 7 – SSH key recovery and access

**Recorded flag:** `76a2ecd19b04acb89b7fe8c3d83296df`

<p align="center"><strong>Figure 3.8.1: Checking the next access clue</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/08-flag-7/evidence-098.png" alt="Figure 3.8.1: Checking the next access clue" width="850"></p>

The terminal uses the recovered clue to test the next access stage and checks the relevant network service. The result indicates that SSH is available for the next step. The access clue is used to identify the next relevant service rather than continuing to enumerate unrelated ports. This provides the basis for testing the recovered SSH key.

<p align="center"><strong>Figure 3.8.2: Identifying Michael’s private key</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/08-flag-7/evidence-099.png" alt="Figure 3.8.2: Identifying Michael’s private key" width="850"></p>

The file command identifies the recovered Michael file as an RSA private key. The key header also shows that it is encrypted and requires a passphrase. Recognising the file as an encrypted private key changes the approach from ordinary file reading to key authentication and passphrase recovery. The encryption explains why the key cannot simply be used without additional information.

<p align="center"><strong>Figure 3.8.3: Setting private key permissions</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/08-flag-7/evidence-100.png" alt="Figure 3.8.3: Setting private key permissions" width="850"></p>

The chmod command restricts access to Michael’s private key. SSH requires private keys to have suitably restrictive permissions before using them. Restricting the file permissions prevents SSH from rejecting the key for being accessible to other users. This is a preparation step, not evidence that the key has already authenticated successfully.

<p align="center"><strong>Figure 3.8.4: Converting the key for John</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/08-flag-7/evidence-101.png" alt="Figure 3.8.4: Converting the key for John" width="850"></p>

The ssh2john command converts the encrypted key into a format John the Ripper can process. The output file contains the hash representation used for passphrase recovery. The conversion step does not decrypt the key itself. Instead, it produces a hash format that John can use to test possible passphrases.

<p align="center"><strong>Figure 3.8.5: Cracking the private key passphrase</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/08-flag-7/evidence-102.png" alt="Figure 3.8.5: Cracking the private key passphrase" width="850"></p>

John the Ripper tests the converted key hash against the rockyou wordlist. The output reports a recovered passphrase, which can be used to unlock the SSH key. The successful result shows that the key passphrase could be recovered from the supplied wordlist. The next step is to verify that the recovered key and passphrase work against the target.

<p align="center"><strong>Figure 3.8.6: Showing the recovered passphrase and key</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/08-flag-7/evidence-103.png" alt="Figure 3.8.6: Showing the recovered passphrase and key" width="850"></p>

The John show output confirms that one password was recovered. The terminal then displays the public-key information associated with the private key, supporting the SSH authentication setup. Displaying the recovered result provides a separate confirmation of the passphrase recovery. The key information also helps verify that the correct key is being prepared for the SSH login.

<p align="center"><strong>Figure 3.8.7: Logging in as Michael</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/08-flag-7/evidence-104.png" alt="Figure 3.8.7: Logging in as Michael" width="850"></p>

The SSH session opens as Michael using the recovered key and passphrase. The directory listing confirms that the session is on the target and provides the starting point for privilege escalation. The successful session demonstrates that the recovered key was valid for the account. Once inside, the investigation changes from remote enumeration to local privilege and file access checks.

### 3.9 Flag 8 – Final privilege escalation

**Recorded flag:** `ebadbecff2429a90287e1ed98960e3f6`

<p align="center"><strong>Figure 3.9.1: Checking Kali address and preparing defuse.sh</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/09-flag-8-root/evidence-105.png" alt="Figure 3.9.1: Checking Kali address and preparing defuse.sh" width="850"></p>

The ip -br addr output confirms the Kali address before preparing the defuse.sh script. This is important because the reverse shell must connect back to the correct attacker address. Confirming the address before the reverse connection reduces the chance of using an incorrect network interface. The script preparation is tied to the Kali host that will receive the connection.

<p align="center"><strong>Figure 3.9.2: Uploading defuse.sh through FTP</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/09-flag-8-root/evidence-106.png" alt="Figure 3.9.2: Uploading defuse.sh through FTP" width="850"></p>

The FTP session logs in as Creed, uploads defuse.sh and applies executable permissions. The directory listing confirms the script is present on the target. The upload confirms that Creed’s FTP access can be used to place the script on the target. The permission change is important because the script must be executable when invoked later.

<p align="center"><strong>Figure 3.9.3: Running the script with sudo</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/09-flag-8-root/evidence-107.png" alt="Figure 3.9.3: Running the script with sudo" width="850"></p>

The SSH session as Michael runs sudo /home/creed/defuse.sh. This uses the privilege escalation path documented in the source report and triggers the reverse connection. The command demonstrates that Michael can execute the script with elevated privileges. The resulting connection must still be checked on the listener to verify the effective access level.

<p align="center"><strong>Figure 3.9.4: Receiving root access and Flag 8</strong></p>

<p align="center"><img src="VulnhubDoomsday-evidence/09-flag-8-root/evidence-108.png" alt="Figure 3.9.4: Receiving root access and Flag 8" width="850"></p>

The netcat listener receives the reverse connection. The session reads /root/flag.txt and displays the final flag, confirming that root-level access was achieved. The final result verifies the success of the privilege escalation, not just the execution of the script. Reading the protected root flag is the strongest evidence that the assessment reached its final objective.

## 4. Privilege escalation summary

The final privilege escalation stage was supported by the following commands and results recorded in the original report:

```bash
sudo -l
ls -l /etc/vsftpd.conf
```

The FTP configuration was writable and `chmod_enable=NO` was changed to `chmod_enable=YES`. The `defuse.sh` script was uploaded through FTP as Creed and made executable:

```bash
chmod 755 defuse.sh
```

A listener was started on Kali:

```bash
nc -lvnp 54321
```

The script was then executed from Michael's SSH session:

```bash
sudo /home/creed/defuse.sh
```

Finally, the root flag was read:

```bash
cat /root/flag.txt
```

The listener output and the contents of `/root/flag.txt` are shown in Figure 3.9.4.

## 5. Flag summary

| Flag | Value |
|---|---|
| Flag 1 | `8CAF9C64F9D1181206FEC7F40A7524B3` |
| Flag 2 | `0a9025f72493da059a26db3acb0e2c42` |
| Flag 3 | `50f1ff7bc72bb24c0082be83a8b8c497` |
| Flag 4 | `4955cbee5a6a5a48ce79624932bd1374` |
| Flag 5 | `d2d1b5f66d0e00b35fe2bdee7ffcb398` |
| Flag 6 | `c9db6b7cad326cab2bcf0d2a26f7832d` |
| Flag 7 | `76a2ecd19b04acb89b7fe8c3d83296df` |
| Flag 8 | `ebadbecff2429a90287e1ed98960e3f6` |

## 6. Conclusion

The Doomsday Device investigation demonstrated how a series of apparently small clues can be combined to achieve a much larger objective. The initial enumeration identified several exposed services, but open ports alone were not enough to recover the flags. Each service needed to be examined in context, and the information found in one part of the target often explained what to investigate next.

The first stages showed the importance of inspecting content beyond what is visible in a browser. HTML comments, encoded messages and hidden directories revealed information that would have been missed by looking only at the homepage. Packet captures and document analysis then demonstrated that sensitive information can be recovered from stored or transferred files, even when it is not immediately readable. The archive and image investigations also showed that passwords, metadata and application files can contain clues that connect separate stages of an assessment.

The later stages highlighted the security impact of weak access controls. Recovered FTP credentials provided access to additional files, while the Koken application investigation demonstrated the consequences of unsafe file handling and exposed configuration information. The SSH key recovery provided a path to an authenticated user account, after which the sudo permission allowed the final privilege escalation. The root flag confirmed that the chain of findings resulted in full access to the target, rather than only a theoretical weakness.

From a defensive perspective, the findings support several improvements: remove sensitive information from publicly accessible files and comments, protect stored credentials and private keys, restrict file upload behaviour, prevent unnecessary exposure of application configuration, and apply the principle of least privilege to FTP and sudo access. These recommendations are based on the types of weaknesses observed in the lab, not on an additional remediation test.

Overall, the exercise reinforced the importance of systematic enumeration, careful evidence collection and verifying results at every stage. A failed request can be as useful as a successful one when it helps identify the correct service or path. Recording the screenshots and their explanations makes it possible to trace how the investigation progressed from the first network scan to the recovery of all eight flags and root access.




