# Audit History — Pre-Remediation Snapshot (December 25, 2026)

> **Important Timeline Note:** The five archived files inside `audit-history/` capture an **independent, read-only pre-remediation security audit performed on December 25, 2026** against an earlier draft build of the topology (`279,862` bytes, `SHA256: 713121ECC6E9CC26367FD54E8CEA6314EAE2633E7471334B56676FC5A7FA89B3`).
>
> **They are preserved intentionally for engineering transparency** — showing how formal audit findings (`F-001`–`F-023`) directly drove the hardening and cleanup applied on **December 30–31, 2026** in the final submitted topology: [`../topology/PRO-R16-PROJECT-2026.pkt`](../topology/PRO-R16-PROJECT-2026.pkt) (`322,440` bytes, `SHA256: 47292950CF505EE1A80071A63A3F9FFB899B1EB94D7C879F9FA7393C00406C99`).

---

## Archived Pre-Remediation Files

| File | Description |
|---|---|
| [`PHANTOM_FINAL_AUDIT_REPORT.md`](PHANTOM_FINAL_AUDIT_REPORT.md) | Full 15-section read-only audit of the Dec 25 build covering topology, VLSM, VLANs, OSPF, IPsec, AAA, ASA, ZPF, ACL/IPv6, L2, NTP/Syslog/IPS, and simulator limits. |
| [`PHANTOM_FINDINGS.csv`](PHANTOM_FINDINGS.csv) | Structured register of all 23 pre-remediation findings (`F-001`–`F-023`) with severity, device scope, evidence, and recommended fixes. |
| [`PHANTOM_REMAINING_ACTIONS.md`](PHANTOM_REMAINING_ACTIONS.md) | Prioritized remediation roadmap executed between Dec 25 and Dec 31, 2026. |
| [`PHANTOM_TEST_EVIDENCE.md`](PHANTOM_TEST_EVIDENCE.md) | Pre-remediation evidence log distinguishing static config checks from live CLI verification targets. |
| [`PHANTOM_FINAL_HANDOFF.md`](PHANTOM_FINAL_HANDOFF.md) | Technical handoff summary prepared immediately after the Dec 25 audit. |

---

## Remediation Summary (Dec 25 Audit -> Dec 30–31 Final Build)

| Finding IDs | Pre-Remediation Severity | Issue Summary (Dec 25 Build) | Final Status in Dec 30–31 Build (`PRO-R16-PROJECT-2026.pkt`) |
|---|---|---|---|
| `F-001`, `F-002`, `F-003`, `F-009`, `F-011` | Critical / High / Medium | Unhardened routers (`R2`, `R4`, `R6`, `R7`, `R8`), `R3` Telnet-only & unsaved diff, `R1` `no ip cef` & missing SSH/line auth, global missing `service password-encryption` / `exec-timeout` / `min-length` / `login block-for`, missing hostnames & banners | **REMEDIATED** — Full baseline hardening applied across `R1`–`R12` (`enable secret`, `aaa new-model`, SSHv2-only, `exec-timeout 5 0`, aux line password, `security passwords min-length 8`, `login block-for 120 attempts 3 within 60`, `service password-encryption`, MOTD banners, proper hostnames, `startup == running` saved across 26 managed configs). Duplicate `R3` RADIUS server stanza cleaned up (`RADIUS1` retained). |
| `F-004` | High | `R7` IPv6 (`2001:DB8:7:1::/64`) active without an IPv6 ACL | **REMEDIATED** — `ipv6 access-list R7-IPV6-POLICY` created (permitting `nd-ns`/`nd-na`, `PC6–PC8` echo-request, `PC9–PC10` echo-request + HTTP, explicit denies) and bound `in` on `Gi0/0/1`. |
| `F-005` | High | `R7 Se0/1/0` missing inbound anti-spoofing ACL | **REMEDIATED** — `ip access-list extended R7-WAN-ANTI-SPOOF` (BCP 38 ingress filter denying `10.10.10.0/28` from WAN) bound `in` on `Se0/1/0`. |
| `F-006` | High | `R3` NTP authentication disabled / sync failed | **REMEDIATED & LIVE-VERIFIED** — MD5-authenticated NTP (`ntp authenticate`, `ntp authentication-key 1`, `ntp trusted-key 1`, `ntp server 10.10.10.20 key 1`) synchronized at **Stratum 2** (`sys.peer 10.10.10.20`). |
| `F-008` | High | `S3`–`S5`, `S7`–`S13` unused ports active in VLAN 1; missing Port Security / PortFast / BPDU Guard | **REMEDIATED** — All 13 switches (`S1`–`S13`) hardened with SSHv2, Port Security (sticky MAC, `violation restrict`) + PortFast/BPDU Guard on host ports, and unused ports shut down in VLAN `1000` (`BLACK_HOLE`). |
| `F-010`, `F-019` | Medium / Low | Unattached dead ACL `OUTSIDE-TO-DMZ` on `ASA`; missing ASA basic hardening | **REMEDIATED (PT Limits Noted)** — Dead `OUTSIDE-TO-DMZ` removed line-by-line (`CORE-TO-DMZ` 9 lines verified intact). `ASA` hostname, enable password, local user, RSA 2048 key, and inside-only SSH configured. (`banner`, `privilege 15`, and `ssh version 2` are rejected by Packet Tracer `5506_9.6`.) |
| `F-007`, `F-015`–`F-018` | High / Medium | `DAI` / `IP Source Guard`, switch password policy, `R4`/`R7` IPS signatures, `R7` uRPF/ICMP policing, `R3` router HTTP auth | **DOCUMENTED SIMULATOR LIMITATIONS** — Verified against Cisco Packet Tracer 9.0.1 command references. Configurations/foundations are complete where accepted (`R4-IPS`, DHCP snooping with trunk trust). See the [Limitations Register in the root README](../README.md#transparent-simulator-limitations--scope-register). |
| `F-012`, `F-013`, `F-014`, `F-020`–`F-022` | Medium / Low / Info | Review notes (`R7` `S9` permit/HTTPS scope, `R9` unfiltered static redistribution, static DHCP bindings, transient VPN send error, IPv6 LAN scope) | **ACKNOWLEDGED & DOCUMENTED** — Scope and design rationale documented transparently in [`../docs/PHANTOM-Full-Defense-Documentation-EN.pdf`](../docs/PHANTOM-Full-Defense-Documentation-EN.pdf). |
| `F-023` | Info | Live operational verification captures pending | **VERIFIED (Dec 30–31)** — Live runtime tests executed across OSPF (`R9` 5 FULL, `R8` 4 FULL), IPsec (`QM_IDLE`, `encaps/decaps 3/3`), NTP (Stratum 2), AAA fallback, board pings/HTTP (`PC6`–`PC10`), and ZPF deny-proof (`PC6 -> SRV-WEB` dropped). |
