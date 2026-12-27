# Multi-Site Enterprise Campus Network Lab (Cisco Packet Tracer)

A multi-site enterprise campus networking lab built in Cisco Packet Tracer covering **Sites A, B, and E (HQ/Data Center & Edge)**. Demonstrates **VLAN segmentation, 802.1Q trunking, LACP EtherChannel, SVI inter-VLAN routing, HSRP gateway redundancy, OSPF, NAT/PAT overload, extended ACL filtering, NOC triage, and pre-cutover design auditing**.

**Core Skills:** VLANs · 802.1Q Trunks · LACP EtherChannel · SVI Routing · HSRP · OSPF · NAT/PAT Overload · Extended ACLs · Fault Isolation · Incident Triage · Design Audit

## Loom Walkthrough

<!-- LOOM VIDEO PLACEHOLDER: Replace YOUR_LOOM_VIDEO_ID with your published Loom share ID -->
[![Lab Walkthrough on Loom](https://cdn.loom.com/sessions/thumbnails/YOUR_LOOM_VIDEO_ID-with-play.gif)](https://www.loom.com/share/YOUR_LOOM_VIDEO_ID)

- **Watch on Loom:** [3-Minute NOC Lab Walkthrough](https://www.loom.com/share/YOUR_LOOM_VIDEO_ID) — Topology tour, live `show` verification, HSRP failover check, and audit findings.

## Packet Tracer Lab File

`enterprise-campus-lab.pkt` is hosted externally to keep the repository lightweight.

- **Download Lab (`enterprise-campus-lab.pkt`):** *(Replace with your Google Drive, OneDrive, or GitHub Release link)*

## Repository Documentation & Artifacts

- `README.md` — Project overview, architecture summary, verification snippets, and embedded proof.
- `lab-design-and-audit.md` — IP subnets, loopbacks, VLAN/trunk mappings, and pre-cutover audit findings for Sites A, B, and E.
- `troubleshooting-runbook.md` — NOC triage procedures for L2/L3 links, HSRP failover, routing, NAT/PAT, and ACL drops.
- `screenshots/01-topology-overview.png` — Full Packet Tracer topology across Sites A, B, and E (`Edge-R`, `CSW-1/2`, `DSW-A/B`, `ASW-A/B`, Server, WLC).
- `screenshots/02-etherchannel-trunk-verify.png` — CLI verification of LACP Port-channel status and allowed 802.1Q trunk VLANs.
- `screenshots/03-hsrp-failover-brief.png` — `show standby brief` output confirming active/standby gateways and failover.
- `screenshots/04-routing-loopbacks-ping.png` — Routing table entries and loopback reachability tests.
- `screenshots/05-nat-translations-stats.png` — Active NAT/PAT translations and overload statistics on `Edge-R`.
- `screenshots/06-acl-hit-counters.png` — Access-list match counters validating permit/deny enforcement.

## Architecture & Addressing Summary

<!-- SCREENSHOT PLACEHOLDER: screenshots/01-topology-overview.png -->
![Topology Overview](screenshots/01-topology-overview.png)

| Scope | Devices / Key Hosts | Addressing / VLANs |
| :--- | :--- | :--- |
| **Site A (Campus)** | `DSW-A-1`, `DSW-A-2`, `ASW-A-1`, `ASW-A-2` | `172.16.10.0/23` supernet · VLANs 10, 11, 20, 21, 30, 40, 50, 99 |
| **Site B (Campus)** | `DSW-B-1`, `DSW-B-2`, `ASW-B-1`, `ASW-B-2` | `172.16.20.0/23` supernet · VLANs 10, 11, 20, 21, 30, 40, 50, 99 |
| **Site E (HQ / DC / Edge)** | `Edge-R`, `CSW-1`, `CSW-2`, Server (`172.16.51.4`), WLC (`172.16.53.4`) | `172.16.50.0/23` + `203.0.113.0/29` public · Loopbacks `172.16.0.80`–`172.16.0.90` |

## Configuration & CLI Verification

### 1. VLANs, Loopbacks & Point-to-Point Links

```cisco
configure terminal
vlan 10,11,20,21,30,40,50,99,250
exit

interface Loopback0
 ip address 172.16.0.80 255.255.255.255
 no shutdown

interface GigabitEthernet1/0/1
 description Link to CSW-1
 ip address 172.16.0.9 255.255.255.252
 no shutdown

interface GigabitEthernet1/0/2
 description Link to CSW-2
 ip address 172.16.0.13 255.255.255.252
 no shutdown
end
```

### 2. LACP EtherChannel & 802.1Q Trunking

```cisco
configure terminal
interface range GigabitEthernet1/0/23 - 24
 channel-group 1 mode active
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,11,20,21,30,40,50,99,250
 no shutdown
end
```

<!-- SCREENSHOT PLACEHOLDER: screenshots/02-etherchannel-trunk-verify.png -->
![EtherChannel and Trunk Verification](screenshots/02-etherchannel-trunk-verify.png)

```cisco
show etherchannel summary
show interfaces trunk
```

### 3. SVI Routing & HSRP Redundancy

```cisco
configure terminal
ip routing

interface Vlan10
 ip address 172.16.11.2 255.255.255.0
 standby version 2
 standby 10 ip 172.16.11.1
 standby 10 priority 110
 standby 10 preempt
 no shutdown
end
```

<!-- SCREENSHOT PLACEHOLDER: screenshots/03-hsrp-failover-brief.png -->
![HSRP Verification](screenshots/03-hsrp-failover-brief.png)

```cisco
show standby brief
show standby Vlan10
```

### 4. Routing & Loopback Reachability

```cisco
configure terminal
ip route 0.0.0.0 0.0.0.0 172.16.0.2
router ospf 1
 router-id 172.16.0.80
 network 172.16.0.0 0.0.255.255 area 0
end
```

<!-- SCREENSHOT PLACEHOLDER: screenshots/04-routing-loopbacks-ping.png -->
![Routing and Loopback Reachability](screenshots/04-routing-loopbacks-ping.png)

```cisco
show ip interface brief
show ip route
ping 172.16.0.89 source Loopback0
```

### 5. NAT / PAT Overload (`Edge-R`)

```cisco
configure terminal
interface GigabitEthernet0/0
 ip address 172.16.0.1 255.255.255.252
 ip nat inside
 no shutdown

interface GigabitEthernet0/1
 ip address 172.16.0.5 255.255.255.252
 ip nat outside
 no shutdown

ip access-list standard NAT_POOL_ACL
 permit 172.16.0.0 0.0.255.255

ip nat pool EDGE_PUBLIC 203.0.113.2 203.0.113.6 netmask 255.255.255.248
ip nat inside source list NAT_POOL_ACL pool EDGE_PUBLIC overload
end
```

<!-- SCREENSHOT PLACEHOLDER: screenshots/05-nat-translations-stats.png -->
![NAT Translations and Statistics](screenshots/05-nat-translations-stats.png)

```cisco
show ip nat translations
show ip nat statistics
```

### 6. Extended ACL Filtering

```cisco
configure terminal
ip access-list extended EDGE_FILTER
 permit udp 172.16.10.0 0.0.1.255 host 172.16.51.4 eq domain
 permit udp 172.16.10.0 0.0.1.255 host 172.16.51.4 eq bootps
 deny tcp 172.16.17.0 0.0.0.255 host 172.16.51.4 eq ftp
 deny tcp 172.16.27.0 0.0.0.255 host 172.16.51.4 eq ftp
 permit tcp 172.16.0.0 0.0.255.255 host 172.16.51.4 eq ftp
 deny ip any any log
exit

interface GigabitEthernet1/0/24
 ip access-group EDGE_FILTER out
end
```

<!-- SCREENSHOT PLACEHOLDER: screenshots/06-acl-hit-counters.png -->
![ACL Hit Counters](screenshots/06-acl-hit-counters.png)

```cisco
show access-lists EDGE_FILTER
```

## Pre-Cutover Audit Notes

- **Site B HSRP vs. VLAN mapping:** Multiple HSRP groups/VIPs (`172.16.21.1`–`172.16.21.8`) appear under VLAN 10 alongside separate VLAN 11–99 subnets; reconcile group-to-VLAN bindings prior to cutover.
- **ACL statement ordering:** Verify broad `permit` entries do not shadow narrower `deny` statements in the applied policy.
- **Naming consistency:** Reconcile references to Site C VLANs (`100`, `200`, `250`) with the Site A, B, and E topology sheets.
