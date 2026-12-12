# Defensive Security Intro — TryHackMe

**Date Completed:** December 12, 2026  
**Focus Area:** Blue Team / Security Operations (SOC)

## 1. Core Concepts Learned
* **Defensive vs. Offensive Security:** Defensive security (Blue Team) focuses on preventing attacks, spotting suspicious activity, and responding to incidents. Offensive security (Red Team) simulates attacks to find weaknesses.
* **Security Operations Center (SOC):** A team of analysts that monitors network traffic and logs 24/7 to catch threats early.
* **Threat Intelligence:** Gathering info on known hackers, malware, and bad IP addresses so teams can block them before an attack happens.
* **Digital Forensics & Incident Response (DFIR):** Investigating how a breach happened, stopping the spread, and fixing the affected systems.

## 2. Hands-On Lab Summary
In the lab, I acted as a SOC analyst investigating a security alert in a **SIEM** dashboard:
* **What happened:** An alert flagged suspicious activity from an external IP address.
* **How I investigated it:** I checked the logs to find the source IP and looked it up using a threat intelligence tool to confirm it was malicious.
* **Action taken:** I blocked the bad IP address on the firewall to protect the network.

## 3. Key Takeaway
SIEM tools make a defender's job much easier by pulling logs from different devices into one single dashboard so analysts can quickly spot and block attacks.
