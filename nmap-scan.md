# Home Lab - Nmap Scan of Metasploitable 2 (13 Nov 2026)

Scanned from Kali (192.168.56.101) against my own isolated lab only (Host-only network 192.168.56.0/24).
Screenshots of both scans saved for documentation.

## 1. Host discovery - `nmap -sn 192.168.56.0/24`

Finds live devices without scanning ports (uses ARP on the local network).

| IP | Device | MAC / vendor |
|---|---|---|
| 192.168.56.1 | Windows host (lab side) | 0A:00:27:xx:xx:xx |
| 192.168.56.100 | VirtualBox DHCP server | 08:00:27:xx:xx:xx (Oracle VirtualBox) |
| 192.168.56.101 | Kali (scanner) | - (own machine) |
| 192.168.56.102 | Metasploitable 2 (target) | 08:00:27:xx:xx:xx (Oracle VirtualBox) |

Result: 256 addresses scanned, 4 hosts up, 5.87 seconds.
Lesson: the first half of a MAC address (08:00:27) identifies the vendor - here, VirtualBox.

## 2. Service scan - `nmap -sV 192.168.56.102 -oN /root/nmap_metasploitable.txt`

Checks the 1,000 most common TCP ports and identifies the software/version on each open one.
Result: **23 open ports**, 977 closed, scanned in 13.73 seconds.

```
PORT     STATE SERVICE     VERSION
21/tcp   open  ftp         vsftpd 2.3.4
22/tcp   open  ssh         OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0)
23/tcp   open  telnet      Linux telnetd
25/tcp   open  smtp        Postfix smtpd
53/tcp   open  domain      ISC BIND 9.4.2
80/tcp   open  http        Apache httpd 2.2.8 ((Ubuntu) DAV/2)
111/tcp  open  rpcbind     2 (RPC #100000)
139/tcp  open  netbios-ssn Samba smbd 3.X - 4.X (workgroup: WORKGROUP)
445/tcp  open  netbios-ssn Samba smbd 3.X - 4.X (workgroup: WORKGROUP)
512/tcp  open  exec        netkit-rsh rexecd
513/tcp  open  login       OpenBSD or Solaris rlogind
514/tcp  open  shell       Netkit rshd
1099/tcp open  java-rmi    GNU Classpath grmiregistry
1524/tcp open  bindshell   Metasploitable root shell
2049/tcp open  nfs         2-4 (RPC #100003)
2121/tcp open  ftp         ProFTPD 1.3.1
3306/tcp open  mysql       MySQL 5.0.51a-3ubuntu5
5432/tcp open  postgresql  PostgreSQL DB 8.3.0 - 8.3.7
5900/tcp open  vnc         VNC (protocol 3.3)
6000/tcp open  X11         (access denied)
6667/tcp open  irc         UnrealIRCd
8009/tcp open  ajp13       Apache Jserv (Protocol v1.3)
8180/tcp open  http        Apache Tomcat/Coyote JSP engine 1.1
Service Info: Hosts: metasploitable.localdomain, irc.Metasploitable.LAN; OSs: Unix, Linux
```

## 3. Findings (defender's view)

| Risk | Ports | Finding | Fix |
|---|---|---|---|
| **Critical** | 1524 | A shell service is listening with no login required | Remove it; nothing should give a shell without authentication |
| **Critical** | 21, 2121, 3306, 5432, 6667 and others | Very old software versions (2008-2010 era) with publicly known vulnerabilities | Patch/upgrade, or remove unused services |
| **High** | 23, 512, 513, 514 | Telnet and r-services send logins in plain text | Disable; use SSH (22) only |
| **High** | 21, 2121 | FTP sends passwords in plain text | Use SFTP |
| **High** | 3306, 5432 | Databases reachable over the network | Bind to localhost or firewall them |
| **High** | 139, 445 | Old Samba file sharing exposed | Patch; restrict to trusted hosts |
| **Medium** | 5900 | VNC remote desktop exposed | Strong password + VPN, or disable |
| **Medium** | 2049, 111 | NFS file shares exposed | Restrict exports to trusted hosts |
| **Medium** | 80, 8180, 8009 | Old web servers / Tomcat | Patch; remove default apps and admin panels |

## 4. Key lessons

- **Attack surface:** every open port is a possible way in. A hardened server would show only the few ports it needs (for example 22 and 443).
- **Version detection matters:** knowing the exact version tells a defender what to patch - and tells an attacker what to try.
- **Plain-text protocols** (Telnet, FTP, rsh) should not exist on a modern network.
- **Defenders scan their own networks** regularly to find and close unnecessary services before attackers do.
- Scanning is only legal on systems you own or have written permission to test.
