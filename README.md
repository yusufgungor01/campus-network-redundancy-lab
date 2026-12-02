# Campus Network Redundancy Lab (Cisco IOS)

A hands-on **Cisco Campus Network High-Availability Lab** combining a dual-homed three-tier / collapsed-core Cisco IOS architecture with structured **incident postmortems (RCAs)**. Instead of only documenting working configurations, every controlled failure scenario is tested, measured, and recorded like a real-world network operations incident report.

---

## Topology & Redundancy Architecture

```mermaid
flowchart TD
    ISP1["ISP-1 / Edge"] ---|"eBGP / Default"| C1["Core-1 (Lo0: 1.1.1.1)"]
    ISP2["ISP-2 / Edge"] ---|"eBGP / Default"| C2["Core-2 (Lo0: 2.2.2.2)"]
    C1 <-->|"Po1 (Gi0/1-2) | 10.0.0.0/30 | OSPF"| C2

    C1 ---|"Gi0/3 - Gi1/0/1 | 10.0.1.0/30"| D1["Dist-1 (Lo0: 3.3.3.3) | Root V10,20,99 | HSRP Active V10,20,99"]
    C1 ---|"Gi0/4 - Gi1/0/1 | 10.0.2.0/30"| D2["Dist-2 (Lo0: 4.4.4.4) | Root V30,40 | HSRP Active V30,40"]
    C2 ---|"Gi0/3 - Gi1/0/2 | 10.0.3.0/30"| D1
    C2 ---|"Gi0/4 - Gi1/0/2 | 10.0.4.0/30"| D2
    D1 <-->|"Po10 (Gi1/0/3-4) | L2 Trunk"| D2

    D1 ---|"Po11 (Gi1/0/5-6)"| A1["Access-1 (Mgmt: 10.10.99.11)"]
    D2 ---|"Po11 (Gi1/0/5-6)"| A1
    D1 ---|"Po12 (Gi1/0/7-8)"| A2["Access-2 (Mgmt: 10.10.99.12)"]
    D2 ---|"Po12 (Gi1/0/7-8)"| A2
```

### Design Principles

1. **Deterministic Layer 2 Loop Prevention (`Rapid PVST+`):**
   - `Dist-1` is the **Primary Root Bridge** for `VLAN 10, 20, 99` and **Secondary** for `VLAN 30, 40`.
   - `Dist-2` is the **Primary Root Bridge** for `VLAN 30, 40` and **Secondary** for `VLAN 10, 20, 99`.
   - STP root alignment matches the **HSRP Active gateway** per VLAN to prevent suboptimal L2 hairpins across the Distribution inter-switch trunk.
   - All host-facing access ports enforce `spanning-tree portfast` and `spanning-tree bpduguard enable`.

2. **Link Aggregation (`LACP / IEEE 802.3ad`):**
   - Active/Active `channel-group ... mode active` bundles between Core switches, Distribution switches, and Access uplinks tolerate single physical link/SFP failures with minimal or zero traffic disruption.

3. **First-Hop Gateway Redundancy (`HSRP v2` + Interface Tracking):**
   - Load-shared Active/Standby HSRP per VLAN (`priority 110` vs `100`, `preempt delay minimum 30`).
   - Uplink tracking (`track 1` & `track 2`) decrements priority by `15` per failed Core uplink so losing both uplinks forces deterministic gateway failover (`110 - 30 = 80 < 100`).

4. **Layer 3 Dynamic Routing (`OSPF Area 0`):**
   - Point-to-point routed uplinks (`ip ospf network point-to-point`) skip DR/BDR elections for faster convergence.
   - `passive-interface default` with explicit `no passive-interface` only on Core/Distribution routed links prevents unintended OSPF adjacencies on user VLANs.

5. **Postmortem Observability (`NTP + Syslog`):**
   - Synchronized clocks (`ntp server 10.10.99.100`) and `service timestamps log datetime msec` ensure sub-second timeline correlation across all switches during outage analysis.

---

## VLAN & IP Addressing Plan

### VLANs & HSRP Gateways

