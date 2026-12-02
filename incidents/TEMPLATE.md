# INC-XXX: [Short Incident Title]

- **Date:** `YYYY-MM-DD`
- **Author:** Yusuf Güngör
- **Status:** `Draft | Complete`
- **Lab Environment:** `[e.g., Cisco Packet Tracer / GNS3 / EVE-NG]`
- **Affected Protocols:** `[e.g., LACP, RSTP, HSRP, OSPF]`

---

## 1. Summary

> Brief 2-3 sentence overview of what failed, how the redundancy mechanism responded, and the end-user impact.

## 2. Impact & Measured Metrics

| Metric | Observed Value |
| :--- | :--- |
| **Affected VLANs / Subnets** | `[e.g., VLAN 10, 20]` |
| **Packet Loss (Continuous Ping)** | `[e.g., X lost packets]` |
| **Measured Failover / Recovery Time** | `[e.g., X.X seconds]` |
| **Service Disruption Severity** | `[None / Degraded / Full Outage]` |

## 3. Trigger & Fault Injection

- **Action Taken:** `[e.g., Executed 'shutdown' on Dist-1 Gi0/1]`
- **Expected Behavior:** `[What should happen according to design]`
- **Actual Behavior:** `[What actually happened during the test]`

## 4. Timeline (UTC / NTP-Synced)

| Time | Event / Observation |
| :--- | :--- |
| `00:00:00` | Baseline verified; continuous ping running from Client-A to Server/Gateway |
| `00:00:10` | Fault injected (`...`) |
| `00:00:11` | Syslog / interface state transition observed (`...`) |
| `00:00:XX` | Failover completed; traffic restored |

## 5. Root Cause & Protocol Analysis

Explain **why** the behavior occurred at the protocol level:
- **Layer 2 (`RSTP` / `LACP`):** ...
- **Gateway (`HSRP`):** ...
- **Layer 3 (`OSPF`):** ...

### Verification Outputs

```text
! Paste key verification outputs here (e.g., show spanning-tree, show etherchannel summary, show standby brief, show ip ospf neighbor)
```

## 6. Resolution & Hardening Action Items

- [ ] `[e.g., Enable HSRP interface tracking on uplink Gi0/1]`
- [ ] `[e.g., Tune OSPF hello/dead timers or BFD where supported]`
- [ ] `[e.g., Configure PortFast + BPDU Guard on all access ports]`

## 7. Lessons Learned

- **What went well:** ...
- **What went wrong / surprised us:** ...
- **Key takeaway:** ...
