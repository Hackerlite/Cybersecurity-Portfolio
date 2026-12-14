# Firewall Lab - Writing Host Firewall Rules with iptables (14 Dec 2026)

Lab: Kali (192.168.56.101) as scanner and admin -> Metasploitable 2 (192.168.56.102) as the server to protect.
Windows host (192.168.56.1) used as a second, "untrusted" source. Isolated Host-only network.
Rules were typed on Metasploitable over SSH from Kali, and tested with Nmap (`--reason`) and PowerShell `Test-NetConnection`.

**iptables** is Linux's built-in **stateful packet filter** (Layers 3-4: IPs, ports, connection state).
It is the "traditional firewall" from Fortinet NSE 2; an NGFW adds application awareness, IPS and user identity on top.

## 1. Baseline - no firewall

`sudo iptables -L -n` on Metasploitable: INPUT, FORWARD and OUTPUT all **policy ACCEPT**, no rules.

```
nmap -p 21,22,23,80 192.168.56.102
21/tcp open  ftp
22/tcp open  ssh
23/tcp open  telnet
80/tcp open  http
```
A full scan (lab 01) showed **23 open ports**.

## 2. Three ways to block a port

```
sudo iptables -A INPUT -p tcp --dport 23 -j DROP
sudo iptables -A INPUT -p tcp --dport 21 -j REJECT
# later replaced with:
sudo iptables -R INPUT 2 -p tcp --dport 21 -j REJECT --reject-with tcp-reset
```

| Rule | Nmap state | Nmap reason | What the scanner experiences |
|---|---|---|---|
| **DROP** (port 23) | filtered | `no-response` | Silence - must wait and retry (scan took 3.99 s vs 2.68 s) |
| **REJECT** icmp-port-unreachable (port 21) | filtered | `port-unreach ttl 64` | A polite "unreachable" reply - fails fast, but reveals a firewall |
| **REJECT** tcp-reset (port 21) | **closed** | `reset ttl 64` | Looks like no service is installed - the firewall is invisible |

**Finding:** without `--reason`, DROP and ICMP REJECT both just say "filtered". The reason column shows the difference.

## 3. Allow SSH only from the admin machine

```
sudo iptables -A INPUT -p tcp --dport 22 -s 192.168.56.101 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 22 -j DROP
```

| Source | Test | Result |
|---|---|---|
| Kali 192.168.56.101 (admin) | `nmap --reason -p 22` | **open** (syn-ack) |
| Windows 192.168.56.1 | `Test-NetConnection -Port 22` | Ping **True**, TCP **False** - blocked |

**Rule order matters:** iptables reads rules top to bottom and stops at the first match.
With the two lines swapped, Kali would also be blocked - including my own SSH session.

## 4. Implicit deny - allowlist instead of blocklist

```
sudo iptables -A INPUT -i lo -j ACCEPT                                    # localhost
sudo iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT    # stateful: replies
sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT                        # public website
sudo iptables -P INPUT DROP                                               # everything else
```

Final rule set (`iptables -L -n --line-numbers`, policy DROP):

| # | Rule |
|---|---|
| 1 | DROP tcp 23 |
| 2 | REJECT tcp 21 (tcp-reset) |
| 3 | ACCEPT tcp 22 from 192.168.56.101 |
| 4 | DROP tcp 22 |
| 5 | ACCEPT all on `lo` |
| 6 | ACCEPT state RELATED,ESTABLISHED |
| 7 | ACCEPT tcp 80 |
| policy | **DROP** |

Note: `-L -n` shows rule 5 as "ACCEPT all from 0.0.0.0/0" - it is really limited to the `lo` interface.
Only `-L -n -v` shows the interface. **Audit rules with `-v`.**

## 5. Results - before vs after

| | Before | After implicit deny |
|---|---|---|
| Open ports seen from Kali (top 1,000) | 23 | **2** (22, 80) |
| Closed | - | 1 (21, tcp-reset) |
| Filtered | 0 | **997** (no-response) |
| SSH from Windows | allowed | blocked |
| Website from Windows | allowed | allowed |
| Ping from Windows | worked | **blocked** (no ICMP rule) |

```
nmap --reason 192.168.56.102
Not shown: 997 filtered tcp ports (no-response)
21/tcp closed ftp   reset ttl 64
22/tcp open   ssh   syn-ack ttl 64
80/tcp open   http  syn-ack ttl 64
```

## 6. Related finding - Kali's own firewall (UFW)

Running `iptables -L -n` on Kali showed it already uses **UFW** (Uncomplicated Firewall), which writes iptables rules:
- INPUT **policy DROP** (implicit deny) with one user rule: **SSH allowed only from 192.168.56.1**.
- `RELATED,ESTABLISHED` accepted (stateful), selected ICMP allowed, blocked packets **logged** with a rate limit (`[UFW BLOCK]`, 3/min).
- **Docker** adds its own chains. Ports published by Docker containers pass through the **FORWARD** chain and
  **bypass UFW's INPUT rules** - a common real-world gap where admins think UFW protects their containers.

## 7. Change-control lesson (a mistake I made)

The cleanup commands (`iptables -P INPUT ACCEPT` and `iptables -F`) were first run in the **Kali** terminal instead of Metasploitable,
which wiped Kali's live UFW and Docker rules. Recovery: the rules were not lost from configuration, so a **reboot** rebuilt them
(`ufw status` -> active, INPUT policy DROP). Then the cleanup was run on Metasploitable.

Lesson: **check which machine you are on (the prompt) before every firewall change**, and keep a way back in
(console access, or a rollback plan) - this is why real changes go through change control.

## 8. Cleanup

```
sudo iptables -P INPUT ACCEPT     # policy first, so the session isn't cut off
sudo iptables -F                  # then flush the rules
```
Metasploitable back to policy ACCEPT with no rules. The rules were never saved, so a reboot would also clear them.

## 9. Lessons learned

- **Implicit deny** (allowlist + policy DROP) shrank the attack surface from 23 open ports to 2.
- **DROP vs REJECT:** DROP slows scanners and hides; REJECT fails fast for legitimate users; tcp-reset makes a port look closed.
- **Source-based rules** (SSH only from the admin IP) are one of the most useful controls on any server.
- **Rule order** decides everything - first match wins.
- **Stateful** rules (`ESTABLISHED,RELATED`) let replies back in without opening ports.
- **Trade-offs:** blocking ICMP also breaks ping-based monitoring.
- **A firewall hides services, it does not fix them** - MySQL, Samba and the root shell on 1524 were still running.
  Firewall + patching + removing unused services = **defence in depth**.
- iptables is Layer 3-4 only; an **NGFW** would also see *which application* is using port 80.
- Only change firewalls on systems you own.
