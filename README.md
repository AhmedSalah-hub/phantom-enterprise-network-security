<div align="center">
  <img src="assets/banner.svg" width="100%" alt="PHANTOM NETWORK — Enterprise Multi-Zone Network Security Architecture" />
</div>

<div align="center">
  <img src="https://img.shields.io/badge/Cisco_Packet_Tracer-9.0.1-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white" alt="Cisco Packet Tracer 9.0.1" />
  <img src="https://img.shields.io/badge/NTI_Track-S006_Final_Project-059669?style=for-the-badge&logo=shield&logoColor=white" alt="NTI S006 Final Project" />
  <img src="https://img.shields.io/badge/VLSM-10.10.10.0%2F24-0F172A?style=for-the-badge&logo=serverless&logoColor=38BDF8" alt="VLSM 10.10.10.0/24" />
  <img src="https://img.shields.io/badge/Devices-47_Total_(26_Managed)-1E293B?style=for-the-badge" alt="47 Devices" />
  <img src="https://img.shields.io/badge/Secrets-0_Exposed_(Redacted)-10B981?style=for-the-badge&logo=letsencrypt&logoColor=white" alt="Secrets Redacted" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-38BDF8?style=for-the-badge" alt="MIT License" /></a>
</div>

<br/>

<div align="center">
  <a href="topology/PRO-R16-PROJECT-2026.pkt"><strong>Download Topology (.pkt)</strong></a> ·
  <a href="docs/PHANTOM-Full-Defense-Documentation-EN.pdf"><strong>Full Defense Docs (57 pp.)</strong></a> ·
  <a href="docs/PHANTOM-Project-Configurations-Explained-EN.pdf"><strong>Configs Explained (29 pp.)</strong></a> ·
  <a href="inventory/PHANTOM_IP_ADDRESSING.csv"><strong>VLSM CSV</strong></a> ·
  <a href="audit-history/README.md"><strong>Audit History</strong></a>
</div>

---

## Executive Summary

**PHANTOM NETWORK** is an enterprise-grade, multi-zone network security capstone built in **Cisco Packet Tracer 9.0.1** for the **NTI Professional Security Administrator (S006)** track. The entire architecture runs on a single **`10.10.10.0/24`** address block partitioned via VLSM across **47 devices** (12 ISR4321 routers, 1 ASA 5506-X firewall, 13 Catalyst 2960-24TT switches, 13 PCs, 5 servers, and 3 PDUs) and **45 physical links**.

- **Defense-in-Depth Across Every Layer:** Combines authenticated OSPF Area 0 routing, device-wide baseline hardening, role-based CLI parser views, site-to-site IPsec VPN, centralized AAA (`TACACS+` -> `RADIUS` -> `Local`), authenticated NTP & central Syslog, inline IOS IPS, Layer 2 switching defenses, Zone-Based Policy Firewall (ZPF), dual-stack IPv4/IPv6 ACLs with BCP 38 anti-spoofing, and a 3-zone Cisco ASA 5506-X firewall.
- **Audit-Driven Hardening Lifecycle:** An independent read-only audit on **December 25, 2026** identified 23 findings (`F-001`–`F-023`), which were systematically remediated, cleaned up, and live-tested on **December 30–31, 2026** prior to final packaging. Full pre-remediation artifacts are preserved in [`audit-history/`](audit-history/README.md).
- **Strict Evidence Standard:** *Live-tested = PASS · Config-only = PARTIAL · Simulator-unsupported = explicitly documented limitation with exact CLI evidence.* No feature is overstated.
- **Zero Secrets Published:** All passwords, enable secrets, OSPF MD5 keys, TACACS+/RADIUS shared secrets, NTP keys, and IPsec PSKs are strictly `[REDACTED]` across all documentation and CSV exports.

---

## Network Topology & Security Zones

Every security feature lives in its own dedicated edge zone attached to an MD5-authenticated **OSPF Area 0** core mesh (`R8`, `R9`, `R10`, `R12`).

