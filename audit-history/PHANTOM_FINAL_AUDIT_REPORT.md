# PHANTOM NETWORK — INDEPENDENT FINAL SECURITY AUDIT REPORT

- **Target Project File:** `PRO-R16- PROJECT-2026.pkt` (`279,862` bytes, Last Modified `2026-12-25 05:44 AM`, `SHA256: 713121ECC6E9CC26367FD54E8CEA6314EAE2633E7471334B56676FC5A7FA89B3`)
- **Simulator Version:** Cisco Packet Tracer `9.0.1.0858` (ISR4321 command set `4300_universal_security_15.4`, Catalyst 2960-24TT `2960_15.0_SE4`, ASA 5506-X `5506_9.6`)
- **Audit Mode:** Strictly READ-ONLY (zero modifications made to devices or `.pkt` file; all secrets, password hashes, OSPF MD5 keys, TACACS/RADIUS keys, and IPsec PSKs are `[REDACTED]`)
- **Whiteboard Reference:** `C:\Users\ahmd5\Downloads\Network_Security_Project_Handover.md` & Packet Tracer workspace `<NOTE>` labels

---

## 1. Executive Summary

**Overall Project Readiness:** **NEAR COMPLETE — NOT YET READY FOR FINAL SUBMISSION (Conditional Pass Pending Critical/High Hardening Fixes)**

The core network architecture of **PHANTOM NETWORK** is fundamentally sound:
- **VLSM (`10.10.10.0/24`):** Cleanly partitioned across 26 subnets (`1 × /28`, `12 × /29`, `13 × /30`) with zero overlapping ranges, zero duplicate IPs, and valid host masks/gateways across all 18 endpoints (`PC0`–`PC12`, 5 servers). `10.10.10.164–255` (`92` addresses) remain cleanly reserved.
- **OSPF Area 0 & ASA Perimeter Routing:** All 12 routers run OSPF Process `1`, Area `0` with matching MD5 authentication (`key 1`), matching DCE `clock rate 2000000` on all 11 serial links, and static-to-OSPF redistribution on `R9` reaching `ASA` Inside (`10.10.10.56/29`) and DMZ (`10.10.10.48/29`).
- **Core Security Controls:** `R2`–`R11` IPsec S2S VPN, `R6` Zone-Based Policy Firewall (`IN`/`OUT`/`DMZ`), `R1` 3 CLI Parser Views, `R3` AAA (`TACACS+` → `RADIUS` → `Local`) + Syslog, `ASA` 3-zone policy (`CORE-TO-DMZ` + `inspect icmp`), `R7` IPv4 extended ACL (`R7-LAN-POLICY`), and `S1`/`S2`/`S6` VLAN/trunk/DHCP-snooping/port-security architecture are configured and structurally consistent.

**However, 1 Critical and 8 High findings block final sign-off:**
1. **Critical (`F-001`):** `R2`, `R4`, `R6`, `R7`, `R8` remain completely unhardened on the management plane (no `enable secret`, no `username`/`aaa`, no SSH/RSA keys, no banner, bare `login` on VTY `0 4`, and `R2`/`R4`/`R6` still have `hostname Router`).
2. **High (`F-002`, `F-003`, `F-009`):** `R3` permits plaintext `transport input telnet` only (no SSH) and has an unsaved running-config diff (`+ radius server 10.10.10.21`); `R1` has `no ip cef`, no SSH/banner, and `con 0`/`vty 0 4` lack `login authentication default`; all 25 IOS devices have `no service password-encryption`, no `exec-timeout`, and routers lack `security passwords min-length` and `login block-for`.
3. **High (`F-004`, `F-005`):** `R7` has IPv6 enabled (`2001:DB8:7:1::1/64`) with **zero IPv6 ACL/traffic-filter**, allowing IPv6 to bypass `R7-LAN-POLICY`; `R7 Se0/1/0` also lacks an inbound anti-spoofing ACL (compensating for unsupported uRPF).
4. **High (`F-006`):** NTP synchronization on `R3` (`FAILED`) — `SRV-SYSLOG-NTP` has authentication disabled (`ENABLED_SERVER_AUTHENTICATE=0`) while `R3` lacks `ntp authenticate` / `ntp authentication-key` / `ntp trusted-key`.
5. **High (`F-007`, `F-008`):** Dynamic ARP Inspection (`ip arp inspection`) is supported on PT 2960-24TT (`2960_15.0_SE4`) yet missing on `S1`/`S2`/`S6`; unused ports on `S3`–`S5` and `S7`–`S13` are active in VLAN 1 (not shutdown / not in VLAN 1000 `BLACK_HOLE`), and 6 PC switches lack port security/PortFast/BPDU Guard.

