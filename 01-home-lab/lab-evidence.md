# Home Lab - Evidence (5 Nov 2026)

Raw output captured while building the lab. Used later for the GitHub write-up (Project 1).

## Lab layout

| VM | Role | Adapter 1 | Adapter 2 | IP (lab network) |
|---|---|---|---|---|
| Kali Linux 2026.2 | Attacker / tools | NAT (Internet) | Host-only | 192.168.56.101 |
| Metasploitable 2 | Practice target (deliberately vulnerable) | Host-only only | - | 192.168.56.102 |

- Host-only network: `VirtualBox Host-Only Ethernet Adapter`, 192.168.56.0/24, DHCP on (range .101 - .254).
- Host (Windows) side of the lab network: 192.168.56.1.
- Metasploitable has no NAT or Bridged adapter, so it cannot reach the Internet or the home network.
- All VMs are stored on a separate drive: `V:\VMs`.

## Kali - `ifconfig` (network interfaces)

Docker interfaces (docker0, br-*, veth*) removed for clarity.

```
eth0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 10.0.2.15  netmask 255.255.255.0  broadcast 10.0.2.255
        ether 08:00:27:xx:xx:xx  txqueuelen 1000  (Ethernet)

eth1: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.56.101  netmask 255.255.255.0  broadcast 192.168.56.255
        ether 08:00:27:xx:xx:xx  txqueuelen 1000  (Ethernet)

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
```

- `eth0` = NAT network (Internet access for Kali)
- `eth1` = Host-only lab network
- `lo` = loopback

## Kali -> Metasploitable connectivity test

```
┌──(root㉿kali)-[~]
└─# ping -c 4 192.168.56.102
PING 192.168.56.102 (192.168.56.102) 56(84) bytes of data.
64 bytes from 192.168.56.102: icmp_seq=1 ttl=64 time=1.67 ms
64 bytes from 192.168.56.102: icmp_seq=2 ttl=64 time=0.601 ms
64 bytes from 192.168.56.102: icmp_seq=3 ttl=64 time=2.19 ms
64 bytes from 192.168.56.102: icmp_seq=4 ttl=64 time=1.99 ms

--- 192.168.56.102 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3008ms
rtt min/avg/max/mdev = 0.601/1.610/2.187/0.611 ms
```

Result: 4 sent, 4 received, 0% packet loss - the lab network works.

## Screenshots to take later (Week 5-6)

- [ ] VirtualBox network settings for Kali (Adapter 1 NAT, Adapter 2 Host-only)
- [ ] VirtualBox network settings for Metasploitable (Adapter 1 Host-only only)
- [ ] Kali `ifconfig` showing eth1 = 192.168.56.101
- [ ] Metasploitable `ifconfig` showing 192.168.56.102
- [ ] Kali `ping -c 4 192.168.56.102` with 0% packet loss
