# Advanced Networking Lab

Hands-on and reference labs for **advanced networking**: BGP policy, OSPF design, VRF/MPLS, IPv6, ISP subscriber services, QoS, Layer 2 security, high availability, DDoS mitigation, monitoring and automation, tunnels, and data center / cloud networking.

Most labs use **MikroTik RouterOS v7**. Each lab explains the concepts in simple English, then gives the topology, step-by-step config, verification and troubleshooting.

Companion repo for core ISP operations: [ISP-Network-Operations-Lab](https://github.com/rakibulhcrafat07/ISP-Network-Operations-Lab)

## Structure

| Folder | Area | Labs |
| --- | --- | --- |
| [01-Advanced-BGP](01-Advanced-BGP/) | BGP policy and scale | AS-Path-Prepending, BGP-Communities, Local-Pref-MED-Policy, iBGP-Route-Reflector, BFD-Fast-Failover, BGP-Prefix-Filtering-Security |
| [02-Advanced-OSPF](02-Advanced-OSPF/) | OSPF design | Multi-Area-OSPF, Route-Summarization, Stub-NSSA-Areas, OSPF-Authentication |
| [03-VRF-MPLS](03-VRF-MPLS/) | Routing separation and label switching | VRF-Lite, MPLS-LDP-Basics, MPLS-L3VPN-BGP-VPNv4 |
| [04-IPv6](04-IPv6/) | IPv6 deployment | IPv6-Dual-Stack, DHCPv6-Prefix-Delegation, OSPFv3, BGP-IPv6, IPv6-Firewall |
| [05-ISP-Services](05-ISP-Services/) | Subscriber services | CGNAT, PPPoE-RADIUS, Hotspot-Captive-Portal |
| [06-QoS-Traffic-Shaping](06-QoS-Traffic-Shaping/) | Bandwidth control and quality of service | Simple-Queue-Burst, Queue-Tree-PCQ, VoIP-QoS-DSCP |
| [07-Layer2-Switching](07-Layer2-Switching/) | Switching and L2 security | STP-RSTP-MSTP, LACP-Bonding, Port-Isolation-Private-VLAN, DHCP-Snooping-ARP-Inspection |
| [08-High-Availability](08-High-Availability/) | Redundancy | VRRP-Gateway-Redundancy, ECMP-Load-Sharing |
| [09-Security-DDoS](09-Security-DDoS/) | Network security and attack mitigation | Raw-Table-Protection, RTBH-Blackholing, GeoIP-Blocking, 802.1X-RADIUS, Syslog-to-Wazuh |
| [10-Monitoring-Automation](10-Monitoring-Automation/) | Visibility and automation | SNMP-LibreNMS-Zabbix, NetFlow-Traffic-Flow-ntopng, Ansible-RouterOS, Python-Netmiko, RouterOS-REST-API |
| [11-Tunnels](11-Tunnels/) | Tunnels and overlay VPNs | EoIP, IPIP, VXLAN, IKEv2-Certificates, ZeroTier-Tailscale |
| [12-Data-Center-Cloud](12-Data-Center-Cloud/) | Data center and cloud networking | Spine-Leaf-VXLAN-EVPN, AWS-Site-to-Site-VPN, AWS-VPC-Peering-Transit |
| [13-Bangladesh-ISP-Context](13-Bangladesh-ISP-Context/) | Bangladesh ISP industry: IIG/NTTN/NIX, BDIX split, caches, BTRC compliance | BD-Internet-Ecosystem, BDIX-NIX-Peering, BDIX-International-Bandwidth-Split, Cache-CDN-Integration, BTRC-Log-Retention, CGNAT-Logging-Compliance, Regulatory-Content-Filtering, Reseller-Line-Operator-Model, License-Tier-Network-Design |

## Lab Template

Every lab folder contains:
- `README.md`: objective, concepts, topology, steps, config, verification, troubleshooting, lessons learned
- `configs/`: sanitized `.rsc` / config files
- `screenshots/`: added when the lab is done on real hardware

## Status Legend

| Mark | Meaning |
| --- | --- |
| ⬜ Planned | Folder and template only |
| 📘 Reference | Written and reviewed config, not tested on hardware |
| ✅ Lab-tested | Built on real hardware, with screenshots |

## Roadmap

| Lab | Topic | Status |
| --- | --- | --- |
| `01-Advanced-BGP/AS-Path-Prepending` | Influence inbound traffic by making one path look longer | ⬜ Planned |
| `01-Advanced-BGP/BGP-Communities` | Tag routes and let the upstream apply policy (blackhole, no-export, local-pref) | ⬜ Planned |
| `01-Advanced-BGP/Local-Pref-MED-Policy` | Outbound and inbound path selection with local-pref and MED | ⬜ Planned |
| `01-Advanced-BGP/iBGP-Route-Reflector` | Scale iBGP without a full mesh | ⬜ Planned |
| `01-Advanced-BGP/BFD-Fast-Failover` | Sub-second BGP/OSPF failure detection with BFD | ⬜ Planned |
| `01-Advanced-BGP/BGP-Prefix-Filtering-Security` | Prefix lists, max-prefix, bogon filtering, RPKI basics | ⬜ Planned |
| `02-Advanced-OSPF/Multi-Area-OSPF` | Backbone and non-backbone areas, ABR roles | ⬜ Planned |
| `02-Advanced-OSPF/Route-Summarization` | Summarize at ABR/ASBR to shrink routing tables | ⬜ Planned |
| `02-Advanced-OSPF/Stub-NSSA-Areas` | Stub, totally stubby and NSSA areas | ⬜ Planned |
| `02-Advanced-OSPF/OSPF-Authentication` | Secure OSPF neighbors with authentication | ⬜ Planned |
| `03-VRF-MPLS/VRF-Lite` | Separate routing tables on one router | ⬜ Planned |
| `03-VRF-MPLS/MPLS-LDP-Basics` | Label switching with LDP | ⬜ Planned |
| `03-VRF-MPLS/MPLS-L3VPN-BGP-VPNv4` | Customer VRFs over an MPLS core with VPNv4 | ⬜ Planned |
| `04-IPv6/IPv6-Dual-Stack` | Run IPv4 and IPv6 side by side | ⬜ Planned |
| `04-IPv6/DHCPv6-Prefix-Delegation` | Delegate prefixes to customer routers | ⬜ Planned |
| `04-IPv6/OSPFv3` | OSPF for IPv6 | ⬜ Planned |
| `04-IPv6/BGP-IPv6` | IPv6 eBGP with upstream | ⬜ Planned |
| `04-IPv6/IPv6-Firewall` | Filter rules for IPv6 (ICMPv6 essentials) | ⬜ Planned |
| `05-ISP-Services/CGNAT` | Carrier-grade NAT, port blocks, logging | ⬜ Planned |
| `05-ISP-Services/PPPoE-RADIUS` | PPPoE server with RADIUS authentication and accounting | ⬜ Planned |
| `05-ISP-Services/Hotspot-Captive-Portal` | Hotspot with login page and user profiles | ⬜ Planned |
| `06-QoS-Traffic-Shaping/Simple-Queue-Burst` | Per-user limits with burst | ⬜ Planned |
| `06-QoS-Traffic-Shaping/Queue-Tree-PCQ` | Fair sharing with queue tree and PCQ | ⬜ Planned |
| `06-QoS-Traffic-Shaping/VoIP-QoS-DSCP` | Mark and prioritize voice traffic | ⬜ Planned |
| `07-Layer2-Switching/STP-RSTP-MSTP` | Loop prevention and root bridge design | ⬜ Planned |
| `07-Layer2-Switching/LACP-Bonding` | Link aggregation for bandwidth and redundancy | ⬜ Planned |
| `07-Layer2-Switching/Port-Isolation-Private-VLAN` | Stop client-to-client traffic on shared segments | ⬜ Planned |
| `07-Layer2-Switching/DHCP-Snooping-ARP-Inspection` | Block rogue DHCP and ARP spoofing | ⬜ Planned |
| `08-High-Availability/VRRP-Gateway-Redundancy` | Two routers sharing one virtual gateway | ⬜ Planned |
| `08-High-Availability/ECMP-Load-Sharing` | Equal-cost multipath across links | ⬜ Planned |
| `09-Security-DDoS/Raw-Table-Protection` | Drop early in the raw table to save CPU | ⬜ Planned |
| `09-Security-DDoS/RTBH-Blackholing` | Remote triggered blackhole with BGP communities | ⬜ Planned |
| `09-Security-DDoS/GeoIP-Blocking` | Country-based address lists | ⬜ Planned |
| `09-Security-DDoS/802.1X-RADIUS` | Port-based authentication | ⬜ Planned |
| `09-Security-DDoS/Syslog-to-Wazuh` | Send router logs to Wazuh SIEM and build alerts | ⬜ Planned |
| `10-Monitoring-Automation/SNMP-LibreNMS-Zabbix` | SNMP polling and alerting | ⬜ Planned |
| `10-Monitoring-Automation/NetFlow-Traffic-Flow-ntopng` | Flow export and traffic analysis | ⬜ Planned |
| `10-Monitoring-Automation/Ansible-RouterOS` | Config deployment and backups with Ansible | ⬜ Planned |
| `10-Monitoring-Automation/Python-Netmiko` | Scripted CLI automation | ⬜ Planned |
| `10-Monitoring-Automation/RouterOS-REST-API` | Automation with the RouterOS v7 REST API | ⬜ Planned |
| `11-Tunnels/EoIP` | Ethernet over IP (Layer 2 tunnel) | ⬜ Planned |
| `11-Tunnels/IPIP` | IP-in-IP tunnel | ⬜ Planned |
| `11-Tunnels/VXLAN` | VXLAN on RouterOS v7 | ⬜ Planned |
| `11-Tunnels/IKEv2-Certificates` | IKEv2 remote access with certificates | ⬜ Planned |
| `11-Tunnels/ZeroTier-Tailscale` | Overlay networks for remote sites | ⬜ Planned |
| `12-Data-Center-Cloud/Spine-Leaf-VXLAN-EVPN` | Modern DC fabric design | ⬜ Planned |
| `12-Data-Center-Cloud/AWS-Site-to-Site-VPN` | On-prem MikroTik to AWS VPC over IPsec | ⬜ Planned |
| `12-Data-Center-Cloud/AWS-VPC-Peering-Transit` | VPC peering and Transit Gateway basics | ⬜ Planned |
| `13-Bangladesh-ISP-Context/BD-Internet-Ecosystem` | Submarine cable / ITC → IIG → NTTN → ISP → user: where each layer sits and how traffic flows | ⬜ Planned |
| `13-Bangladesh-ISP-Context/BDIX-NIX-Peering` | eBGP peering with a National Internet Exchange (BDIX / ISPAB-NIX): what to announce and accept | ⬜ Planned |
| `13-Bangladesh-ISP-Context/BDIX-International-Bandwidth-Split` | Separate BDIX (local) and international bandwidth: BDIX prefix address-list, mangle, queues per package | ⬜ Planned |
| `13-Bangladesh-ISP-Context/Cache-CDN-Integration` | Connecting content caches (Google GGC, Meta FNA, Akamai etc.) and steering traffic to them with BGP | ⬜ Planned |
| `13-Bangladesh-ISP-Context/BTRC-Log-Retention` | Keep user history, SNMP traffic and bandwidth-utilisation logs: syslog, RADIUS accounting, storage sizing | ⬜ Planned |
| `13-Bangladesh-ISP-Context/CGNAT-Logging-Compliance` | CGNAT with port-block logging so a public IP + port + time maps back to one subscriber | ⬜ Planned |
| `13-Bangladesh-ISP-Context/Regulatory-Content-Filtering` | Applying regulator block orders: DNS (RPZ) and address-list based blocking, change logging | ⬜ Planned |
| `13-Bangladesh-ISP-Context/Reseller-Line-Operator-Model` | Reseller / local operator design: VLAN per reseller, PPPoE + RADIUS, per-reseller bandwidth | ⬜ Planned |
| `13-Bangladesh-ISP-Context/License-Tier-Network-Design` | How licence tier (Nationwide / Divisional / District / Upazila) shapes upstream, NTTN and POP design | ⬜ Planned |

## Sanitization Rule

Use documentation values only (RFC 5737 IPs, RFC 5398 / private ASNs, RFC 3849 for IPv6 `2001:db8::/32`). Remove client names, real public IPs, ASNs, MACs, serial numbers, passwords and secrets before committing.

## License

MIT