---

## 2. Original Requirements Compliance Matrix

| Requirement Area | Target Device(s) | Whiteboard / Design Requirement | Implementation Status | Evidence Label | Finding IDs |
|---|---|---|---|---|---|
| **VLSM (`10.10.10.0/24`)** | All | Non-overlapping VLSM addressing | 26 subnets (`10.10.10.0`–`.163`), 92 free (`.164`–`.255`) | **VERIFIED** | — |
| **Basic Device Hardening** | All 25 IOS + ASA | Hostnames, secrets, password-encryption, banners, SSH, timeouts, min-length, login block | Complete on `R9, R11, R12, S1–S13` (minus encryption/timeouts/min-len/block); missing on `R2, R4, R6, R7, R8`; partial on `R1, R3, R5, R10, ASA` | **VERIFIED** (Non-Compliant) | `F-001`, `F-002`, `F-003`, `F-009`, `F-011`, `F-019` |
| **OSPF + Auth** | `R1`–`R12` | OSPF across all routers with MD5 authentication | All 12 routers in Area 0 with matching MD5 key; `R9` redistributes ASA static routes | **PARTIALLY VERIFIED** | `F-013`, `F-023` |
| **R1 CLI Views (3)** | `R1` | Three CLI parser views | `VIEW_MONITOR`, `VIEW_NETWORK`, `VIEW_SECURITY` configured (`enable view` logged) | **PARTIALLY VERIFIED** | `F-003`, `F-023` |
| **Site-to-Site IPsec VPN** | `R2`, `R11` | IKEv1/IPsec tunnel between `R2` & `R11` LANs | Symmetric IKEv1 AES-128/SHA/DH5 + ESP AES-128/SHA + `VPN-TRAFFIC` ACL on `Se0/1/0` | **PARTIALLY VERIFIED** | `F-021` |
| **Server AAA + Syslog** | `R3` & Servers | `TACACS+` → `RADIUS` → `Local`, Syslog | `NETWORK-AAA` fallback + `logging 10.10.10.20` configured; `SRV-TACACS`/`RADIUS`/`SYSLOG` enabled; `R3` unsaved diff + Telnet VTY | **PARTIALLY VERIFIED** | `F-002` |
| **NTP & NTP Auth** | `R3`, `SRV-SYSLOG-NTP` | NTP sync with MD5 authentication | `R3` lacks auth commands; server auth toggle is `0`; sync failed | **FAILED** | `F-006` |
| **R3 HTTP Auth** | `R3` | HTTP authentication | `ip http server` / `ip http authentication` unsupported in PT ISR4321 | **SIMULATOR LIMITATION** | `F-017` |
| **IPS** | `R4` (and `R7`) | Intrusion Prevention System | Empty `sigdef-default.xml` / `sigdef-category.xml`; 0 active signatures | **SIMULATOR LIMITATION** | `F-015` |
| **Layer 2 Security** | `S1`, `S2`, `S6`, `S3–S13` | VLANs `10/20/30/99/1000`, trunks, STP, Port-Sec, Snooping, DAI, IPSG, unused ports | `S1/S2/S6` VLANs, trunks, Snooping, Port-Sec, black-hole complete; **DAI missing**; `IPSG` unsupported; `S3–S5, S7–S13` lack black-hole (`S3–S5, S7–S11` lack Port-Sec) | **VERIFIED** (Gaps) / **SIMULATOR LIMITATION** (`IPSG`) | `F-007`, `F-008`, `F-014`, `F-018` |
| **Zone-Based Firewall** | `R6` | `IN→OUT` permit; `OUT→DMZ` FTP/HTTP/HTTPS/DNS; `IN→DMZ` HTTP/HTTPS | All 3 zone-pairs and class/policy maps accurately configured | **PARTIALLY VERIFIED** | `F-001` |
| **ACL, ICMP, Spoofing, IPv6** | `R7` | Extended ACL, ICMP restriction, anti-spoofing, IPv6 on `R7` LAN only | `R7-LAN-POLICY` active on `Gi0/0/1` `in`; `2001:DB8:7:1::/64` on `Gi0/0/1` & `PC6–PC10`; **missing IPv6 ACL & `Se0/1/0` anti-spoofing ACL**; uRPF/policing unsupported | **VERIFIED** (Gaps) / **SIMULATOR LIMITATION** | `F-004`, `F-005`, `F-012`, `F-016`, `F-022` |
| **Local AAA** | `R10`, `R12` | Local AAA authentication + SSH | Configured (`aaa authentication login default local`, `phantom` user, SSHv2) | **VERIFIED** | `F-009`, `F-011` (`R10` banner) |
| **ASA Firewall** | `ASA` | Inside / Outside / DMZ + security policy | `inside` (100), `dmz` (50), `outside` (0), default route `.153`, `CORE-TO-DMZ` (`outside` `in`), `inspect icmp`, no NAT; leftover unattached `OUTSIDE-TO-DMZ` | **PARTIALLY VERIFIED** | `F-010`, `F-019` |

