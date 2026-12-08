# 13 - Bangladesh ISP Context

Labs based on how the **Bangladesh internet industry** is actually built and regulated. Generic networking courses do not cover these, but every Bangladeshi ISP engineer deals with them.

## Background (from public sources)

- **Layered supply chain.** International traffic enters through **IIGs** (International Internet Gateways), then the **NTTN** (Nationwide Telecommunication Transmission Network) carries it across the country to ISPs. The first private IIG licence was issued in **2008**, and ISPs and mobile operators have publicly questioned whether the IIG layer adds value.
- **Local exchanges.** **BDIX** started in Dhaka in **2004** (Sustainable Development Networking Foundation). By 2025 Bangladesh had **eight** BTRC-licensed National Internet Exchanges, yet a 2025 study found only about **7.6%** of networks peer locally.
- **Cache servers.** A **2021** BTRC order barred cache servers for all except nationwide ISPs, IIGs, NIXs and mobile operators; BTRC later **repealed** it and allowed all ISPs to run caches.
- **Log retention.** ISP guidelines require **user history, system failure, SNMP traffic and bandwidth-utilisation** logs kept daily for at least **three months**; a later BTRC draft proposed **six months live + six months storage**.
- **Licence tiers.** Since the 2020 guidelines, ISP licences are **Nationwide, Divisional, District and Upazila/Thana**; BTRC has since proposed consolidating tiers.
- **Lawful interception.** Licensed operators must support lawful interception; 2025 reforms added controls such as pre-approval, time limits and event logging.

> Regulations change. Always check the **current BTRC guideline** before applying a design in production. These labs cover the **technical side** only.

## Labs

| Lab | Topic | Status |
|---|---|---|
| [BD-Internet-Ecosystem](BD-Internet-Ecosystem/) | Submarine cable / ITC → IIG → NTTN → ISP → user: where each layer sits and how traffic flows | Planned |
| [BDIX-NIX-Peering](BDIX-NIX-Peering/) | eBGP peering with a National Internet Exchange (BDIX / ISPAB-NIX): what to announce and accept | Planned |
| [BDIX-International-Bandwidth-Split](BDIX-International-Bandwidth-Split/) | Separate BDIX (local) and international bandwidth: BDIX prefix address-list, mangle, queues per package | Planned |
| [Cache-CDN-Integration](Cache-CDN-Integration/) | Connecting content caches (Google GGC, Meta FNA, Akamai etc.) and steering traffic to them with BGP | Planned |
| [BTRC-Log-Retention](BTRC-Log-Retention/) | Keep user history, SNMP traffic and bandwidth-utilisation logs: syslog, RADIUS accounting, storage sizing | Planned |
| [CGNAT-Logging-Compliance](CGNAT-Logging-Compliance/) | CGNAT with port-block logging so a public IP + port + time maps back to one subscriber | Planned |
| [Regulatory-Content-Filtering](Regulatory-Content-Filtering/) | Applying regulator block orders: DNS (RPZ) and address-list based blocking, change logging | Planned |
| [Reseller-Line-Operator-Model](Reseller-Line-Operator-Model/) | Reseller / local operator design: VLAN per reseller, PPPoE + RADIUS, per-reseller bandwidth | Planned |
| [License-Tier-Network-Design](License-Tier-Network-Design/) | How licence tier (Nationwide / Divisional / District / Upazila) shapes upstream, NTTN and POP design | Planned |

## Sources

- [APNIC Blog — Bridging connectivity and collaboration gaps in Bangladesh (2025)](https://blog.apnic.net/2025/03/26/bridging-connectivity-and-collaboration-gaps-in-bangladesh/)
- [RIPE Labs — Bangladesh's Internet transformation (2025)](https://labs.ripe.net/author/mdkamruzzaman-khan-2/bangladeshs-internet-transformation-from-satellite-shadows-to-digital-highways/)
- [The Daily Star — How regulatory hurdles keep internet price high and speed low](https://www.thedailystar.net/business/news/how-regulatory-hurdles-keep-internet-price-high-and-speed-low-3758861)
- [TBS — Cache servers allowed for all internet providers](https://www.tbsnews.net/node/1008711)
- [The Daily Star — ISP log retention rule](https://www.thedailystar.net/node/3400506)
- [The Financial Express — ISPs to keep records of users for one year](https://today.thefinancialexpress.com.bd/print/isps-to-keep-records-of-users-for-one-year-1692638399)
- [The Daily Star — 286 ISPs to be disconnected (licence categories)](https://images.thedailystar.net/node/3065936)
- [Communications Today — BTRC ordinance, lawful interception reform](https://www.communicationstoday.co.in/?p=394650)
