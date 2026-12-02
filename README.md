# Campus Network Redundancy Lab

A hands-on campus network high-availability lab combining **three-tier / collapsed-core redundancy design** with structured **incident postmortems (RCAs)**. Instead of only documenting working configurations, each failure test is recorded like a real-world engineering incident report.

## Architecture Overview

```mermaid
flowchart TD
    ISP1["ISP-1 / Edge"] --- C1["Core-1 (L3 / OSPF)"]
    ISP2["ISP-2 / Edge"] --- C2["Core-2 (L3 / OSPF)"]
    C1 <-->|"LACP Port-Channel + OSPF"| C2

    C1 --- D1["Dist-1 (STP Root / HSRP Active)"]
    C1 --- D2["Dist-2 (STP Secondary / HSRP Standby)"]
    C2 --- D1
    C2 --- D2
    D1 <-->|"LACP Trunk"| D2

    D1 --- A1["Access-1 (VLAN 10 / 20)"]
    D2 --- A1
    D1 --- A2["Access-2 (VLAN 30 / 40)"]
    D2 --- A2
```

## Redundancy & Observability Stack

| Layer | Protocol / Feature | Purpose |
| :--- | :--- | :--- |
| **Layer 2** | **RSTP / Rapid PVST+ (802.1w)** | Sub-second/fast L2 loop prevention, deterministic Primary & Secondary Root Bridge placement, PortFast & BPDU Guard on edge ports |
| **Layer 2** | **LACP (802.3ad / EtherChannel)** | Physical link aggregation between Distribution/Core switches for bandwidth and single-link fault tolerance |
| **Gateway (FHRP)** | **HSRP** *(or VRRP)* | Active/Standby default gateway per VLAN with priority, preempt, and uplink/interface tracking |
| **Layer 3** | **OSPF (Area 0)** | Dynamic routing across redundant routed uplinks with automatic path reconvergence |
| **Observability** | **NTP + Syslog** | Synchronized device clocks and centralized event logs for accurate incident timelines |

## Planned Failure Scenarios & Incident Reports

| ID | Scenario | Target Layer | Status | Report |
| :--- | :--- | :--- | :--- | :--- |
| **INC-001** | Single LACP Member Link Failure vs. Full Port-Channel Loss | L2 (`LACP` / `RSTP`) | Playbook Ready | [01-uplink-failover-playbook.md](incidents/01-uplink-failover-playbook.md) |
| **INC-002** | Primary Distribution Switch Failure (Root Bridge & HSRP Active Loss) | L2 + FHRP (`RSTP` + `HSRP`) | Planned | — |
| **INC-003** | Core Uplink Cut & OSPF Reconvergence | L3 (`OSPF`) | Planned | — |
| **INC-004** | Rogue Switch / BPDU Guard Trigger on Access Port | L2 Security (`BPDU Guard`) | Planned | — |

## Repository Structure

```text
campus-network-redundancy-lab/
├── README.md
├── configs/        # Device running-configs (Core, Distribution, Access)
├── topology/       # Lab topology files (.pkt, GNS3/EVE-NG exports, diagrams)
└── incidents/      # Incident postmortems and failure test playbooks
    ├── TEMPLATE.md
    └── 01-uplink-failover-playbook.md
```

## How to Document a New Incident Test

1. Copy [`incidents/TEMPLATE.md`](incidents/TEMPLATE.md) into `incidents/XX-short-name.md`.
2. Trigger a controlled fault in your lab (e.g., `shutdown` an uplink, disconnect a trunk, or power off a primary switch).
3. Record continuous ping drops, failover duration, syslog timestamps, and `show` command outputs.
4. Document the root cause, observed protocol behavior, and hardening action items.