```mermaid
flowchart TB
    subgraph CORE["OSPF Area 0 Core Mesh (MD5 Key-ID 1 · Passive LANs)"]
        R10["R10 · Hub (10.10.10.10) · Local AAA"]
        R12["R12 · Hub (12.12.12.12) · Local AAA"]
        R9["R9 · Hub (9.9.9.9) · ASA Static Redist."]
        R8["R8 · Hub (8.8.8.8)"]
        R10 ---|"10.10.10.124/30"| R12
        R10 ---|"10.10.10.120/30"| R9
        R12 ---|"10.10.10.132/30"| R8
        R9 ---|"10.10.10.136/30"| R8
    end

    subgraph Z_R1["R1 · Role-Based CLI Views"]
        R1["R1 (1.1.1.1) · Monitor / Network / Security"]
        S11["S11 · .26"]
        PC0["PC0 · .27"]
        R1 --- S11 --- PC0
    end

    subgraph Z_R2["R2 · IPsec VPN Site A"]
        R2["R2 (2.2.2.2) · Se0/1/0 .117"]
        S5["S5 · .34"]
        PC1["PC1 · .35 (.32/29)"]
        R2 --- S5 --- PC1
    end

    subgraph Z_R11["R11 · IPsec VPN Site B"]
        R11["R11 (11.11.11.11) · Se0/1/0 .130"]
        S10["S10 · .82"]
        PC11["PC11 · .83 (.80/29)"]
        R11 --- S10 --- PC11
    end

    subgraph Z_R3["R3 · Server AAA, Syslog & NTP"]
        R3["R3 (3.3.3.3) · TACACS+ -> RADIUS -> Local"]
        S4["S4 · .18"]
        SRVT["SRV-TACACS · .19"]
        SRVN["SRV-SYSLOG-NTP · .20"]
        SRVR["SRV-RADIUS · .21"]
        R3 --- S4
        S4 --- SRVT
        S4 --- SRVN
        S4 --- SRVR
    end

    subgraph Z_R4["R4 · Inline IOS IPS"]
        R4["R4 (4.4.4.4) · R4-IPS out"]
        S3["S3 · .42"]
        PC2["PC2 · .43 (.40/29)"]
        R4 --- S3 --- PC2
    end

    subgraph Z_R5["R5 · Layer 2 Security Ring"]
        R5["R5 (5.5.5.5) · ROAS (VLAN 10/20/30/99)"]
        S2["S2 · .91 (Mgmt V30)"]
        S1["S1 · .90 (V10)"]
        S6["S6 · .92 (V20)"]
        PC3["PC3 · .98 (V10)"]
        PC4["PC4 · .106 (V20)"]
        R5 --- S2
        S2 --- S1
        S2 --- S6
        S1 --- S6
        S1 --- PC3
        S6 --- PC4
    end

    subgraph Z_ASA["ASA 5506-X · 3-Zone Firewall"]
        ASA["ASA · Out 0 / DMZ 50 / In 100"]
        S13["S13 · .50"]
        SRVD["SRV-ASA-DMZ · .51 (DMZ .48/29)"]
        S12["S12 · .58"]
        PC12["PC12 · .59 (Inside .56/29)"]
        ASA --- S13 --- SRVD
        ASA --- S12 --- PC12
    end

    subgraph Z_R6["R6 · Zone-Based Policy Firewall"]
        R6["R6 (6.6.6.6) · IN / DMZ / OUT"]
        S7["S7 · .66"]
        SRVW["SRV-WEB · .67 (DMZ .64/29)"]
        S8["S8 · .74"]
        PC5["PC5 · .75 (IN .72/29)"]
        R6 --- S7 --- SRVW
        R6 --- S8 --- PC5
    end

    subgraph Z_R7["R7 · Dual-Stack ACL & Anti-Spoof"]
        R7["R7 (7.7.7.7) · IPv4 + IPv6 ACL + BCP 38"]
        S9["S9 · .7"]
        PC68["PC6–PC8 · .2–.4 (ICMP Only)"]
        PC910["PC9–PC10 · .5–.6 (ICMP + HTTP)"]
        R7 --- S9
        S9 --- PC68
        S9 --- PC910
    end

    R1 ---|"10.10.10.112/30"| R10
    R2 ---|"10.10.10.116/30"| R10
    R11 ---|"10.10.10.128/30"| R12
    R3 ---|"10.10.10.140/30"| R9
    R4 ---|"10.10.10.144/30"| R9
    R5 ---|"10.10.10.148/30"| R9
    ASA ---|"10.10.10.152/30"| R9
    R6 ---|"10.10.10.156/30"| R8
    R7 ---|"10.10.10.160/30"| R8
    R2 <-.->|"IPsec ESP Tunnel (AES-128 / SHA / DH5)"| R11
```

