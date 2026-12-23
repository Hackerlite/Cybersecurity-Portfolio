# Cybersecurity Portfolio

Hands-on labs and study notes from my cybersecurity learning path - working towards AI Security.
All testing was done in my own isolated home lab (VirtualBox Host-only network) on deliberately
vulnerable practice systems.

## Lab setup

| Machine | Role | Network |
|---|---|---|
| Kali Linux (VirtualBox) | Attacker / analyst | NAT (internet) + Host-only 192.168.56.101 |
| Metasploitable 2 | Vulnerable target (incl. DVWA) | Host-only only, 192.168.56.102 |

## Featured project

**[Project 1 - Building and Testing a Cybersecurity Home Lab](PROJECT-1-home-lab.md)**: lab design, 6 activities, 9 findings with fixes, and the same attacks seen from the attacker's and the defender's side.

## Contents

| # | Lab / Notes | Skills |
|---|---|---|
| 01 | [Home lab - Nmap scan of Metasploitable 2](01-home-lab/nmap-scan.md) ([build evidence](01-home-lab/lab-evidence.md)) | Virtualisation, network isolation, Nmap, risk rating |
| 02 | [Common ports and services cheat sheet](02-ports-cheat-sheet.md) | Ports, protocols, secure alternatives |
| 03 | [Wireshark traffic analysis](03-wireshark-lab.md) | Packet capture, TCP handshake, TLS, display filters |
| 04 | [DVWA - SQL injection and XSS](04-dvwa-web-lab.md) | OWASP Top 10, source code review, secure coding fixes |
| 05 | [Security principles, business continuity and incident response](05-security-principles-bc-ir.md) | CIA, risk, controls, BCP/DRP, NIST IR |
| 06 | [Linux networking commands](06-networking-commands-lab.md) | ip, ping, arp, traceroute, dig, ss |
| 07 | [DVWA - brute force login](07-dvwa-brute-force-lab.md) | Authentication flaws, rate limiting, password hashing |
| 08 | [Log analysis - detecting a brute force login](08-log-analysis-lab.md) | SOC triage, auth.log and Apache logs, incident ticket |
| 09 | [Host firewall with iptables](09-iptables-firewall-lab.md) | iptables, DROP vs REJECT, implicit deny, UFW |
| 10 | [Cloud and container security lab](https://github.com/Hackerlite/cloud-container-security-lab) (separate repo) | Docker non-root, --privileged risk, AWS IAM least privilege, CloudTrail analysis, Python, Git secrets hygiene |
| 11 | [Forensics: evidence integrity with hashing](11-forensics-evidence-hashing-lab.md) | SHA-256, tamper detection, chain of custody |
| 12 | [Risk register for a home lab](12-risk-register-lab.md) ([Word version](12-risk-register-lab.docx)) | Threat vs vulnerability vs risk, likelihood x impact scoring, risk treatment |
| 13 | [Forensics: file metadata and timestamps](13-forensics-metadata-lab.md) | stat, timestomping, EXIF, exiftool, time zones |
| 14 | [Forensics: recovering deleted files](14-forensics-file-carving-lab.md) | dd, file carving, foremost, hash verification, secure wiping |
| 15 | [Forensics: investigating a USB image with Autopsy](15-forensics-autopsy-windows-lab.md) | Autopsy, deleted file recovery, hash verification, evidence contamination |

## Certifications

- Fortinet NSE 1 Certified in Cybersecurity (Nov 2026)
- Fortinet NSE 2 Certified in Cybersecurity (Dec 2026)
- Cisco Networking Basics (Nov 2026)
- Cisco Introduction to Cybersecurity

## Ethics

Everything here was performed only on systems I own, inside an isolated lab.
Never test systems without written permission.
