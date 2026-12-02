# INC-XXX: [Short Incident Title]

- **Date:** `YYYY-MM-DD`
- **Author:** Yusuf Güngör
- **Status:** `Draft | Complete`
- **Lab Platform:** `[Cisco Packet Tracer / GNS3 / EVE-NG / CML / Physical Catalyst]`
- **IOS / Image Version:** `[e.g., IOSv 15.6 / IOS-XE 17.x / Catalyst 2960-3560]`
- **Affected Devices:** `[e.g., Dist-1, Dist-2, Access-1]`
- **Affected Protocols:** `[e.g., Rapid PVST+, LACP, HSRP v2, OSPF]`

---

## 1. Executive Summary

> 2–4 sentences summarizing what failed, how the Cisco redundancy design reacted, whether traffic shifted automatically, and the total user impact.

---

## 2. Impact & Measured Failover Metrics

| Metric | Measured Value | Notes |
| :--- | :--- | :--- |
| **Affected VLANs / Subnets** | `[e.g., VLAN 10 (10.10.10.0/24)]` | |
| **Test Path (Source -> Destination)** | `[e.g., PC-1 (10.10.10.10) -> Core-1 Lo0 (1.1.1.1)]` | |
| **Continuous Ping Interval & Count** | `[e.g., ping -t / ping repeat 200]` | |
| **Packets Lost During Failover** | `[e.g., X packets]` | |
| **Packets Lost During Preemption/Failback** | `[e.g., X packets]` | |
| **Total Convergence / Recovery Time** | `[e.g., X.X seconds]` | |
| **Severity** | `[SEV-1 Full Outage / SEV-2 Degraded / SEV-3 Transparent]` | |

---

## 3. Fault Injection & Expected vs. Actual Behavior

- **Trigger Command / Action:**
  ```cisco
  ! Exact CLI command or physical/simulator link cut used to simulate the outage
  ```
- **Expected Behavior:** `[Describe expected STP/LACP/HSRP/OSPF convergence behavior]`
- **Actual Observed Behavior:** `[Describe exact observations, anomalies, or unexpected drops]`

---

## 4. Incident Timeline (NTP-Synchronized)

| Timestamp | Device | Event / Syslog / Observation |
| :--- | :--- | :--- |
| `HH:MM:SS.mmm` | `Client / Host` | Baseline verified; continuous ICMP/UDP test started |
| `HH:MM:SS.mmm` | `[Device]` | Fault injected (`shutdown` / cable disconnected) |
| `HH:MM:SS.mmm` | `[Device]` | `%LINK-3-UPDOWN` / `%LINEPROTO-5-UPDOWN` logged |
| `HH:MM:SS.mmm` | `[Device]` | Protocol state transition (`%HSRP-5-STATECHANGE` / `%OSPF-5-ADJCHG` / STP topology change) |
| `HH:MM:SS.mmm` | `Client / Host` | Traffic resumed over backup path |

---

## 5. Root Cause & Protocol-Level Analysis

### Layer 2 (`Rapid PVST+` / `LACP`)
- Root bridge role, blocked/forwarding port transitions, TCN (Topology Change Notification) propagation, or LACP member state (`P` vs `D`/`I`).

### First-Hop Gateway (`HSRP v2`)
- Active/Standby state transition, priority decrement via `track`, and `preempt` behavior.

### Layer 3 (`OSPF`)
- Neighbor Dead interval or fast link-down detection, LSA flooding, and routing table update.

---

## 6. Evidence (`show` Outputs & Syslog)

```cisco
! Paste exact Cisco IOS command outputs captured during/after the incident:
! - show etherchannel summary
! - show spanning-tree vlan 10
! - show standby brief
! - show ip ospf neighbor
! - show logging
```

---

## 7. Remediation & Hardening Action Items

- [ ] `[Action 1 - e.g., Tune HSRP timers or preempt delay]`
- [ ] `[Action 2 - e.g., Enable BPDU Guard / Loop Guard / Root Guard]`
- [ ] `[Action 3 - e.g., Add BFD or adjust OSPF hello/dead timers]`

---

## 8. Lessons Learned

- **What went well:** ...
- **What went wrong / surprised us:** ...
- **Key engineering takeaway:** ...