---

## Security Architecture & Defense-in-Depth Matrix

| # | Security Control | Device(s) | Key Implementation Details (Secrets Redacted) | Status |
|---|---|---|---|---|
| 1 | **VLSM Addressing** | All 47 devices | Single `10.10.10.0/24`: `1 × /28`, `12 × /29`, `13 × /30` · `164` used (`.0–.163`), `92` spare (`.164–.255`), `0` overlaps | **PASS** |
| 2 | **Global Hardening Baseline** | `R1`–`R12`, `S1`–`S13`, `ASA` | Unique hostnames, `enable secret`, `service password-encryption`, `security passwords min-length 8` (routers), `login block-for 120 attempts 3 within 60` (routers), `exec-timeout 5 0`, aux line password (routers), SSHv2-only, MOTD banners, `startup == running` | **PASS** *(PT switch/ASA limits noted below)* |
| 3 | **OSPF Routing + MD5 Auth** | `R1`–`R12` | `router ospf 1` Area `0`, unique router-IDs (`1.1.1.1`–`12.12.12.12`), MD5 key-id `1` across 36 interface instances, `passive-interface default`, `R9` redistributes static ASA `/29` routes (`redistribute static subnets`) | **PASS** |
| 4 | **Role-Based CLI Views** | `R1` | 3 least-privilege parser views under `aaa new-model`: `VIEW_MONITOR` (read-only status), `VIEW_SECURITY` (ACLs/logs/users), `VIEW_NETWORK` (interface addressing/description only) | **PASS** |
| 5 | **Site-to-Site IPsec VPN** | `R2` <-> `R11` | IKEv1 Policy 10 (`aes 128`, `pre-share`, DH `group 5`), `VPN-SET` (`esp-aes 128 esp-sha-hmac`), mirror `VPN-TRAFFIC` ACLs (`10.10.10.32/29` <-> `10.10.10.80/29`) on `Se0/1/0` | **PASS** |
| 6 | **Server-Based AAA** | `R3`, `SRV-TACACS`, `SRV-RADIUS` | `NETWORK-AAA` method list order: **m1** `TACACS+` (`.19`, TCP) -> **m2** `RADIUS` (`.21`, UDP `1645`) -> **m3** `local`; `CONSOLE-LOCAL` preserves physical access | **PASS** |
| 7 | **Central Syslog & Auth NTP** | `R3`, `SRV-SYSLOG-NTP` | `logging 10.10.10.20` with millisecond timestamps; MD5-authenticated NTP (`ntp authenticate`, `trusted-key 1`, `key 1`) synced at **Stratum 2** (`sys.peer .20`) | **PASS** |
| 8 | **Inline IOS IPS** | `R4` | `ip ips config location flash: retries 1`, `ip ips name R4-IPS`, `category ios_ips basic` (`retired false`), bound `out` on LAN `Gi0/0/0` toward `PC2` | **PARTIAL** *(PT ships no signatures)* |
| 9 | **Layer 2 Security Chain** | `R5`, `S1`–`S13` | Router-on-a-stick (`VLAN 10` PC3, `VLAN 20` PC4, `VLAN 30` Mgmt, native `99` no IP, black-hole `1000` shut), trunk pruning, `ip dhcp snooping` (`trust` on trunks, `limit rate 10` on access), sticky Port Security (`violation restrict`), PortFast + BPDU Guard | **PARTIAL** *(DAI/IPSG PT-blocked)* |
| 10 | **Zone-Based Policy Firewall** | `R6` | Zones `IN` (`PC5`), `DMZ` (`SRV-WEB .67`), `OUT` (core). `IN->OUT` inspect all; `OUT->DMZ` inspect `ftp/http/https/dns` + drop default; `IN->DMZ` inspect `http/https` + drop default; no return/inward zone-pairs (default drop) | **PASS** |
| 11 | **Dual-Stack ACL & Anti-Spoof** | `R7` | `R7-LAN-POLICY` (IPv4) & `R7-IPV6-POLICY` (`2001:DB8:7:1::/64`, preserving `nd-ns`/`nd-na`): `PC6`–`PC8` ICMP echo only; `PC9`–`PC10` ICMP echo + HTTP (`80`); explicit denies. `R7-WAN-ANTI-SPOOF` (BCP 38) denies `10.10.10.0/28` inbound on `Se0/1/0` | **PASS** |
| 12 | **Local AAA Baseline** | `R10`, `R12` | `aaa new-model` + `aaa authentication login default local`, hashed privilege-15 admin account, SSHv2-only remote access — contrasted deliberately with `R3` server AAA | **PASS** |
| 13 | **ASA 5506-X 3-Zone Firewall** | `ASA` | `inside` (`.57/29`, level **100**, `PC12`), `dmz` (`.49/29`, level **50**, `SRV-ASA-DMZ .51`), `outside` (`.154/30`, level **0**, R9 `.153`). `CORE-TO-DMZ` (9 scoped services to `.51`) bound `in` on `outside`; global inspect `dns/ftp/icmp/tftp`; SSH inside-only; dead `OUTSIDE-TO-DMZ` removed | **PASS** *(PT CLI syntax limits noted)* |

