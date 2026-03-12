# Wireshark-Network-Traffic-Analysis-Lab
Hands-on network traffic analysis using Wireshark  to capture DNS, HTTP, and ARP protocols. Demonstrates  plaintext data exposure and ARP poisoning attack vectors.  Built as part of cybersecurity home lab series.
# 🦈 Wireshark Network Traffic Analysis Lab

A hands-on network traffic analysis lab using Wireshark to capture, filter, and analyze real network protocols. This lab demonstrates how attackers can intercept unencrypted traffic and why secure protocols matter — directly applicable to CompTIA Security+ and Network+ exam objectives.

-----

## Lab Environment

|Component              |Details                       |
|-----------------------|------------------------------|
|**Analysis Tool**      |Wireshark (latest)            |
|**Platform**           |Windows Server 2022           |
|**Hypervisor**         |Proxmox VE                    |
|**Interface Monitored**|Ethernet (local network)      |
|**IP Addresses**       |Redacted (private lab network)|


> Note: All IP addresses and MAC addresses have been redacted from screenshots to protect lab network privacy.

-----

## Lab Objectives

- Install and configure Wireshark on Windows Server 2022
- Capture and analyze live network traffic across multiple protocols
- Use display filters to isolate specific traffic types
- Follow HTTP streams to demonstrate plaintext data exposure
- Analyze ARP traffic and understand ARP poisoning attacks
- Connect findings to real world attack techniques and Security+ exam topics

-----

## Security+ & Network+ Concepts Covered

|Concept             |Exam Topic             |Domain              |
|--------------------|-----------------------|--------------------|
|Packet Analysis     |Network attacks        |Security+ Domain 1.0|
|HTTP vs HTTPS       |Cryptography & PKI     |Security+ Domain 3.0|
|DNS Traffic Analysis|Network protocols      |Network+            |
|ARP & ARP Poisoning |Network attacks        |Security+ Domain 1.0|
|Man in the Middle   |Network attacks        |Security+ Domain 1.0|
|Protocol Analysis   |Network troubleshooting|Network+            |

-----

## Key Concepts Explained

### HTTP vs HTTPS

```
HTTP  (Port 80)  = Unencrypted 
                   All data visible in plaintext
                   Passwords, usernames, page content
                   all readable by anyone on network

HTTPS (Port 443) = Encrypted 
                   Data is scrambled with TLS
                   Wireshark cannot read contents
                   Industry standard for all websites
```

### What is ARP?

```
Address Resolution Protocol (ARP) maps
IP addresses to MAC addresses on a local network.

Normal ARP:
Device asks: "Who has IP 192.168.x.x?"
Device responds: "That's me, here's my MAC address"

ARP Poisoning Attack:
Attacker intercepts and lies:
"That IP is me!" → All traffic routes through attacker
Result: Man in the Middle (MitM) Attack
```

### What is DNS?

```
Domain Name System translates domain names
to IP addresses.

Example:
You type: google.com
DNS says: That's 142.250.80.46
Your computer connects to that IP

Attackers abuse DNS for:
- Data exfiltration (DNS tunneling)
- Command & Control communication
- Reconnaissance
```

-----

## Lab Phases

-----

### Phase 1 — Install Wireshark

**Objective:** Install Wireshark and Npcap packet capture driver on Windows Server 2022.

**Steps:**

1. Downloaded Wireshark Windows x64 installer from wireshark.org
1. Ran installer with default settings
1. Ensured **Npcap** was selected during installation (required for packet capture)
1. Launched Wireshark and confirmed network interfaces visible

**Result:**  Wireshark installed and network interfaces detected successfully.

-----

###  Phase 2 — Live Packet Capture

**Objective:** Capture live network traffic on the Ethernet interface.

**Steps:**

1. Selected the **Ethernet** interface (showed active traffic wave)
1. Double clicked to start live capture
1. Observed packets flowing in real time across multiple protocols
1. Confirmed capture was working with 500+ packets in seconds

**Wireshark Color Coding:**

|Color     |Traffic Type   |
|----------|---------------|
|Green     |TCP traffic    |
|Light Blue|DNS traffic    |
|Black     |Errors/problems|
|White     |General traffic|

**Result:**  Live packet capture confirmed working. 10,000+ packets captured.

-----

### Phase 3 — DNS Traffic Analysis

**Objective:** Filter and analyze DNS traffic to understand name resolution.

**Display Filter Used:**

```
dns
```

**What Was Captured:**

- Standard DNS query requests
- Standard DNS query responses
- Multiple domains being resolved
- UDP port 53 traffic confirmed

**Key Finding:**
DNS queries reveal which websites and services a device is communicating with even when the actual data is encrypted. This is why DNS over HTTPS (DoH) is increasingly important for privacy.

**Security+ Relevance:**

- DNS poisoning/spoofing attacks
- DNS tunneling for data exfiltration
- Monitoring DNS for indicators of compromise

**Result:**  232 DNS packets captured and analyzed successfully.

-----

###  Phase 4 — HTTP Traffic Analysis & Stream Follow

**Objective:** Capture unencrypted HTTP traffic and demonstrate plaintext data exposure.

**Display Filter Used:**

```
http
```

**Test Website Used:**

```
http://httpforever.com
```

**What Was Captured:**

