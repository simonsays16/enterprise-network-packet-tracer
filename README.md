# Enterprise Network Design (Cisco Packet Tracer)

> A multi-site enterprise network for a fictional company, designed and simulated in Cisco Packet Tracer: a headquarters and four branches with VLSM addressing, VLANs, OSPF with link redundancy, centralized DHCP, NAT, ACLs, Wi-Fi and IPv6.

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco%20Packet%20Tracer-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![OSPF](https://img.shields.io/badge/OSPF-2C3E50?style=for-the-badge)
![IPv6](https://img.shields.io/badge/IPv6-2C3E50?style=for-the-badge)

![License](https://img.shields.io/badge/license-MIT-green)
![Grade](https://img.shields.io/badge/grade-18%2F20-brightgreen)

## Overview

The network of *Conexões e Soluções, S.A.* connects a three-floor headquarters in Porto to branches in Braga, Viseu, Évora and Faro, serving 21 departments. It was built for the **Introduction to Computer Networks** course (2nd year, BSc in Digital Technologies and Information Security, ISCTE) and verified with six functional tests in Packet Tracer's simulation mode.

The design covers the full stack covered in the course: physical topology and cabling, Layer 2 switching with VLANs and trunks, inter-VLAN routing, dynamic routing with tuned costs, network services, Internet access through PAT, and a security layer on top.

## Topology

| Link | Bandwidth | OSPF cost | Role |
|------|-----------|-----------|------|
| Porto – Braga | 100 Mbps | 10 | |
| Porto – Viseu | 100 Mbps | 10 | |
| Porto – Évora | 100 Mbps | 10 | Évora's primary link |
| Viseu – Évora | 50 Mbps | 20 | Redundancy link |
| Évora – Faro | 100 Mbps | 10 | Faro reaches HQ through Évora |
| Porto – ISP | 150 Mbps | static | Internet access (PAT) |

54 devices in total: 6 routers (Cisco 2911), a Layer 3 core switch (3650), 7 access switches (2960), 5 servers, 23 PCs, 6 access points and 6 phones.

## Features

- **VLSM addressing:** `172.20.0.0/16` split into 33 subnets sized for 20% growth, plus `/30` point-to-point links in `10.255.0.0/16`.
- **VLANs per department** (HR, Sales, Finance, Operations, Legal, IT, Servers, Wi-Fi, Guests, Management), with a dedicated management VLAN and an unused native VLAN on all trunks.
- **Inter-VLAN routing:** SVIs on the core switch at HQ, router-on-a-stick at the branches.
- **OSPF (single area)** with manually tuned costs, so Évora prefers its direct link and fails over through Viseu, and default route propagation from HQ.
- **Centralized services:** one DHCP server for every site via DHCP relay, internal DNS, file server and intranet web server.
- **Internet access** through NAT overload (PAT) on the HQ edge router.
- **ACLs:** guests can only reach the Internet; the file server is restricted to four departments; SSH management only from IT subnets.
- **Device hardening:** SSH v2 only, `enable secret`, password encryption, minimum password length, login blocking against brute force, session timeouts.
- **Switch security:** port-security (max. 2 MACs, `restrict` mode) and unused ports shut down at HQ; core switch pinned as STP root.
- **Wireless:** one WPA2-PSK access point per site, plus a separate guest network at HQ.
- **IPv6 dual-stack** between the HQ and Faro IT networks (optional feature).
- **Configuration backups** of all network devices to a TFTP server.

## Testing

| Test | What it verifies |
|------|------------------|
| 1 | Connectivity between all sites and to the Internet; DNS and HTTP from a branch |
| 2 | Frame analysis across the path: MAC, IP, TTL, 802.1Q tags, HDLC, 802.11 vs 802.3 |
| 3 | ARP request/reply behaviour and ARP tables |
| 4 | DHCP release/renew through a relay agent |
| 5 | OSPF routing tables and failover when the primary link goes down |
| 6 | NAT translations and every ACL (one allowed and one blocked test each) |

## Getting Started

1. Install **Cisco Packet Tracer 9.0** or later (free with a Cisco Networking Academy account).
2. Open `network.pkt`.
3. Use the PCs' Command Prompt for `ping` / `tracert`, or the devices' CLI for `show ip route`, `show vlan brief` and `show access-lists`.

The full design rationale, addressing plan and test results are in the technical report (in Portuguese).

## Project Structure

```
.
├── docs/
│   └── relatorio-tecnico.pdf   # technical report (PT)
├── network.pkt                 # Packet Tracer project
├── README.md
└── LICENSE
```

## Notes & Limitations

Academic project; these trade-offs are documented in the report:

- The HQ core switch and edge router are single points of failure.
- IPv6 uses static routes, so it does not fail over like IPv4.
- SSH uses 1024-bit RSA keys, below current recommendations.
- Configuration backups were taken manually, over TFTP.

## Authors

- **Guilherme Rodrigues** ([@GR0driguez](https://github.com/GR0driguez))
- **Simão Dias** ([@simonsays16](https://github.com/simonsays16))
- **Thaís Patrício** ([@thais14](https://github.com/thais14))

## License

Distributed under the MIT License. See `LICENSE` for details.
