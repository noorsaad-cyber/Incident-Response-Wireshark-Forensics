# 🔍 Incident Response & Digital Forensics: Network Artifact Analysis

## 📌 Incident Overview
This repository documents a simulated **Incident Response & Digital Forensics Investigation** analyzing packet capture artifacts (`fuzz-2006-08-27-26008.pcap`). The investigation focuses on performing Root Cause Analysis (RCA) on suspicious HTTP requests, isolating source/destination IP addresses, and reconstructing the network event payload.

## 🛠️ Tools & Technologies
* **Network Analyzer:** Wireshark
* **Protocol Analyzed:** HTTP / TCP
* **Artifact File:** `fuzz-2006-08-27-26008.pcap`
* **Filtering Technique:** `http` protocol display filter

## 🕵️‍♂️ Forensics & Root Cause Analysis (RCA)
Through packet inspection of the HTTP traffic stream, the following key network indicators were extracted:

* **Source IP (Initiating Host):** `81.131.131.6`
* **Destination IP (Remote Server):** `64.246.6.133`
* **HTTP Method & Request:** `POST /download/index4.Khp HTTP/1.1`
* **Content Type:** `application/x-www-form-urlencoded`
* **Server Response:** `HTTP/1.1 200 OK` (Payload transferred successfully)

## 🛡️ Post-Incident Remediation & Containment
1. **Network Containment:** Temporarily block inbound/outbound communication with destination IP `64.246.6.133` on boundary firewalls.
2. **Endpoint Triage:** Inspect initiating host `81.131.131.6` for unauthorized data exfiltration or script execution tied to `index4.Khp`.
3. **Policy Enforcement:** Restrict unencrypted HTTP POST requests containing executable/suspicious extensions at the Secure Web Gateway (SWG) level.

## 📸 Proof of Work
Below is the Wireshark GUI capture highlighting the HTTP request/response stream analysis:

![Wireshark Forensics Investigation](./wireshark_investigation.png)