```
GET / HTTP/1.1
Host: httpforever.com
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64)
Accept-Language: en-US

HTTP/1.1 200 OK
Server: nginx/1.18.0 (Ubuntu)
Content-Type: text/html
```

**HTTP Stream Analysis:**

Used **Follow → HTTP Stream** to view the complete conversation between browser and server. This revealed:

- Browser type and operating system
- Server software and version
- Complete page HTML source code
- All headers and metadata
- Security policy information

**Critical Security Finding:**

> All of this information was visible in **complete plaintext** to anyone monitoring the network. An attacker performing a Man-in-the-Middle attack on an HTTP connection would see everything — including login credentials on sites that don’t use HTTPS.

**Security+ Relevance:**

- Why HTTPS/TLS is required for all sensitive sites
- Man in the Middle attack mechanics
- Importance of certificate validation
- Network sniffing attacks

**Result:** HTTP traffic captured and full plaintext stream analyzed. Data exposure demonstrated.

-----

###  Phase 5 — ARP Traffic Analysis

**Objective:** Capture and analyze ARP traffic to understand local network communication and ARP poisoning attack vectors.

**Display Filter Used:**

```
arp
```

**What Was Captured:**

```
"Who has [IP]? Tell [IP]"     ← ARP Request
"[IP] is at [MAC address]"    ← ARP Reply
```

**Packet Count:** 922 ARP packets displayed out of 7,090 total

**ARP Poisoning Attack Explained:**

|Step|Normal ARP                    |ARP Poisoning                      |
|----|------------------------------|-----------------------------------|
|1   |Device asks for MAC of IP     |Device asks for MAC of IP          |
|2   |Correct device responds       |Attacker responds with their MAC   |
|3   |Traffic goes to correct device|Traffic routes through attacker    |
|4   |Normal communication          |Attacker reads/modifies all traffic|

**Result:** ARP poisoning = Man in the Middle attack on local network

**Security+ Relevance:**

- ARP poisoning/spoofing attacks
- Man in the Middle attack techniques
- Layer 2 network attacks
- Dynamic ARP Inspection as defense

**Result:**  922 ARP packets captured and analyzed. ARP poisoning attack vector demonstrated.

-----

## 📊 Lab Summary

|Phase  |Protocol   |Filter|Packets|Result|
|-------|-----------|------|-------|------|
|Phase 2|All traffic|none  |10,000+| PASS|
|Phase 3|DNS        |`dns` |232    | PASS|
|Phase 4|HTTP       |`http`|26     |PASS|
|Phase 5|ARP        |`arp` |922     PASS|

-----

##  Wireshark Filters Reference

|Filter              |Shows                       |
|--------------------|----------------------------|
|`dns`               |DNS name resolution traffic |
|`http`              |Unencrypted web traffic     |
|`tcp`               |All TCP connections         |
|`arp`               |Local network MAC resolution|
|`ip.addr == x.x.x.x`|Traffic to/from specific IP |
|`tcp.port == 80`    |Traffic on specific port    |
|`http.request`      |HTTP GET/POST requests only |

-----

## Key Takeaways

- **Wireshark** is the industry standard tool for network packet analysis used by SOC analysts and network engineers daily
- **HTTP traffic** is completely visible in plaintext — never send sensitive data over HTTP
- **HTTPS/TLS** encrypts traffic so packet captures only show encrypted gibberish
- **DNS traffic** reveals communication patterns even when data is encrypted
- **ARP** operates at Layer 2 and is vulnerable to poisoning attacks that enable Man in the Middle interception
- **Display filters** are essential for isolating relevant traffic in busy networks
- **Following streams** reconstructs complete conversations from individual packets

-----

## HTTP vs HTTPS In Wireshark

|                       |HTTP             |HTTPS            |
|-----------------------|-----------------|-----------------|
|**Port**               |80               |443              |
|**Wireshark can read?**| Yes — plaintext| No — encrypted |
|**Safe for passwords?**| Never          | Yes            |
|**Exam relevance**     |Attack vector    |Defense mechanism|

-----

## MITRE ATT&CK Techniques Related

|Technique          |ID       |Tactic                       |
|-------------------|---------|-----------------------------|
|Network Sniffing   |T1040    |Credential Access / Discovery|
|ARP Cache Poisoning|T1557.002|Credential Access            |
|Man in the Middle  |T1557    |Credential Access            |

-----

## Tools & Technologies Used

- Wireshark (latest version)
- Npcap packet capture driver
- Windows Server 2022
- Proxmox Virtual Environment
- HTTP test site (httpforever.com)
- MITRE ATT&CK Framework

-----

##  References

- [Wireshark Official Documentation](https://www.wireshark.org/docs/)
- [MITRE ATT&CK T1040 - Network Sniffing](https://attack.mitre.org/techniques/T1040/)
- [MITRE ATT&CK T1557 - Man in the Middle](https://attack.mitre.org/techniques/T1557/)
- [CompTIA Security+ Exam Objectives](https://www.comptia.org/certifications/security)
- [CompTIA Network+ Exam Objectives](https://www.comptia.org/certifications/network)

-----

## Related Labs

- [Wazuh SIEM Home Lab](../Wazuh-SIEM-Lab) — SIEM deployment and threat detection
- [Active Directory Security Lab](../Active-Directory-Security-Lab) — AD attacks and defense