---

## VLSM Addressing Plan (`10.10.10.0/24`)

Allocated largest-first with **zero overlaps and zero duplicate IPs** (programmatically audited):

| Allocation Tier | Count | Prefix | Mask | Range | Addresses |
|---|---:|---|---|---|---:|
| Largest User LAN (`R7` ACL/IPv6) | 1 | `/28` | `255.255.255.240` | `10.10.10.0` – `10.10.10.15` | 16 |
| Small LANs, DMZs, VLANs & Mgmt | 12 | `/29` | `255.255.255.248` | `10.10.10.16` – `10.10.10.111` | 96 |
| Point-to-Point Transit Links | 13 | `/30` | `255.255.255.252` | `10.10.10.112` – `10.10.10.163` | 52 |
| **Reserved Growth Space (Spare)** | — | — | — | `10.10.10.164` – `10.10.10.255` | **92** |
| **Total** | **26 subnets** | **`/24`** | `255.255.255.0` | `10.10.10.0` – `10.10.10.255` | **256** |

> Full interface-level CSV export (76 IPv4/IPv6 records): [`inventory/PHANTOM_IP_ADDRESSING.csv`](inventory/PHANTOM_IP_ADDRESSING.csv) · Full 469-row physical port & cable inventory: [`inventory/PHANTOM_DEVICE_INVENTORY.csv`](inventory/PHANTOM_DEVICE_INVENTORY.csv)

<details>
<summary><strong>Click to expand complete 26-subnet VLSM breakdown (13 LANs + 13 Transit Links)</strong></summary>

### LAN & VLAN Subnets (13)

| Zone / Purpose | Network / Prefix | Mask | Gateway | Hosts / Devices |
|---|---|---|---|---|
| `R7` ACL / IPv6 LAN | `10.10.10.0/28` | `.240` | `R7` `.1` | `PC6–PC10` `.2–.6`, `S9` `.7` *(IPv6: `2001:DB8:7:1::/64`, GW `::1`, PCs `::2–::6`)* |
| `R3` AAA / Syslog / NTP LAN | `10.10.10.16/29` | `.248` | `R3` `.17` | `S4` `.18`, `SRV-TACACS` `.19`, `SRV-SYSLOG-NTP` `.20`, `SRV-RADIUS` `.21` |
| `R1` CLI Views LAN | `10.10.10.24/29` | `.248` | `R1` `.25` | `S11` `.26`, `PC0` `.27` |
| `R2` IPsec VPN Site A LAN | `10.10.10.32/29` | `.248` | `R2` `.33` | `S5` `.34`, `PC1` `.35` |
| `R4` IPS LAN | `10.10.10.40/29` | `.248` | `R4` `.41` | `S3` `.42`, `PC2` `.43` |
| `ASA` DMZ Segment | `10.10.10.48/29` | `.248` | `ASA` `.49` | `S13` `.50`, `SRV-ASA-DMZ` `.51` |
| `ASA` Inside Enclave | `10.10.10.56/29` | `.248` | `ASA` `.57` | `S12` `.58`, `PC12` `.59` |
| `R6` ZPF DMZ Segment | `10.10.10.64/29` | `.248` | `R6` `.65` | `S7` `.66`, `SRV-WEB` `.67` |
| `R6` ZPF Inside LAN | `10.10.10.72/29` | `.248` | `R6` `.73` | `S8` `.74`, `PC5` `.75` |
| `R11` IPsec VPN Site B LAN | `10.10.10.80/29` | `.248` | `R11` `.81` | `S10` `.82`, `PC11` `.83` |
| `R5` VLAN 30 Management | `10.10.10.88/29` | `.248` | `R5` `.89` | `S1` `.90`, `S2` `.91`, `S6` `.92` |
| `R5` VLAN 10 `USERS_10` | `10.10.10.96/29` | `.248` | `R5` `.97` | `PC3` `.98` |
| `R5` VLAN 20 `USERS_20` | `10.10.10.104/29` | `.248` | `R5` `.105` | `PC4` `.106` |

