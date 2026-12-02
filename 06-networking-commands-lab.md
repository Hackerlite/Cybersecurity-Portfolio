# Guided Networking Lab - Linux Network Commands in Kali (30 Nov 2026)

Lab: Kali Linux VM (VirtualBox) with two adapters - eth0 NAT (internet) and eth1 Host-only (lab),
target Metasploitable 2 at 192.168.56.102. Screenshots of each command saved for documentation.

## 1. Results

| Command | What I saw | What it means |
|---|---|---|
| `ip a` | eth0 = 10.0.2.15/24, eth1 = 192.168.56.101/24, lo = 127.0.0.1 | Each interface has its own IP and MAC address |
| `ip route` | `default via 10.0.2.2 dev eth0`; `192.168.56.0/24 dev eth1` | Internet traffic goes to the NAT gateway; lab traffic stays on eth1 |
| `ping -c 2 192.168.56.102` | 2 sent, 2 received, 0% loss, avg 2.0 ms, ttl=64 | Target is reachable; TTL 64 suggests a Linux host |
| `arp -n` | 192.168.56.102 -> 08:00:27:xx:xx:xx (eth1) | IP-to-MAC mapping; prefix 08:00:27 = VirtualBox, so the target is a VM |
| `traceroute 8.8.8.8` | Only hop shown: 10.0.2.2 | VirtualBox NAT hides the real path - the VM sees just its gateway |
| `dig google.com` | 6 A records (142.250.134.x), 4 NS servers (ns1-ns4.google.com), DNS server = my home router (IP hidden), 16 ms | Domain name resolved to IPs by my home router's DNS |
| `nslookup google.com` | Same IPv4 addresses plus IPv6 (2404:6800:...); "Non-authoritative answer" | Answer came from a cache, not Google's own name servers |
| `ss -tuln` | Listening on TCP 80 and 443 (all interfaces) and 127.0.0.1:35227 | Services open on my Kali; 0.0.0.0 = reachable from every network the VM is on |

Docker interfaces (docker0, br-360a..., 172.18.0.x) also appeared - virtual networks created by Docker.

## 2. Key findings

- **Two networks, two jobs:** NAT gives internet access; Host-only keeps attack practice isolated.
- **Layers in action:** IP (Layer 3) is mapped to MAC (Layer 2) by ARP before any packet is sent.
- **MAC prefixes (OUI) reveal the vendor** - 08:00:27 identifies VirtualBox machines.
- **TTL hints at the OS:** 64 = Linux/Unix, 128 = Windows.
- **DNS:** one name can have many IPs (load balancing) and both IPv4 (A) and IPv6 (AAAA) records.
- **Know your own open ports:** `ss -tuln` showed ports 80/443 listening on all interfaces -
  `ss -tulnp` (with root) shows which program owns each port.

## 3. Lessons learned

- `ip a`, `ip route`, `ping`, `arp`, `traceroute`, `dig`/`nslookup` and `ss` are the first
  commands used when troubleshooting a network or starting an investigation.
- Virtual networks (NAT, Docker) change what tools like traceroute can see.
- Every listening port is a possible entry point - check and close what you don't need.

## 4. Screenshots

Private details (MAC addresses, IPv6 addresses, home router IP) are blacked out.

![ip a](images/06-ip-a.png)
![ip route, ping and arp](images/06-ip-route-ping-arp.png)
![traceroute and dig](images/06-traceroute-dig.png)
![nslookup and ss](images/06-nslookup-ss.png)