---

## 3. Topology Assessment

- **Device Count:** 47 total objects in `.pkt` (`12` ISR4321 routers, `1` ASA 5506-X, `13` Catalyst 2960-24TT switches, `13` PC-PT hosts, `5` Server-PT servers, `3` Power Distribution Devices).
- **Physical Links:** 45 functional cables (`34` copper straight-through/crossover, `11` serial DCE/DTE). Zero broken/non-functional cables (`FUNCTIONAL=true` on all 45).
- **Unused Interfaces:**
  - All unused router Ethernet/Serial/Vlan1 interfaces across `R1`–`R12` and `ASA` (`Gi1/4`–`1/8`, `Mgmt1/1`) are properly `shutdown`.
  - Unused switch ports are `shutdown` + VLAN `1000` **only** on `S1`, `S2`, `S6`; unused ports on `S3`–`S5` and `S7`–`S13` remain `no shutdown` in VLAN `1` (`F-008`).
- **Redundant L2 Topology (`S1`–`S2`–`S6`):** Forms a triangle via `Fa0/1–0/3` crossover trunks (`S1–S2`, `S2–S6`, `S6–S1`), uplinked from `S2 Gi0/1` to `R5 Gi0/0/0`. By lowest base MAC (`S6` `000D.BDCB.3E05` < `S1` `0090.2B83.A58E` < `S2` `00E0.F71C.1B3E`) with equal default priority `32768`, `S6` is elected STP root and `S2 Fa0/1` blocks normally (`F-014`).
- *(See `PHANTOM_DEVICE_INVENTORY.csv` for the complete 469-row interface & link inventory.)*

---

## 4. Complete Addressing Audit (VLSM)

- **Parent Block:** `10.10.10.0/24` (256 total addresses).
- **Allocated:** `10.10.10.0` – `10.10.10.163` (`164` addresses across 26 subnets: `1 × /28`, `12 × /29`, `13 × /30`).
- **Unused Contiguous Block:** `10.10.10.164` – `10.10.10.255` (`92` addresses).
- **Validation Results:** Zero overlapping subnets, zero duplicate IPs, zero mask mismatches, and all 18 endpoint default gateways reside inside their local subnet and map to active router/ASA interfaces.
- **Note on VLAN 10/20 Sizing:** Implemented as `/29` (`10.10.10.96/29` and `10.10.10.104/29`) rather than `/30` from the early handover draft; `R5` subinterfaces and `PC3`/`PC4` masks match `/29` consistently.
- *(See `PHANTOM_IP_ADDRESSING.csv` for all 76 IPv4 and IPv6 interface records.)*

---

## 5. VLAN and Trunk Audit (`S1`–`S13`)

- **`S1`, `S2`, `S6` (L2 Security Ring):**
  - VLANs `10 (USERS_10)`, `20 (USERS_20)`, `30 (MANAGEMENT)`, `99 (NATIVE_ONLY)`, `1000 (BLACK_HOLE)` match across all three switches.
  - All inter-switch trunks and `S2 Gi0/1` → `R5 Gi0/0/0` enforce `switchport mode trunk`, `switchport trunk native vlan 99`, `switchport trunk allowed vlan 10,20,30,99`, and `ip dhcp snooping trust`.
  - Management SVI `Vlan30` (`10.10.10.90`, `.91`, `.92/29`, GW `10.10.10.89`) is active; `Vlan1` is `shutdown`.
  - Note: `S2` `vlan 20 name USERS_20` was added at `05:26 AM` and saved to startup-config (`running == startup`).