### Point-to-Point Transit Links (13 × `/30`)

| Link | Network | Endpoint A | Endpoint B | Media |
|---|---|---|---|---|
| `R1` <-> `R10` | `10.10.10.112/30` | `R1 Se0/1/0` `.113` | `R10 Se0/1/0` `.114` | Serial |
| `R2` <-> `R10` | `10.10.10.116/30` | `R2 Se0/1/0` `.117` | `R10 Se0/1/1` `.118` | Serial |
| `R9` <-> `R10` | `10.10.10.120/30` | `R10 Se0/2/0` `.121` | `R9 Se0/1/0` `.122` | Serial |
| `R10` <-> `R12` | `10.10.10.124/30` | `R10 Se0/2/1` `.125` | `R12 Se0/1/0` `.126` | Serial |
| `R11` <-> `R12` | `10.10.10.128/30` | `R12 Se0/1/1` `.129` | `R11 Se0/1/0` `.130` | Serial |
| `R8` <-> `R12` | `10.10.10.132/30` | `R12 Se0/2/0` `.133` | `R8 Se0/2/0` `.134` | Serial |
| `R8` <-> `R9` | `10.10.10.136/30` | `R9 Se0/2/1` `.137` | `R8 Se0/2/1` `.138` | Serial |
| `R3` <-> `R9` | `10.10.10.140/30` | `R9 Se0/1/1` `.141` | `R3 Se0/1/0` `.142` | Serial |
| `R4` <-> `R9` | `10.10.10.144/30` | `R9 Se0/2/0` `.145` | `R4 Se0/1/1` `.146` | Serial |
| `R5` <-> `R9` | `10.10.10.148/30` | `R9 Gi0/0/0` `.149` | `R5 Gi0/0/1` `.150` | GigabitEthernet |
| `R9` <-> `ASA` | `10.10.10.152/30` | `R9 Gi0/0/1` `.153` | `ASA Gi1/3` `.154` | GigabitEthernet |
| `R6` <-> `R8` | `10.10.10.156/30` | `R8 Se0/1/0` `.157` | `R6 Se0/1/0` `.158` | Serial |
| `R7` <-> `R8` | `10.10.10.160/30` | `R8 Se0/1/1` `.161` | `R7 Se0/1/0` `.162` | Serial |

</details>

---

## End-to-End Live Verification Evidence (Dec 30–31, 2026)

