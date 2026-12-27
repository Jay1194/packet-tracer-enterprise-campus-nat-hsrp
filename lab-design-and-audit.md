# Lab Design & Pre-Cutover Audit

Source reference: **Entperise Network** spreadsheet (Sites A, B, and E / HQ & Edge)[cite: 1].

## Addressing & VLAN Plan

| Site | Supernet / Public Block | VLANs & Subnets | Gateways / Notes |
| :--- | :--- | :--- | :--- |
| **Site A** | `172.16.10.0/23` | VLAN 10 (`172.16.11.0/24`), VLAN 11 (`172.16.12.0/24`), VLAN 20 (`172.16.13.0/24`), VLAN 21 (`172.16.14.0/24`), VLAN 30 (`172.16.15.0/24`), VLAN 40 (`172.16.16.0/24`), VLAN 50 (`172.16.17.0/24`), VLAN 99 (`172.16.19.0/24`) | `.1` gateways; `DSW-A-1/2` distribution pair; `ASW-A-1/2/3` access |
| **Site B** | `172.16.20.0/23` | VLAN 10 (`172.16.21.0/24`), VLAN 11 (`172.16.22.0/24`), VLAN 20 (`172.16.23.0/24`), VLAN 21 (`172.16.24.0/24`), VLAN 30 (`172.16.25.0/24`), VLAN 40 (`172.16.26.0/24`), VLAN 50 (`172.16.27.0/24`), VLAN 99 (`172.16.29.0/24`) | `.1` gateways; `DSW-B-1/2` distribution pair; `ASW-B-2/3` access |
| **Site E (HQ / DC / Edge)** | `172.16.50.0/23` + `203.0.113.0/29` | VLAN 100 (`172.16.51.0/24`), VLAN 200 (`172.16.52.0/24`), VLAN 250 (`172.16.53.0/24`), VLAN 99 (`172.16.59.0/24`) | ISP GW `203.0.113.1`; NAT pool `203.0.113.2`–`203.0.113.6` |

## Loopbacks & Key Infrastructure Hosts

| Site | Device / Host | IP / Loopback |
| :--- | :--- | :--- |
| **A** | `DSW-A-1` | `172.16.0.80` |
| **A** | `DSW-A-2` | `172.16.0.81` |
| **B** | `DSW-B-1` | `172.16.0.82` |
| **B** | `DSW-B-2` | `172.16.0.83` |
| **E** | `DSW-E-2` | `172.16.0.88` |
| **E** | `CSW-1` | `172.16.0.89` |
| **E** | `CSW-2` | `172.16.0.90` |
| **E** | `Server` | `172.16.51.4` |
| **E** | `WLC` | `172.16.53.4` |

## Point-to-Point & Trunk Highlights

- **Edge to Core (`/30` links):** `Edge-R` `G0/0` (`172.16.0.1/30`) ↔ `CSW-1` `G1/0/1` (`172.16.0.2/30`); `Edge-R` `G0/1` (`172.16.0.5/30`) ↔ `CSW-2` `G1/0/1` (`172.16.0.6/30`).
- **Distribution to Core (`/30` links):** `DSW-A-1/2`, `DSW-B-1/2`, and `DSW-E-1` connect to `CSW-1` and `CSW-2` across `172.16.0.9/30`–`172.16.0.46/30`.
- **EtherChannel pairs:** `G1/0/23–24` used for `Channel-Group 1` trunks on `DSW-A-1/2`, `DSW-B-1/2`, and `CSW-1/2`.

## Pre-Cutover Audit Findings

1. **Site B HSRP vs. VLAN Mapping (High):** The HSRP sheet lists groups 10–17 (`172.16.21.1`–`172.16.21.8`) all under **VLAN 10** and references `DSW-B-3` through `DSW-B-8`, even though Site B's subnet plan defines VLANs 10, 11, 20, 21, 30, 40, 50, and 99 on `DSW-B-1/2`. Reconcile group-to-VLAN and device names before deployment.
2. **ACL Ordering & Scope (High):** Both the Site E and Site A ACL tables place `ALLOW DHCP` and `ALLOW DNS` for `172.16.10.0/23` ahead of `DENY FTP` for `172.16.17.0/24` and `172.16.27.0/24`, followed by `ALLOW FTP` for `172.16.0.0/16` and `DENY IP ANY ANY`. Verify wildcard masks, port/protocol syntax, and whether `ALLOW 172.16.0.0/16` unintentionally overrides narrower restrictions.
3. **Site Naming Drift (Medium):** The VLAN/SVI gateway list labels VLANs 100, 200, 250, and 99 (`172.16.51.1`–`172.16.59.1`) under **Site C**, whereas the design sheet assigns them to **Site E (HQ / DC)**.
4. **Access Trunk & Device Sheet Gaps (Low):** `ASW-A-1` allowed VLANs include `250` (not in Site A's VLAN table), and Site B's port sheet omits `ASW-B-1` while listing `500` in the `IP Addr Allocation` column.