- **`S3`–`S5`, `S7`–`S13` (Single-VLAN Access Switches):**
  - Operate on default `VLAN 1` (`Vlan1` SVI for management, valid default-gateway to local router/ASA).
  - None have `BLACK_HOLE` VLAN `1000` or unused port shutdown (`F-008`).

---

## 6. OSPF and Routing Audit (`R1`–`R12`)

- **OSPF Structure:** All 12 routers run `router ospf 1`, unique `router-id`s (`1.1.1.1`–`12.12.12.12`, with `R10` using `10.10.10.10`), single `area 0`, `area 0 authentication message-digest`, `network 10.10.10.0 0.0.0.255 area 0`.
- **Passive Interfaces & MD5 Keys:** All routers except `R1` use `passive-interface default` with explicit `no passive-interface` on core transit links (`R1` explicitly sets `passive-interface Gi0/0/1`). All active OSPF interfaces share identical `message-digest-key 1 md5 [REDACTED]` (earlier `R5 Gi0/0/0.20` and `R7 Gi0/0/1` typos are resolved).
- **Static & Redistribution (`R9` ↔ `ASA`):** `R9` keeps `Gi0/0/1` (`LINK_TO_ASA_OUTSIDE`) passive, defines `ip route 10.10.10.48 255.255.255.248 10.10.10.154` and `ip route 10.10.10.56 255.255.255.248 10.10.10.154`, and injects them via `redistribute static subnets` (unfiltered by `route-map` because PT rejected `ip prefix-list` / `route-map` during `04:16:59` config attempt, `F-013`).
- **CEF Warning:** `R1` has `no ip cef` (`F-003`).
- **Expected Route Count & Adjacencies:** Static `.pkt` XML does not save full live RIBs, though `COMMAND_LOGS` contains pasted FULL neighbor outputs on `R7` (`8.8.8.8`), `R9` (5 neighbors), and `R10` (4 neighbors) at `05:28–05:31 AM`. Full `show ip route` outputs from all 12 routers are still needed to mark all 22+ OSPF routes **VERIFIED**.

---

## 7. IPsec VPN Audit (`R2` ↔ `R11`)

- **Phase 1 (IKEv1):** `crypto isakmp policy 10` (`encr aes 128`, `authentication pre-share`, `group 5`) identical on `R2` and `R11`. Pre-shared key `[REDACTED]` matches symmetrically for peers `10.10.10.130` (`R11 Se0/1/0`) and `10.10.10.117` (`R2 Se0/1/0`).
- **Phase 2 (IPsec):** `transform-set VPN-SET esp-aes 128 esp-sha-hmac`, `crypto map S2S-VPN 10 ipsec-isakmp` applied to `R2 Se0/1/0` and `R11 Se0/1/0`.
- **Interesting Traffic (`VPN-TRAFFIC`):** Exact mirror extended ACLs: `R2` permits `10.10.10.32/29 → 10.10.10.80/29`; `R11` permits `10.10.10.80/29 → 10.10.10.32/29`.
- **Send Error Assessment (`F-021`):** `R2`'s single send error (`1`) reported after `R2` reboot is expected Cisco IOS behavior when the first triggering packet arrives before IKE Phase 1/2 SA negotiation completes; `R11` at `0` errors confirms healthy steady-state tunneling, though live `show crypto ipsec sa` output should be re-captured to confirm zero ongoing error growth.
- **Security Note:** `R2` has no management-plane hardening (`F-001`), and `no service password-encryption` leaves `[REDACTED]` PSK unmasked in config output (`F-009`).

---

## 8. AAA, Management Security, and R1 Views Audit

