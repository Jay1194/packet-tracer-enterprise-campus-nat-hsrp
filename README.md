# Multi-Site Enterprise Campus Lab (Cisco Packet Tracer)

A multi-site enterprise networking lab built in Cisco Packet Tracer covering **Sites A, B, and E (HQ/Data Center & Edge)** with VLAN segmentation, LACP EtherChannel trunks, SVI inter-VLAN routing, HSRP gateway redundancy, NAT/PAT overload, and ACL filtering. Built as a NOC portfolio artifact with reproducible configs, design audit notes, and CLI verification evidence.

## Loom Walkthrough

<!-- LOOM VIDEO PLACEHOLDER: Replace YOUR_LOOM_VIDEO_ID with your published Loom share ID -->
[![Lab Walkthrough on Loom](https://cdn.loom.com/sessions/thumbnails/YOUR_LOOM_VIDEO_ID-with-play.gif)](https://www.loom.com/share/YOUR_LOOM_VIDEO_ID)

- **Watch on Loom:** [3-Minute NOC Lab Walkthrough](https://www.loom.com/share/YOUR_LOOM_VIDEO_ID)
- **What to cover (keep it ~2–4 min):**
  1. Quick tour of Sites A, B, and E in Packet Tracer (`Edge-R`, `CSW-1/2`, `DSW-A/B`, `ASW-A/B`, Server `172.16.51.4`, WLC `172.16.53.4`).
  2. Live `show` outputs: `show etherchannel summary`, `show standby brief` (plus an HSRP failover test), `show ip nat translations`, and `show access-lists`.
  3. One-sentence mention of your pre-cutover audit notes (Site B HSRP/VLAN mapping and ACL order).

## Repository Contents

- `enterprise-campus-lab.pkt` — Packet Tracer lab topology
- `lab-design-and-audit.md` — Subnetting, loopbacks, SVI/trunk assignments, and design audit notes
- `troubleshooting-runbook.md` — NOC triage steps for L2/L3, HSRP, NAT, and ACL incidents
- `screenshots/` — Topology and CLI verification captures referenced below

## Architecture & Topology

<!-- SCREENSHOT PLACEHOLDER: screenshots/01-topology-overview.png
     Show Sites A, B, and E, Edge-R, CSW-1/2, DSW-A/B, ASW-A/B, Server (172.16.51.4), and WLC (172.16.53.4). -->
![Topology Overview](screenshots/01-topology-overview.png)

- **Site A (`172.16.10.0/23` supernet):** Distribution (`DSW-A-1`, `DSW-A-2`), Access (`ASW-A-1`, `ASW-A-2`), VLANs 10, 11, 20, 21, 30, 40, 50, 99.
- **Site B (`172.16.20.0/23` supernet):** Distribution (`DSW-B-1`, `DSW-B-2`), Access (`ASW-B-1`, `ASW-B-2`), VLANs 10, 11, 20, 21, 30, 40, 50, 99.
- **Site E HQ/DC (`172.16.50.0/23` supernet + `203.0.113.0/29` public block):** `Edge-R`, `CSW-1`, `CSW-2`, Server (`172.16.51.4`), WLC (`172.16.53.4`), Loopbacks (`172.16.0.80`–`172.16.0.90`).

## Configuration Snippets & Verification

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

### 2. EtherChannel & 802.1Q Trunking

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

<!-- SCREENSHOT PLACEHOLDER: screenshots/02-etherchannel-trunk-verify.png
     Show `show etherchannel summary` and `show interfaces trunk` with Port-channel 1 up/in-use. -->
![EtherChannel and Trunk Verification](screenshots/02-etherchannel-trunk-verify.png)

```cisco
show etherchannel summary
show interfaces trunk
```

### 3. SVI & HSRP Gateway Redundancy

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

<!-- SCREENSHOT PLACEHOLDER: screenshots/03-hsrp-failover-brief.png
     Show `show standby brief` before and after failover testing. -->
![HSRP Verification](screenshots/03-hsrp-failover-brief.png)

```cisco
show standby brief
show standby Vlan10
```

### 4. Routing & Reachability

```cisco
configure terminal
ip route 0.0.0.0 0.0.0.0 172.16.0.2
router ospf 1
 router-id 172.16.0.80
 network 172.16.0.0 0.0.255.255 area 0
end
```

<!-- SCREENSHOT PLACEHOLDER: screenshots/04-routing-loopbacks-ping.png
     Show routing table entries and successful pings to loopbacks (172.16.0.80–172.16.0.90). -->
![Routing and Loopback Reachability](screenshots/04-routing-loopbacks-ping.png)

```cisco
show ip interface brief
show ip route
ping 172.16.0.89 source Loopback0
```

### 5. Edge NAT / PAT Overload (`Edge-R`)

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

<!-- SCREENSHOT PLACEHOLDER: screenshots/05-nat-translations-stats.png
     Show `show ip nat translations` and `show ip nat statistics`. -->
![NAT Translations and Statistics](screenshots/05-nat-translations-stats.png)

```cisco
show ip nat translations
show ip nat statistics
```

### 6. ACL Filtering (Adjust to Exact IOS Syntax Applied)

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

<!-- SCREENSHOT PLACEHOLDER: screenshots/06-acl-hit-counters.png
     Show `show access-lists` with non-zero match counters where applicable. -->
![ACL Hit Counters](screenshots/06-acl-hit-counters.png)

```cisco
show access-lists EDGE_FILTER
```

## Known Audit Notes & Design Discrepancies

- Site B HSRP vs. VLAN mapping: Source HSRP sheets list multiple groups/VIPs (`172.16.21.1`–`172.16.21.8`) under VLAN 10 alongside separate VLAN 11–99 subnets; reconcile group-to-VLAN assignments before production cutover.
- ACL statement ordering: Confirm broad `permit` entries do not shadow narrower `deny` statements in the final applied policy.
- Site naming consistency: Align references to Site C VLANs (`100`, `200`, `250`) with the Site A / Site B / Site E topology sheets.
