# Lab Investigation: Yellow Rat

| Metadata | Details |
| :--- | :--- |
| **Platform** | Cyberdefenders |
| **Category** | Threat Intel |
| **Difficulty** | Easy |
| **Primary Tools Used** | `VirusTotal`, `Red Canary` |

---

## Incident Scenario & Objective

> **Scenario:** During a regular IT security check at GlobalTech Industries, abnormal network traffic was detected from multiple workstations. Upon initial investigation, it was discovered that certain employees' search queries were being redirected to unfamiliar websites. This discovery raised concerns and prompted a more thorough investigation. Your task is to investigate this incident and gather as much information as possible.

---

## Lab Questions & Findings

### Q1 -  What name does Red Canary use for the threat cluster associated with the SHA256 in hash.txt? Submit the name used in its technical analysis, without adding a malware-type suffix.

Red Canary is a cybersecurity company that provides Managed Detection Response services. They monitor and analyse endpoints, users and network activity in search for threatening behaviours, patterns and signatures. 

The other name that Red Canary uses for this threat (since it shares the same hash) is Yellow Cockatoo, as shown in screenshot 1. 

### Q2 - As part of our incident response, knowing the malware's common filenames can help us scan other workstations for potential infection. What is the common filename associated with this malware? (Use VirusTotal)

### Q3 - Determining a malware sample's compilation timestamp can reveal insights into its development and deployment timeline. What compilation timestamp does VirusTotal show for this malware sample?

### Q4 - Understanding when the broader cybersecurity community first identified the malware could help determine how long the malware might have been in the environment before detection. When was the malware first submitted to VirusTotal?

### Q5 - To completely eradicate the threat from Industries' systems, we need to identify all components dropped by the malware. What is the name of the .dat file that the malware dropped in the AppData folder?

### Q6 - It is crucial to identify the C2 servers with which the malware communicates to block its communication and prevent further data exfiltration. What is the C2 server that the malware is communicating with?

## Verdict and incident recommendations 

### Verdict

### Remediation Steps

## References + achievement link (if applicable)

https://www.cybersecurityintelligence.com/red-canary-3781.html 
https://cyberdefenders.org/blueteam-ctf-challenges/achievements/immy1482/yellow-rat/ 