| VLAN ID | Name | Subnet | HSRP VIP | Dist-1 SVI | Dist-2 SVI | Primary Root / HSRP Active |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| **10** | `USERS` | `10.10.10.0/24` | `10.10.10.1` | `10.10.10.2` | `10.10.10.3` | **Dist-1** |
| **20** | `SERVERS` | `10.10.20.0/24` | `10.10.20.1` | `10.10.20.2` | `10.10.20.3` | **Dist-1** |
| **30** | `GUEST` | `10.10.30.0/24` | `10.10.30.1` | `10.10.30.3` | `10.10.30.2` | **Dist-2** |
| **40** | `IOT` | `10.10.40.0/24` | `10.10.40.1` | `10.10.40.3` | `10.10.40.2` | **Dist-2** |
| **99** | `MGMT` | `10.10.99.0/24` | `10.10.99.1` | `10.10.99.2` | `10.10.99.3` | **Dist-1** |

### Point-to-Point Routed Links (`OSPF Area 0`)

| Link | Source Interface | Source IP | Target Interface | Target IP | Subnet |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Core-1 ↔ Core-2** | `Core-1 Po1` (`Gi0/1-2`) | `10.0.0.1` | `Core-2 Po1` (`Gi0/1-2`) | `10.0.0.2` | `10.0.0.0/30` |
| **Core-1 ↔ Dist-1** | `Core-1 Gi0/3` | `10.0.1.1` | `Dist-1 Gi1/0/1` | `10.0.1.2` | `10.0.1.0/30` |
| **Core-1 ↔ Dist-2** | `Core-1 Gi0/4` | `10.0.2.1` | `Dist-2 Gi1/0/1` | `10.0.2.2` | `10.0.2.0/30` |
| **Core-2 ↔ Dist-1** | `Core-2 Gi0/3` | `10.0.3.1` | `Dist-1 Gi1/0/2` | `10.0.3.2` | `10.0.3.0/30` |
| **Core-2 ↔ Dist-2** | `Core-2 Gi0/4` | `10.0.4.1` | `Dist-2 Gi1/0/2` | `10.0.4.2` | `10.0.4.0/30` |

### Access Layer Management IPs
- **Access-1 (`VLAN 99`):** `10.10.99.11/24` (Default Gateway: `10.10.99.1`)
- **Access-2 (`VLAN 99`):** `10.10.99.12/24` (Default Gateway: `10.10.99.1`)

---

## Cisco Verification Cheatsheet

```cisco
! Layer 2 & EtherChannel
show etherchannel summary
show lacp neighbor
show spanning-tree summary
show spanning-tree vlan 10

! First-Hop Redundancy (HSRP)
show standby brief
show track

! Layer 3 Routing (OSPF)
show ip ospf neighbor
show ip route ospf
show ip interface brief

! Incident Timeline & Logs
show clock detail
show logging
```

---

## Failure Scenarios & Incident Playbooks

| ID | Scenario | Target Protocols | Status | Playbook |
| :--- | :--- | :--- | :--- | :--- |
| **INC-001** | Single LACP Member Link Failure vs. Full Port-Channel Loss | `LACP`, `Rapid PVST+` | Playbook Ready | [01-uplink-failover-playbook.md](incidents/01-uplink-failover-playbook.md) |
| **INC-002** | Primary Distribution Switch Failure (Root Bridge + HSRP Active) | `Rapid PVST+`, `HSRP` | Playbook Ready | [02-dist-switch-hsrp-stp-failover-playbook.md](incidents/02-dist-switch-hsrp-stp-failover-playbook.md) |
| **INC-003** | Dual Core Uplink Loss & OSPF / HSRP Track Failover | `OSPF`, `HSRP Track` | Playbook Ready | [03-core-ospf-uplink-failover-playbook.md](incidents/03-core-ospf-uplink-failover-playbook.md) |
| **INC-004** | Rogue Switch / BPDU Guard Err-Disabled Port Incident | `BPDU Guard`, `PortFast` | Playbook Ready | [04-bpdu-guard-rogue-switch-playbook.md](incidents/04-bpdu-guard-rogue-switch-playbook.md) |

---

## Repository Structure

```text
campus-network-redundancy-lab/
├── README.md
├── configs/
│   ├── core-1.cfg
│   ├── core-2.cfg
│   ├── dist-1.cfg
│   ├── dist-2.cfg
│   ├── access-1.cfg
│   └── access-2.cfg
├── topology/
│   └── .gitkeep
└── incidents/
    ├── TEMPLATE.md
    ├── 01-uplink-failover-playbook.md
    ├── 02-dist-switch-hsrp-stp-failover-playbook.md
    ├── 03-core-ospf-uplink-failover-playbook.md
    └── 04-bpdu-guard-rogue-switch-playbook.md
```