| Device(s) | Hostname | Enable Secret | AAA / Local User | SSHv2 / RSA 1024 | VTY Transport | Banner MOTD | Service Pwd-Enc / Timeouts / Brute-Force |
|---|---|---|---|---|---|---|---|
| `R9`, `R11`, `R12` | Proper (`R9/R11/R12`) | Yes | `default local` (`phantom`) | Yes | `ssh` only | Yes | Missing |
| `R5`, `R10` | Proper (`R5/R10`) | Yes | `default local` (`phantom`) | Yes | `ssh` only | **No** | Missing |
| `R1` | **`Router`** | Yes | `default local` (`admin`) + 3 Views | **No** | Default (Telnet) | **No** | Missing (`con 0`/`vty` lack `login auth`) |
| `R3` | **`Router`** | Yes | `CONSOLE-LOCAL`; `NETWORK-AAA` (`tacacs+`→`radius`→`local`) | **No** | **`telnet` only** | **No** | Missing + **unsaved running-config** |
| `R2, R4, R6, R7, R8` | **`Router`** (`R2/R4/R6`) | **No** | **No** | **No** | Default `login` (no pwd) | **No** | Completely unhardened |
| `S1`–`S13` | Proper (`S1`–`S13`) | Yes | `login local` (`phantom`) | Yes | `ssh` only | Yes | `no service password-encryption`, no `exec-timeout` |
| `ASA` | `ciscoasa` | **No** | **No** | Default RSA key only | Default timeouts (`5`) | Unsupported in PT | No SSH host ACLs / AAA |

- **`R1` CLI Views (`VIEW_MONITOR`, `VIEW_NETWORK`, `VIEW_SECURITY`):** Configured under `parser view` with secrets (`[REDACTED]`). `VIEW_MONITOR` permits `show ip interface [brief]` and `show parser view`; `VIEW_SECURITY` adds `show access-lists`, `show logging`, `show users`; `VIEW_NETWORK` allows `configure terminal` → `interface GigabitEthernet` (`description`, `ip address`) + `show ip interface brief`. Operational testing via `enable view ...` was logged on Dec 22 & Dec 25 (`02:14–02:18 AM`), though actual command-restriction outputs are not stored in `.pkt` (**PARTIALLY VERIFIED**).
- **`R3` AAA & Servers:** `SRV-TACACS` (`10.10.10.19`) and `SRV-RADIUS` (`10.10.10.21`) both have `ACS_SERVER ENABLED=1`, matching client `10.10.10.17` (`R3`), matching keys (`[REDACTED]`), and test users (`r3`, `tacacs_test` / `radius_test`). `R3` has a duplicate `radius server 10.10.10.21` stanza unsaved in running-config (`F-002`).

---

## 9. ASA Firewall Audit (`ciscoasa`, `5506-X`)

- **Interfaces & Route:** `inside` (`Gi1/1`, `10.10.10.57/29`, sec 100), `dmz` (`Gi1/2`, `10.10.10.49/29`, sec 50), `outside` (`Gi1/3`, `10.10.10.154/30`, sec 0); `route outside 0.0.0.0 0.0.0.0 10.10.10.153 1`.
- **Active Policy (`CORE-TO-DMZ` bound `in` on `outside`):** Permits `10.10.10.0/24` → `host 10.10.10.51` (`SRV-ASA-DMZ`) on TCP `80 (www)`, `443`, `21 (ftp)`, `25 (smtp)`, `110 (pop3)`, `143` and UDP `69 (tftp)`, `514`, `123`; implicit `deny` blocks all else from `outside` (including `outside`→`inside` and unsolicited `outside`→`dmz` ICMP).
- **Inspection & NAT:** `global_policy` inspects `dns preset_dns_map`, `ftp`, `icmp`, `tftp`. No NAT configured (appropriate for unified `10.10.10.0/24` internal routing).
- **Issues (`F-010`, `F-019`):** Unattached 18-line `access-list OUTSIDE-TO-DMZ` (containing 9 `any`-source ACEs) remains in running/startup config; management plane lacks `enable password`, AAA/local users, and `ssh <subnet> <mask> inside`.

---

## 10. R6 ZPF Audit

- **Zones & Members:** `DMZ` (`Gi0/0/0`, `10.10.10.65/29`), `IN` (`Gi0/0/1`, `10.10.10.73/29`), `OUT` (`Se0/1/0`, `10.10.10.158/30`).
- **Policies & Zone-Pairs:**
  - `ZP-IN-TO-OUT` (`IN` → `OUT`): `PM-IN-TO-OUT` inspects `class-default`.
  - `ZP-OUT-TO-DMZ` (`OUT` → `DMZ`): `PM-OUT-TO-DMZ` inspects `ftp`, `http`, `https`, `dns`; drops `class-default`.
  - `ZP-IN-TO-DMZ` (`IN` → `DMZ`): `PM-IN-TO-DMZ` inspects `http`, `https`; drops `class-default`.
  - `DMZ`→`IN` and `OUT`→`IN` have no zone-pair (default drop).
