# Wireshark Traffic Analysis - My Own Laptop's Traffic (Nov 2026)

Tool: Wireshark 4.6.8 on Windows 11, capturing on the **Wi-Fi** interface.
Scope: only my own laptop's traffic (home IP hidden). 822 packets captured, 0 dropped.
Screenshots of each step saved for documentation.

## 1. What was captured

| Protocol | Example seen | What it is |
|---|---|---|
| TCP | `62038 -> 443 [SYN]`, `[SYN, ACK]`, `[ACK]` | The TCP 3-way handshake before a secure web connection |
| TLSv1.3 / TLSv1.2 | `Client Hello (SNI=encrypted-tbn0.gstatic.com)`, `Server Hello`, `Application Data` | HTTPS encryption being set up, then encrypted data |
| QUIC (UDP 443) | `Initial, DCID=..., CRYPTO, PING` | HTTP/3 - Google's encrypted protocol over UDP |
| IGMPv2 | `Membership Report group 224.0.0.251` | Multicast group messages (local device discovery, e.g. mDNS) |
| TCP RST | `443 -> 53981 [RST, ACK]` (shown in red) | A server abruptly closing a connection |

## 2. Analysis steps

1. **Display filter `ip`** - showed only IPv4 packets.
2. **Opened one packet's details** - saw each layer:
   - Ethernet II: source and destination **MAC addresses** (Layer 2)
   - IPv4: source/destination IP, **TTL = 60**, protocol = TCP (Layer 3)
   - TCP: source port 443, destination port 52842 (Layer 4)
3. **Filter `tcp.port == 62038`** - isolated one HTTPS connection from start to end:
   SYN -> SYN-ACK -> ACK -> Client Hello -> Server Hello -> Application Data.
4. **Follow -> TCP Stream** - the whole conversation (8,415 bytes) is **unreadable random characters**.

## 3. Key findings

- **HTTPS works:** even with full packet capture, the content of the connection cannot be read - only the IPs, ports and the website name.
- **SNI leaks the website name:** the TLS Client Hello showed `encrypted-tbn0.gstatic.com` in plain text, so a network observer can still see *which site* is visited, but not *what* is sent.
- **TCP retransmissions / duplicate ACKs** (black rows) show packets that were lost and resent - useful when troubleshooting slow networks.
- **Most modern traffic is encrypted** (TLS and QUIC); plain-text protocols like HTTP, FTP and Telnet are what attackers look for.

## 4. Lessons learned

- Wireshark shows every OSI layer of a packet: MAC (L2), IP (L3), ports (L4), application (L7).
- Display filters (`ip`, `tcp.port == X`, `tcp.stream eq N`) cut thousands of packets down to one conversation.
- Encryption protects content, but metadata (who talks to whom, when, which domain) is still visible.
- Only capture traffic on networks and devices you own or have permission to monitor.