| Test Scenario | Path / Flow | Live Result | Control(s) Proven |
|---|---|---|---|
| **OSPF Core Adjacencies** | `R1`–`R12` Area 0 MD5 | **PASS** — `R9`: **5 FULL** neighbors · `R8`: **4 FULL** neighbors | Authenticated dynamic routing & core redundancy |
| **Board Test — ICMP Split** | `PC6`–`PC8` -> `PC11` (`.83`) | **PASS** — `PC6` **4/4** replies; `PC7`/`PC8` replied | `/28` mask (`.240`), `R7-LAN-POLICY` echo permit, OSPF reachability |
| **Board Test — HTTP Split** | `PC9`–`PC10` -> `SRV-WEB` (`.67`) | **PASS** — Web page loaded live on both hosts | `R7` least-service ACL (`www` for `.5`/`.6` only) + `R6` ZPF `OUT->DMZ` HTTP inspect |
| **Firewall Deny-Proof** | `PC6` ping -> `SRV-WEB` (`.67`) | **PASS (Dropped by Design)** — No reply | `R6` ZPF `OUT->DMZ` permits `ftp/http/https/dns` only; ICMP hits `class-default drop` |
| **Site-to-Site IPsec VPN** | `PC1` (`.35`) <-> `PC11` (`.83`) | **PASS** — Phase 1 `QM_IDLE ACTIVE` · `encaps/decaps 3/3` | Symmetric IKEv1/ESP AES-128 + SHA-HMAC tunnel encryption across core |
| **AAA Fallback & Auth NTP** | `R3` <-> `.19` / `.21` / `.20` | **PASS** — Fallback order verified · NTP **Stratum 2** (`sys.peer .20`) | `TACACS+ -> RADIUS -> Local` resilience & authenticated clock sync |
| **ASA Stateful Zones** | `inside (100)` / `dmz (50)` / `outside (0)` | **PASS** — HTTP/HTTPS/FTP passed; dead `OUTSIDE-TO-DMZ` removed | Level-based trust enforcement & scoped `CORE-TO-DMZ` (9 lines) |

---

## Audit-Driven Hardening Lifecycle

This repository documents the full engineering progression rather than presenting only a polished snapshot:

1. **Dec 25, 2026 — Independent Read-Only Audit:** Audited the earlier `279,862`-byte topology build (`SHA256: 713121...`) and logged 23 findings (`F-001`–`F-023`) covering management-plane gaps, IPv6/anti-spoofing ACLs, NTP auth, switch port hardening, and ASA cleanup.
2. **Dec 30–31, 2026 — Remediation & Live Testing:** Fixed every actionable Critical/High/Medium finding (`F-001`–`F-006`, `F-008`–`F-011`, `F-019`), removed duplicate RADIUS and dead ACLs, re-ran live verification across all zones, and verified `running-config == startup-config` across all 26 managed devices.
3. **Final Package (`322,440` bytes):** [`topology/PRO-R16-PROJECT-2026.pkt`](topology/PRO-R16-PROJECT-2026.pkt) (`SHA256: 47292950CF505EE1A80071A63A3F9FFB899B1EB94D7C879F9FA7393C00406C99`).

See [`audit-history/README.md`](audit-history/README.md) for the complete finding-by-finding remediation tracker and archived Dec 25 reports.

---

## Transparent Simulator Limitations & Scope Register

| Item | Reality in Packet Tracer 9.0.1 | Real-World / Production Equivalent |
|---|---|---|
| **`R4` / `R7` IPS Signatures** | PT ISR4321 ships empty `sigdef-*.xml` files with zero active signatures (`R4-IPS` config itself is complete). | Load signed `.pkg` signature package to `flash:` and verify `show ip ips signatures`. |
| **`S1`/`S2`/`S6` DAI & IP Source Guard** | PT Catalyst 2960-24TT rejects `ip verify source` and lacks full DAI/static-binding enforcement; hosts are static IP (0 DHCP bindings). | Configure static DHCP snooping bindings first, then enable DAI + IP Source Guard. |
| **Switch Password Policy** | PT 2960 rejects `security passwords min-length` and `login block-for` (enforced on routers `R1`–`R12`). | Enforce min-length, lockout, and 802.1X/TACACS+ on enterprise Catalyst IOS XE. |
| **ASA CLI Syntax Limits** | PT `5506_9.6` rejects `banner`, `username ... privilege 15`, `ssh version 2`, and console timeout syntax. | Standard ASA 9.x supports full privilege/SSHv2/banner hardening. |
| **IPv6 Scope** | Implemented and ACL-filtered strictly on `R7`'s LAN (`2001:DB8:7:1::/64`); core remains IPv4. | Extend dual-stack OSPFv3 and IPv6 ACLs across core transit links. |
| **DNS in ZPF / ASA** | Explicitly permitted in policy (`OUT->DMZ` & `CORE-TO-DMZ`); no DNS server deployed, so HTTP tests used IP addresses. | Deploy internal DNS server and validate resolution through inspected paths. |

---

## Repository Structure

