# Common Ports and Services - Cheat Sheet

Week 2 output. A **port** is a numbered door on a device; each service listens on its own door.
- Ports 0-1023 = well-known ports (standard services)
- **TCP** = reliable, connection first (web, email, file transfer)
- **UDP** = fast, no connection (DNS lookups, DHCP, video calls)

## The ports to know

| Port | Protocol | Service | What it does | Security note |
|---|---|---|---|---|
| 20/21 | TCP | **FTP** | File transfer | Sends passwords in plain text - use SFTP instead |
| 22 | TCP | **SSH** | Secure remote login | Safe, but a common brute-force target |
| 23 | TCP | **Telnet** | Remote login (old) | Plain text - should never be open |
| 25 | TCP | **SMTP** | Sending email | Abused for spam if misconfigured |
| 53 | TCP/UDP | **DNS** | Names to IP addresses | Target of spoofing and tunnelling |
| 67/68 | UDP | **DHCP** | Gives devices IP addresses automatically | Rogue DHCP servers can redirect traffic |
| 80 | TCP | **HTTP** | Websites (unencrypted) | Data can be read in transit |
| 110 | TCP | **POP3** | Downloading email | Plain text unless encrypted |
| 123 | UDP | **NTP** | Time sync | Abused in DDoS amplification |
| 137-139 | TCP/UDP | **NetBIOS** | Old Windows file/name sharing | Should not face the Internet |
| 143 | TCP | **IMAP** | Reading email on the server | Plain text unless encrypted |
| 161 | UDP | **SNMP** | Monitoring network devices | Default "public" community string leaks info |
| 389 | TCP | **LDAP** | Directory / user accounts | Holds user data - protect it |
| 443 | TCP | **HTTPS** | Websites (encrypted with TLS) | The safe version of HTTP |
| 445 | TCP | **SMB** | Windows file sharing | Big ransomware target (WannaCry) |
| 3306 | TCP | **MySQL** | Database | Should never face the Internet |
| 3389 | TCP | **RDP** | Windows remote desktop | Top target for brute force and ransomware |
| 5432 | TCP | **PostgreSQL** | Database | Should never face the Internet |
| 5900 | TCP | **VNC** | Remote desktop | Often weak or no password |
| 8080 | TCP | **HTTP-alt** | Web apps, proxies, admin panels | Often forgotten test servers |

## Memory tricks
- **21 FTP, 22 SSH, 23 Telnet** - three in a row: file, secure shell, old shell
- **80 HTTP / 443 HTTPS** - web, and the "S" (secure) is the bigger number
- **53 DNS** - "DNS is the phone book"
- **3389 RDP** - Windows remote desktop
- **445 SMB** - Windows file sharing

## Plain text vs encrypted pairs

| Insecure (plain text) | Secure replacement |
|---|---|
| Telnet 23 | SSH 22 |
| FTP 21 | SFTP (over SSH 22) / FTPS |
| HTTP 80 | HTTPS 443 |
| POP3 110 | POP3S 995 |
| IMAP 143 | IMAPS 993 |

## Why this matters in security
- Every open port is a possible way in, so close what isn't needed.
- A port scan (Nmap) shows which doors are open on a device.
- Firewalls allow or block traffic by port and protocol.