- **Assessment:** Policy matches design decisions (`Section 3`). Only `R6` management hardening (`F-001`) and `hostname` (`F-011`) are missing.

---

## 11. R7 ACL and IPv6 Audit

- **`R7-LAN-POLICY` (`ip access-group R7-LAN-POLICY in` on `Gi0/0/1`):**
  - Permits `icmp echo` for `PC6`–`PC10` (`10.10.10.2`–`.6`) to `any`.
  - Permits `tcp eq www` (HTTP 80 only; HTTPS `443` excluded) for `PC9` (`.5`) and `PC10` (`.6`) to `any`.
  - Permits `ip host 10.10.10.7 any` (`S9` management — overly broad, `F-012`).
  - Explicit `deny ip 10.10.10.0 0.0.0.15 any` + `deny ip any any` (anti-spoofing & default deny on LAN ingress).
- **Anti-Spoofing Gap (`F-005`):** No inbound ACL on `R7 Se0/1/0` (`LINK_TO_R8`), leaving `R7` unprotected against spoofed packets claiming `10.10.10.0/28` arriving from the core.
- **IPv6 Audit (`F-004`, `F-022`):** `ipv6 unicast-routing` is enabled on `R7` with `2001:DB8:7:1::1/64` on `Gi0/0/1`; `PC6`–`PC10` hold static `2001:DB8:7:1::2`–`::6/64` (`GW 2001:DB8:7:1::1`). **Zero `ipv6 access-list` or `ipv6 traffic-filter` exists**, so IPv6 traffic between `PC6`–`PC10` and `R7` completely bypasses `R7-LAN-POLICY`.

---

## 12. Layer 2 Security Audit (`S1`–`S13`)

- **Configured Controls:**
  - `S1`, `S2`, `S6`: `ip dhcp snooping` + `vlan 10,20,30`, `trust` on trunks, `limit rate 10` on `S1 Fa0/1` & `S6 Fa0/1`, `port-security` (sticky MAC, `violation restrict`) + `portfast` + `bpduguard enable` on `S1 Fa0/1` & `S6 Fa0/1`, unused ports `shutdown` in VLAN `1000` (`BLACK_HOLE`).
  - `S12 Fa0/24` (`PC12`) & `S13 Fa0/23` (`SRV-ASA-DMZ`): `port-security` (sticky MAC, `violation restrict`) + `portfast` + `bpduguard enable`.
- **Missing Controls:**
  - **DAI (`ip arp inspection`):** Supported on PT 2960-24TT, **not configured** on `S1`, `S2`, `S6` (`F-007`).
  - **Unused port shutdown / VLAN 1000 / Port-Sec:** Missing on `S3`–`S5`, `S7`–`S13` (`S12`/`S13` have Port-Sec on active ports only, still lack unused-port shutdown/black-hole, `F-008`).
  - **Dynamic DHCP Snooping Validation:** `0` bindings possible because all hosts use static IPs (no DHCP server in topology, `F-014`).

---

## 13. NTP, Syslog, and IPS Audit

- **Syslog (`R3` → `10.10.10.20`):** `service timestamps log datetime msec` + `logging 10.10.10.20` configured on `R3`; `SRV-SYSLOG-NTP` `SYSLOG_SERVER` is `ENABLED=1`.
- **NTP & NTP Auth (`F-006` — `FAILED`):** `R3` only has `ntp server 10.10.10.20` (missing `ntp authenticate`, `ntp authentication-key 1 md5 [REDACTED]`, `ntp trusted-key 1`, `key 1`), and `SRV-SYSLOG-NTP` has `ENABLED_SERVER_AUTHENTICATE=0` despite having `KEY=1` and MD5 key stored. Synchronization was not achieved.
- **IPS (`F-015` — `SIMULATOR LIMITATION`):** `R4` and `R7` have empty `sigdef-default.xml` / `sigdef-category.xml` on flash and only 1 disabled signature (`SIG_ID 2004`, `ENABLED=0`).

---

## 14. Security Controls & Simulator Limitations Summary