```text
phantom-enterprise-network-security/
├── README.md                                          # Project overview, topology, VLSM, verification & limits
├── LICENSE                                            # MIT License
├── .gitignore                                         # OS / IDE / Packet Tracer temp exclusions
├── assets/
│   └── banner.svg                                     # Hero architecture banner
├── topology/
│   └── PRO-R16-PROJECT-2026.pkt                       # Final remediated Packet Tracer 9.0.1 file (322,440 bytes)
├── docs/
│   ├── PHANTOM-Full-Defense-Documentation-EN.pdf      # 57-page full architecture, alternatives & Q&A defense guide
│   └── PHANTOM-Project-Configurations-Explained-EN.pdf # 29-page device-by-device redacted CLI explanation & index
├── inventory/
│   ├── PHANTOM_IP_ADDRESSING.csv                      # 76-row IPv4 VLSM & IPv6 addressing matrix
│   └── PHANTOM_DEVICE_INVENTORY.csv                   # 469-row complete device, interface & cabling inventory
└── audit-history/
    ├── README.md                                      # Timeline & remediation mapping (Dec 25 -> Dec 31)
    ├── PHANTOM_FINAL_AUDIT_REPORT.md                  # Pre-remediation independent audit report (Dec 25)
    ├── PHANTOM_FINDINGS.csv                           # 23 pre-remediation findings (F-001–F-023)
    ├── PHANTOM_REMAINING_ACTIONS.md                   # Remediation plan executed Dec 30–31
    ├── PHANTOM_TEST_EVIDENCE.md                       # Pre-remediation verification matrix
    └── PHANTOM_FINAL_HANDOFF.md                       # Dec 25 technical handoff note
```

---

## Quick Start — Open & Verify Locally

1. **Clone the repository** and verify the Packet Tracer file integrity:
   ```bash
   git clone https://github.com/AhmedSalah-hub/phantom-enterprise-network-security.git
   cd phantom-enterprise-network-security
   sha256sum topology/PRO-R16-PROJECT-2026.pkt
   # Expected: 47292950cf505ee1a80071a63a3f9ffb899b1eb94d7c879f9fa7393c00406c99
   ```
   *(Original submission filename: `PRO-R16- PROJECT-2026.pkt` — renamed without the extra space for clean URLs.)*
2. **Open** `topology/PRO-R16-PROJECT-2026.pkt` in **Cisco Packet Tracer 9.0.1+** and wait ~30 seconds for STP and OSPF Area 0 adjacencies to converge (`FULL`).
3. **Run read-only verification commands** across the security zones:
   ```ios
   ! OSPF Core (R8 / R9 / R10 / R12)
   show ip ospf neighbor
   show ip route ospf

   ! IPsec VPN (R2 / R11) — trigger with ping 10.10.10.83 from PC1
   show crypto isakmp sa
   show crypto ipsec sa

   ! Server AAA & Authenticated NTP (R3)
   show ntp status
   show aaa servers

   ! Zone-Based Firewall (R6) & Dual-Stack ACLs (R7)
   show zone-pair security
   show policy-map type inspect zone-pair
   show ipv6 access-list
   show access-lists

   ! ASA 5506-X & Layer 2 Switches (S1 / S2 / S6)
   show nameif
   show access-list CORE-TO-DMZ
   show ip dhcp snooping
   show port-security
   ```
4. **Explore the PDF documentation** in [`docs/`](docs/) for complete redacted configurations, design trade-offs, alternatives, packet-flow walkthroughs, and 48 defense Q&As.

---

## Author

**Ahmed Salah (`phantomblade`)** — Backend Software Engineer (`.NET 8/9`, `C#`, `SQL Server`) · NTI Professional Security Administrator (`S006`) · ISC2 Certified in Cybersecurity (`CC`) — 5/5 Domains Completed · Software & Security QA

- **Portfolio:** [ahmedsalah-hub.github.io/skills-github-pages](https://ahmedsalah-hub.github.io/skills-github-pages/)
- **GitHub:** [@AhmedSalah-hub](https://github.com/AhmedSalah-hub)
- **LinkedIn:** [linkedin.com/in/ahmedsa21](https://www.linkedin.com/in/ahmedsa21)

---

<div align="center">
  <sub>Published under the <a href="LICENSE">MIT License</a> · All lab credentials and cryptographic keys are strictly redacted.</sub>
</div>
