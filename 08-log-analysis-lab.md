# Log Analysis Lab - Detecting a Brute Force Login like a SOC Analyst (7 Dec 2026)

Lab: Kali (192.168.56.101) as attacker -> Metasploitable 2 (192.168.56.102) as target.
Isolated Host-only network. I generated the attack myself, then investigated it from the logs.

## 1. What I did (the "attack")

1. SSH from Kali to Metasploitable with **3 wrong passwords** for user `msfadmin`.
2. SSH again with the **correct password** - logged in.
3. Investigated on the target with `tail` and `grep` on the system and web server logs.

Note: Metasploitable's old SSH server needed legacy options on modern Kali:
`ssh -oHostKeyAlgorithms=+ssh-rsa -oKexAlgorithms=+diffie-hellman-group14-sha1 msfadmin@192.168.56.102`

## 2. Evidence - /var/log/auth.log

| Time | Event | Log line (short) |
|---|---|---|
| 06:51:05 | Authentication failure | `sshd: authentication failure ... rhost=192.168.56.101 user=msfadmin` |
| 06:51:07 | Failed password | `Failed password for msfadmin from 192.168.56.101 port 44848 ssh2` |
| 06:51:20 | 2 more failures | `last message repeated 2 times` / `PAM 2 more authentication failures` |
| 06:52:27 | **Successful login** | `Accepted password for msfadmin from 192.168.56.101 port 57186 ssh2` |
| 06:52:27 | Session started | `session opened for user msfadmin` |

Commands used:
```
sudo tail -n 20 /var/log/auth.log
sudo grep "Failed password" /var/log/auth.log
sudo grep -c "Failed password" /var/log/auth.log
sudo grep "Accepted password" /var/log/auth.log
```

**Finding:** `grep -c` counted 2 "Failed password" lines, but there were really **3** failures -
syslog compresses repeats into "last message repeated N times". Simple counting can
under-report an attack; a SIEM parses these lines properly.

Background noise also seen: `CRON` sessions for root (scheduled jobs) and a local console
login (`login ... by LOGIN`) - normal activity an analyst learns to filter out.

## 3. Evidence - /var/log/apache2/access.log (DVWA brute force from lab 07)

```
sudo grep "brute" /var/log/apache2/access.log | tail -n 5
```

```
192.168.56.101 - - [30/Nov/2026:14:38:29 -0500] "GET /dvwa/vulnerabilities/brute/?username=admin&password=...&Login=Login HTTP/1.1" 200 ...
```

- The web log shows the **source IP, time, page and browser** of every login attempt.
- Because the login form uses **GET**, the **password is written into the server log in plain text** -
  anyone who can read logs can read passwords. This confirms the finding from lab 07 from the defender's side.

## 4. Incident ticket (Tier 1 style)

| Field | Value |
|---|---|
| **Ticket** | INC-001 (lab) |
| **Alert** | Multiple failed SSH logins followed by a successful login |
| **Host** | metasploitable (192.168.56.102) |
| **Source IP** | 192.168.56.101 |
| **Account** | msfadmin |
| **Timeline** | 06:51:05-06:51:20 - 3 failed passwords; 06:52:27 - successful login and session opened |
| **Verdict** | True positive - likely successful brute force / password guessing |
| **Severity** | High (attacker has a shell on the server) |
| **Action** | Escalate to Tier 2 |
| **Recommended response** | Disable or reset the `msfadmin` password; block 192.168.56.101; review what the session did (`last`, bash history, new files); check other hosts for the same IP |
| **Prevention** | Strong passwords + MFA; SSH key-only login; fail2ban / account lockout; SIEM rule "N failures then success from same IP" |

## 5. Lessons learned

- **Failed logins followed by a success from the same IP** is the classic brute force pattern.
- `/var/log/auth.log` records SSH logins, sudo use and sessions; `grep` is the first tool for searching it.
- Logs can **hide the real count** ("repeated N times") - know your log format.
- Web server logs capture GET parameters, including passwords - another reason to use **POST**.
- SSH fingerprints protect against man-in-the-middle attacks - verify them on first connection in real networks.
- Only generate attacks against systems you own.
