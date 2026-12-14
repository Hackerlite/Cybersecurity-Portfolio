# Project 1 - Building and Testing a Cybersecurity Home Lab

I built an isolated virtual lab, then used it to practise both sides of security:
finding weaknesses as an attacker would, and detecting and fixing them as a defender would.

| | |
|---|---|
| **Duration** | Nov - Dec 2026 (published 14 Dec 2026) |
| **Tools** | VirtualBox, Kali Linux, Metasploitable 2, DVWA, Nmap, Wireshark, iptables, Linux CLI (`grep`, `tail`, `ss`, `dig`) |
| **Skills** | Lab design and network isolation, scanning and risk rating, web application security (OWASP Top 10), log analysis and SOC triage, host firewall rules |

---

## 1. Goal

To build a **safe, legal place to practise** security skills, so that I could:

1. Understand how attacks work by trying them on systems I own.
2. See the same attacks **from the defender's side**, in logs and in source code.
3. Write down the fix for every weakness I found.

## 2. Lab design

```
                Internet
                    |
             [ VirtualBox NAT ]
                    |
             eth0  10.0.2.15
         +-----------------------+
         |      Kali Linux       |   attacker / analyst
         +-----------------------+
             eth1  192.168.56.101
                    |
     ===== Host-only network 192.168.56.0/24 =====   (no Internet, no home network)
                    |
             192.168.56.102
         +-----------------------+
         |    Metasploitable 2   |   deliberately vulnerable target
         |   + DVWA web app      |
         +-----------------------+
```

| VM | Role | Network | IP |
|---|---|---|---|
| Kali Linux 2026.2 | Attacker and analyst tools | NAT (Internet) + Host-only | 192.168.56.101 |
| Metasploitable 2 | Practice target | **Host-only only** | 192.168.56.102 |

**Why this design:** the vulnerable machine has **no route to the Internet or my home network**.
Even though it is full of security holes, nothing outside the lab can reach it, and it cannot reach anything outside.
Kali has a second (NAT) adapter only so it can download updates.

Verified with `ip a`, `ip route` and `ping` (4/4 packets, 0% loss) - see [lab evidence](01-home-lab/lab-evidence.md).

## 3. What I did

| # | Activity | Side | Write-up |
|---|---|---|---|
| 1 | Mapped the lab network and scanned the target for open services | Attack surface | [Nmap scan](01-home-lab/nmap-scan.md) |
| 2 | Tested a web app for SQL injection and cross-site scripting, then reviewed the source code | Attack + code review | [DVWA SQLi and XSS](04-dvwa-web-lab.md) |
| 3 | Tested a login page for brute force weaknesses at two security levels | Attack + code review | [DVWA brute force](07-dvwa-brute-force-lab.md) |
| 4 | Generated failed and successful SSH logins, then investigated them in the logs and wrote an incident ticket | Defence (SOC) | [Log analysis](08-log-analysis-lab.md) |
| 5 | Used Linux network commands to troubleshoot and understand the lab network | Networking | [Networking commands](06-networking-commands-lab.md) |
| 6 | Wrote host firewall rules (allowlist + implicit deny) and verified them with Nmap: 23 open ports down to 2 | Defence (hardening) | [iptables firewall](09-iptables-firewall-lab.md) |

Related practice outside the lab: [Wireshark traffic analysis](03-wireshark-lab.md) of my own laptop's traffic.

## 4. Key findings

| # | Finding | Evidence | Risk | Fix |
|---|---|---|---|---|
| 1 | **23 open ports**, including a root shell on port 1524 that needs no login | `nmap -sV` | Critical | Remove unneeded services; nothing should give a shell without authentication |
| 2 | Very old software (vsftpd 2.3.4, Apache 2.2.8, MySQL 5.0) with publicly known vulnerabilities | `nmap -sV` version detection | Critical | Patch or remove; scan regularly |
| 3 | Plain-text logins (Telnet, FTP, rsh) | Open ports 21, 23, 512-514 | High | Disable; use SSH and SFTP only |
| 4 | **SQL injection** - one input returned all 5 user records | DVWA, source code shows input pasted into SQL | High | Prepared statements |
| 5 | **Reflected XSS** - a script in the URL ran in the browser | DVWA, input echoed without encoding | High | Output encoding (`htmlspecialchars`), CSP |
| 6 | **No brute force protection** - unlimited login attempts, no lockout | DVWA login, source code review | High | Lockout or rate limiting, MFA |
| 7 | **Password sent in the URL** (GET) and **written into the web server log** in plain text | Page source + Apache `access.log` | High | Use POST over HTTPS |
| 8 | Passwords stored as **unsalted MD5** | DVWA source code | Medium | `password_hash()` (bcrypt / Argon2) |
| 9 | Brute force pattern in the logs: 3 failed SSH logins, then a success from the same IP | `/var/log/auth.log` | High (incident) | Escalate; SSH keys, fail2ban, SIEM alert rule |

## 5. Attack vs defence - the same event from both sides

The most useful part of the project was seeing **one event from both sides**:

| Step | Attacker's view | Defender's view |
|---|---|---|
| Recon | Nmap lists 23 services and their versions | The same scan, run regularly, shows what to patch or close |
| Web login | Wrong passwords give no lockout and no delay | Source code shows no attempt limit; the Apache log shows every attempt, including the password |
| SSH login | 3 wrong passwords, then the right one | `auth.log`: 3 failures then `Accepted password` from 192.168.56.101 -> ticket INC-001, true positive, High, escalate |
| Fix | The same attack fails at DVWA "high" security | Encoding, escaping and a delay - the difference is a few lines of code |

## 6. What I learned

- **Isolation first:** a vulnerable lab must not touch real networks. Host-only networking does this.
- **Every open port is a door.** A hardened server shows only the few services it needs.
- **Never trust user input:** SQL injection and XSS both come from treating input as code.
- **Defence in depth:** a 3-second delay slowed brute force, but only lockout plus MFA really stops it.
- **Logs tell the story, but read them carefully:** syslog's "last message repeated 2 times" made a simple count show 2 failures instead of 3.
- **Encryption protects content, not metadata:** Wireshark showed HTTPS content was unreadable, but the site name (SNI) was still visible.

## 7. Next steps

- Add a SIEM (for example Wazuh) to the lab, so failed logins raise an alert automatically.
- Write a detection rule for "N failed logins, then a success, from the same IP".
- Capture a plain-text FTP login in Wireshark to show why FTP is unsafe.
- Harden a fresh Linux VM and re-scan it to compare with Metasploitable.

## 8. Ethics

All testing was done only on virtual machines I own, inside an isolated network.
Metasploitable 2 and DVWA are intentionally vulnerable training systems.
Never scan or test systems without written permission.
