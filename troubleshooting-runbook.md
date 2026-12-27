# NOC Troubleshooting Runbook

Quick triage steps for incidents across **Sites A, B, and E** in this lab[cite: 1].

## Triage Order

1. **Physical / Trunk / EtherChannel** (Layer 1–2)
2. **SVIs & HSRP Gateway State** (First-hop redundancy)
3. **OSPF / Static Routing & Loopbacks** (Layer 3 reachability)
4. **NAT / PAT Overload** (Edge egress)
5. **ACL Ordering & Counters** (Policy drops)

## 1. EtherChannel & 802.1Q Trunk Issues

- **Symptoms:** Intermittent VLAN drops, asymmetric traffic, or port-channel down between `DSW` and `CSW` / `ASW` pairs[cite: 1].
- **Checks:**
  ```cisco
  show etherchannel summary
  show interfaces trunk
  show cdp neighbors detail
  ```
- **Fix focus:** Confirm matching LACP mode, native/allowed VLAN lists (watch for `250` or `99` mismatches), and no err-disabled ports[cite: 1].

## 2. HSRP Gateway & Failover Issues

- **Symptoms:** Hosts in a VLAN lose default gateway reachability or flap between `DSW-1` and `DSW-2`[cite: 1].
- **Checks:**
  ```cisco
  show standby brief
  show ip interface brief
  ```
- **Fix focus:** Verify HSRP group numbers match the SVI VLAN ID, virtual IPs match `.1` gateways, and priority/preempt settings align with the audit notes[cite: 1].

## 3. Routing & Loopback Reachability

- **Symptoms:** Remote site subnets or loopbacks (`172.16.0.80`–`172.16.0.90`) unreachable[cite: 1].
- **Checks:**
  ```cisco
  show ip route
  show ip ospf neighbor
  ping 172.16.0.89 source Loopback0
  ```
- **Fix focus:** Check `/30` transit links (`172.16.0.1/30`–`172.16.0.46/30`), OSPF area 0 adjacencies, and default route handoff to `Edge-R`[cite: 1].

## 4. Edge NAT / PAT Overload (`Edge-R`)

- **Symptoms:** Internal hosts fail external reachability or exhaust translations[cite: 1].
- **Checks:**
  ```cisco
  show ip nat translations
  show ip nat statistics
  ```
- **Fix focus:** Confirm `ip nat inside`/`outside` directions on `G0/0` and `G0/1`, verify `EDGE_PUBLIC` (`203.0.113.2`–`203.0.113.6`), and check ACL source coverage[cite: 1].

## 5. ACL Filtering & Unexpected Drops

- **Symptoms:** DNS, DHCP, FTP, or management traffic blocked toward `172.16.51.4` (`Server`)[cite: 1].
- **Checks:**
  ```cisco
  show access-lists
  show ip interface | include line|Outgoing|Inbound
  ```
- **Fix focus:** Confirm direction (`in`/`out`), interface placement, and sequence order before changing rules during a maintenance window[cite: 1].