| Control | Classification | Notes |
|---|---|---|
| OSPF MD5 Authentication | Configured & Partially Verified | Matching MD5 key on all active links; partial neighbor logs observed |
| IPsec S2S VPN (`R2`–`R11`) | Configured & Partially Verified | Symmetric config verified; SA packet counters require fresh capture |
| `R6` Zone-Based Policy Firewall | Configured & Partially Verified | Policies & zones verified; live counters/packet tests not saved in `.pkt` |
| `ASA` 3-Zone Firewall (`CORE-TO-DMZ`) | Configured & Partially Verified | `CORE-TO-DMZ` + `inspect icmp` verified; unattached `OUTSIDE-TO-DMZ` present |
| `R7` IPv4 Extended ACL (`Gi0/0/1 in`) | Configured & Partially Verified | Missing `Se0/1/0` anti-spoofing ACL and `R7` IPv6 ACL |
| `S1`/`S2`/`S6` DHCP Snooping | Configured, Not Dynamically Tested | Static IP hosts produce 0 bindings |
| `S1/S6/S12/S13` Port Security & BPDU Guard | Configured & Operational (Partial Scope) | Missing on `S3–S5, S7–S11` |
| Dynamic ARP Inspection (`DAI`) | Missing (Supported in PT 2960) | `ip arp inspection` not configured (`F-007`) |
| NTP Authentication (`R3`) | Failed / Misconfigured | Auth disabled on both `R3` & `SRV-SYSLOG-NTP` (`F-006`) |
| Management Hardening (`R2,R4,R6,R7,R8,R1,R3`) | Missing / Partially Implemented | Critical gap (`F-001`–`F-003`, `F-009`, `F-011`) |
| `R4`/`R7` IPS Signatures | Unsupported by PT / IOS Image | 0 enabled signatures (`F-015`) |
| `R7` uRPF (`ip verify unicast`) | Unsupported by PT / IOS Image | Absent from `4300_universal_security_15.4` (`F-016`) |
| `R7` ICMP Rate Limiting (`police`/`rate-limit`) | Unsupported by PT / IOS Image | Absent from `4300_universal_security_15.4` (`F-016`) |
| `R3` Router HTTP Authentication | Unsupported by PT / IOS Image | `ip http server` / `ip http authentication` absent (`F-017`) |
| `S1`–`S13` IP Source Guard (`ip verify source`) | Unsupported by PT / IOS Image | Absent from `2960_15.0_SE4` (`F-018`) |
| `ASA` Warning Banner (`banner`) | Unsupported by PT / IOS Image | Absent from `5506_9.6` (`F-019`) |

---

## 15. Ranked Findings Summary & Final Project Readiness

- **Critical (1):** `F-001` (`R2/R4/R6/R7/R8` zero management-plane authentication/SSH)
- **High (8):** `F-002` (`R3` Telnet-only + unsaved diff), `F-003` (`R1` `no ip cef` + no SSH/line auth), `F-004` (`R7` unfiltered IPv6), `F-005` (`R7 Se0/1/0` missing inbound anti-spoofing ACL), `F-006` (`R3` NTP auth failure), `F-007` (`S1/S2/S6` missing DAI), `F-008` (`S3–S5, S7–S13` unhardened/unshut ports), `F-009` (global `no service password-encryption`, no `exec-timeout`, no `min-length`, no `login block-for`)
- **Medium (9):** `F-010` (`ASA` leftover `OUTSIDE-TO-DMZ`), `F-011` (missing hostnames/banners), `F-012` (`R7-LAN-POLICY` `S9` broad permit / missing HTTPS), `F-013` (`R9` unfiltered `redistribute static`), `F-014` (`S1/S2/S6` deterministic STP root/snooping test), `F-015`–`F-018` (PT simulator limitations: IPS, uRPF/policing, HTTP auth, IPSG)
- **Low (2):** `F-019` (`ASA` missing enable/SSH host rules), `F-020` (cosmetic description typos)
- **Informational (3):** `F-021` (`R2` 1 transient VPN send error), `F-022` (IPv6 XML flag vs live ping check), `F-023` (live operational output capture needed)

**Verdict:** Do **not** submit until `F-001` through `F-009` (plus `F-010`/`F-011`) are remediated and live verification outputs (`PHANTOM_TEST_EVIDENCE.md`) are captured.
