# INC-002 Playbook: Primary Distribution Switch Failure (Rapid PVST+ & HSRP)

- **Status:** `Playbook Ready`
- **Target Devices:** `Dist-1`, `Dist-2`, `Access-1`, `Core-1`
- **Target Protocols:** `Rapid PVST+` + `HSRP v2` + `OSPF`

---

## Objective

Simulate a complete failure of **`Dist-1`** (which is simultaneously the **Primary STP Root Bridge** and **HSRP Active gateway** for `VLAN 10, 20, 99`) and verify that **`Dist-2`** takes over both Layer 2 root leadership and Layer 3 default-gateway forwarding seamlessly.

---

## 1. Pre-Test Baseline Verification (Cisco CLI)

```cisco
! On Dist-1 and Dist-2
show standby brief
show spanning-tree vlan 10
show ip ospf neighbor

! On Access-1
show spanning-tree vlan 10
show mac address-table dynamic vlan 10
```

Expected baseline:
- `Dist-1` is **Active** for `VLAN 10, 20, 99` and **Root Bridge** for `VLAN 10, 20, 99`.
- `Dist-2` is **Standby** for `VLAN 10, 20, 99`.
- Continuous ping running from a `VLAN 10` host (`10.10.10.10`) to `Core-1` (`1.1.1.1`).

---

## 2. Fault Injection Steps

1. Simulate total failure of **`Dist-1`** (power off device in simulator, or shut down all active uplinks/downlinks on `Dist-1`):
   ```cisco
   ! In CLI simulation (if not powering off node):
   configure terminal
   interface range GigabitEthernet1/0/1 - 8
    shutdown
   interface range Vlan10, Vlan20, Vlan30, Vlan40, Vlan99
    shutdown
   end
   ```
2. Observe failover on **`Dist-2`** and **`Access-1`**:
   ```cisco
   ! On Dist-2
   show standby brief
   show spanning-tree vlan 10
   show ip ospf neighbor
   show logging | last 30

   ! On Access-1
   show spanning-tree vlan 10
   show arp
   ```
3. Verify `Dist-2` transitions to `Active` for `VLAN 10, 20, 99` (via HSRP hello timeout — default 10s unless tuned) and becomes the new STP Root Bridge for `VLAN 10, 20, 99`.
4. Verify `Core-1` / `Core-2` OSPF routing table updates next-hop for `10.10.10.0/24` exclusively toward `Dist-2`.
5. Restore **`Dist-1`** and observe `preempt delay minimum 30` behavior during recovery:
   - Notice whether `Dist-1` waits 30 seconds before reclaiming HSRP Active so OSPF and STP converge first.

---

## 3. Recorded Lab Results *(Fill in after execution)*

- **HSRP Timers Used:** `[Default 3s/10s or Tuned]`
- **Failover Packet Loss (`Dist-1` down):** `[TBD]`
- **Total Outage Duration:** `[TBD]`
- **Failback Packet Loss (`Dist-1` restored with preempt delay 30s):** `[TBD]`
- **Key Observation:** `[Did STP/OSPF converge before HSRP preempted back?]`
