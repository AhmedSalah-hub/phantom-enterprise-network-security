# PHANTOM NETWORK — REMAINING ACTIONS (PRIORITIZED)

Do **not** apply changes blindly. Execute in the exact priority order below inside Cisco Packet Tracer, verify each step read-only, and save (`copy running-config startup-config` / `write memory`) after each verified change.

---

## Priority 1 — Critical Management-Plane Hardening (`F-001`, `F-002`, `F-003`)
1. **Unhardened Routers (`R2`, `R4`, `R6`, `R7`, `R8`):**
   - Set proper hostnames on `R2`, `R4`, `R6` (`hostname R2`, `hostname R4`, `hostname R6`).
   - Configure `enable secret`, `aaa new-model`, `aaa authentication login default local`, local privilege-15 user, `ip domain-name phantom.local`, `crypto key generate rsa` (1024-bit), `ip ssh version 2`, `line con 0` (`login authentication default`), `line vty 0 4` (`login authentication default`, `transport input ssh`), and `banner motd #...#`.
2. **`R3` Management Security & Save Drift (`F-002`):**
   - Set `hostname R3`, `ip domain-name phantom.local`, `crypto key generate rsa` (1024-bit), `ip ssh version 2`, change `line vty 0 4` from `transport input telnet` to `transport input ssh` (preserving `login authentication NETWORK-AAA`), add `banner motd`, verify whether duplicate `radius server 10.10.10.21` is needed alongside `RADIUS1`, then `copy running-config startup-config`.
3. **`R1` Forwarding & Management (`F-003`):**
   - Set `hostname R1`, enable `ip cef`, generate 1024-bit RSA key (`ip domain-name phantom.local`), enable `ip ssh version 2`, add `login authentication default` on `con 0`/`vty 0 4` with `transport input ssh` on `vty 0 4`, and add `banner motd`. *(Re-test `VIEW_MONITOR`, `VIEW_NETWORK`, `VIEW_SECURITY` afterward.)*

## Priority 2 — High Security Policy & Routing Edge Fixes (`F-004`, `F-005`, `F-006`)
4. **`R7` IPv6 ACL (`F-004`):**
   - Create an `ipv6 access-list` (e.g. `R7-IPV6-POLICY`) permitting required Neighbor Discovery (`nd-ns`/`nd-na`) and explicitly scoping `2001:DB8:7:1::/64` ICMPv6/HTTP policy to match `R7-LAN-POLICY`, and bind `ipv6 traffic-filter R7-IPV6-POLICY in` on `R7 Gi0/0/1`.
5. **`R7` Core-Facing Anti-Spoofing ACL (`F-005`):**
   - Apply an inbound extended ACL on `R7 Se0/1/0` (`in`) denying spoofed source `10.10.10.0 0.0.0.15` (and RFC1918 outside `10.10.10.0/24` / loopback / multicast sources) while permitting valid `10.10.10.0/24` OSPF + return traffic.
6. **`R3` NTP Authentication (`F-006`):**
   - On `SRV-SYSLOG-NTP` GUI (`Services → NTP`): enable **Authentication** (Key `1`, matching MD5 key).
   - On `R3`: configure `ntp authenticate`, `ntp authentication-key 1 md5 [KEY]`, `ntp trusted-key 1`, `ntp server 10.10.10.20 key 1`.
   - Verify with `show ntp status` and `show ntp associations detail`. *(If PT `Server-PT` NTP still fails to sync with ISR4321 despite matching auth, document the exact PT behavior with screenshot/CLI output.)*

## Priority 3 — High Layer 2 & Global Hardening (`F-007`, `F-008`, `F-009`)
7. **Dynamic ARP Inspection on `S1`, `S2`, `S6` (`F-007`):**
   - Enable `ip arp inspection vlan 10,20,30`, configure `ip arp inspection trust` on inter-switch trunks and `S2 Gi0/1` (`TRUNK_TO_R5`), and add static `arp access-list` entries bound via `ip arp inspection filter <ACL> vlan 10,20,30` for static hosts (`PC3`, `PC4`, `R5` subinterfaces, `S1`/`S2`/`S6` SVIs) so static ARP is not dropped. Test `PC3` ↔ `R5` / `PC4` reachability immediately after.
8. **Access Switch Hardening on `S3`–`S5`, `S7`–`S13` (`F-008`):**
   - Create `vlan 1000 name BLACK_HOLE` on `S3`–`S5` and `S7`–`S13`; move all unused ports to `switchport mode access`, `switchport access vlan 1000`, `shutdown`.
   - Enable `switchport mode access`, `port-security`, `portfast`, `bpduguard enable` on PC-facing ports (`S11 Fa0/1`, `S5 Fa0/1`, `S3 Fa0/1`, `S8 Fa0/1`, `S9 Fa0/1–0/5`, `S10 Fa0/1`). Leave router/ASA/server uplinks free of `bpduguard` / restrictive `maximum 1` unless intentionally locked to single-MAC static servers.
9. **Global Password Encryption, Timeouts, Min-Length, Brute-Force (`F-009`):**
   - Enable `service password-encryption` on `R1`–`R12` and `S1`–`S13`.
   - Add `exec-timeout 5 0` on `line con 0` and `line vty 0 4` (`5 15`) across `R1`–`R12` and `S1`–`S13`.
   - Add `security passwords min-length 8` and `login block-for 120 attempts 3 within 60` on `R1`–`R12`.

## Priority 4 — Medium/Low Cleanup & Final Verification (`F-010`–`F-012`, `F-019`, `F-023`)
10. **ASA Cleanup & Hardening (`F-010`, `F-019`):**
    - Remove unattached `no access-list OUTSIDE-TO-DMZ`.
    - Confirm whether `CORE-TO-DMZ` should retain all 9 ports or only required DMZ services.
    - Add `enable password`, local admin user + `aaa authentication ssh console LOCAL`, `ssh 10.10.10.56 255.255.255.248 inside`, and `write memory`.
11. **Missing Banners / Hostnames & R7 ACL Check (`F-011`, `F-012`):**
    - Add `banner motd` on `R5` and `R10`; verify if `PC9`/`PC10` need TCP `443` in `R7-LAN-POLICY` and whether `10.10.10.7` (`S9`) needs full `permit ip any`.
12. **Capture Final Test Evidence (`F-023`):**
    - Save fresh CLI/PC test outputs listed in `PHANTOM_TEST_EVIDENCE.md`, then verify `running-config == startup-config` on all 26 managed devices (`R1`–`R12`, `S1`–`S13`, `ASA`).
