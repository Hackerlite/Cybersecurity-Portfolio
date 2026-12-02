# Topic Summary - Security Principles, Business Continuity and Incident Response (Week 4)

My own short notes for quick revision.

---

## 1. Security principles

### CIA triad
| | Meaning | Attack | Protection |
|---|---|---|---|
| Confidentiality | Only authorised people can see data | Data leak, sniffing | Encryption, access control |
| Integrity | Data is not changed without permission | Tampering, SQL injection | Hashing, digital signatures |
| Availability | Systems work when needed | DDoS, ransomware | Backups, redundancy |

### AAA
- **Authentication** - who are you? (password, MFA)
- **Authorization** - what can you do? (permissions)
- **Accounting** - what did you do? (logs)
- **Non-repudiation** - you cannot deny an action (digital signatures, logs)
- MFA = two or more *different* factors: something you know / have / are.

### Core principles
| Principle | Example |
|---|---|
| Least privilege | An intern can read files but not delete them |
| Need to know | HR sees salaries; IT does not |
| Separation of duties | One person creates a payment, another approves it |
| Defence in depth | Firewall + antivirus + MFA + training |
| Zero trust | Verify every user and device, every time |
| Fail secure | A crashed firewall blocks traffic instead of allowing it |
| Security by design | Prepared statements from day one (see the DVWA lab) |

### Risk management
- **Asset** - something of value. **Vulnerability** - a weakness. **Threat** - what could exploit it.
- **Risk = likelihood x impact.** Example: open window = vulnerability, thief = threat, chance of burglary = risk.
- Risk treatment: **Avoid** (stop the activity), **Mitigate** (add controls), **Transfer** (insurance), **Accept** (cost of fixing > damage).
- **Residual risk** = what remains after controls.

### Security controls
- By type: **Administrative** (policies, training), **Technical** (firewall, encryption), **Physical** (locks, CCTV).
- By purpose: **Preventive**, **Detective**, **Corrective**, **Deterrent**, **Compensating**.

### Governance documents
Policy (high-level rule) -> Standard (specific requirement) -> Procedure (step by step) - all mandatory. Guideline = recommended, optional.

---

## 2. Business continuity and disaster recovery

- **BCP** keeps the whole business running; **DRP** restores IT systems (DR is part of BC).
- **BIA** (Business Impact Analysis) comes first: which processes are critical, and how long can we be without them?

| Term | Meaning | Example |
|---|---|---|
| RTO | Maximum downtime | Website back within 4 hours |
| RPO | Maximum data loss (in time) | Lose at most 1 hour -> back up hourly |
| MTD | Maximum tolerable downtime before serious harm | 24 hours |

### Backups
| Type | Copies | Restore needs |
|---|---|---|
| Full | Everything | Full only |
| Incremental | Changes since the last backup of any type | Full + every incremental |
| Differential | Changes since the last full | Full + latest differential |

**3-2-1 rule:** 3 copies, 2 media types, 1 offsite/offline (ransomware protection).

### DR sites
**Hot** (minutes, most expensive) - **Warm** (hours to days) - **Cold** (weeks, cheapest) - **Cloud DR** (pay as you use).
Redundancy: RAID, UPS/generator, failover servers, load balancers.

---

## 3. Incident response

- **Event** = anything that happens. **Incident** = an event that harms security.
- **NIST lifecycle:** Preparation -> Detection and Analysis -> Containment, Eradication and Recovery -> Post-incident activity (lessons learned).
- **SANS (PICERL):** Preparation, Identification, Containment, Eradication, Recovery, Lessons learned.
- Contain first (isolate from the network); do not power off - RAM evidence is lost.
- **Chain of custody** - record who handled evidence and when.
- **Order of volatility** - collect RAM first, then disk, then backups.

### Example - ransomware
| Phase | Action |
|---|---|
| Preparation | Offline backups, IR plan, staff training |
| Detection | User reports locked files; EDR alert |
| Containment | Disconnect infected PCs |
| Eradication | Remove malware, reset passwords, patch the entry point |
| Recovery | Restore from offline backups within the RTO |
| Lessons learned | Entry was a phishing email -> more training and email filtering |

---

## Self-check
- Part 1 quiz: 5/6 (mixed up vulnerability and risk - fixed above).
- Part 2 quiz: 4/5 (mixed up incremental and differential - fixed above).
