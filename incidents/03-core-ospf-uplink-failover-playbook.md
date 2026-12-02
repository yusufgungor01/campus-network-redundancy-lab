# INC-003 Playbook: Core Uplink Loss & HSRP Interface Tracking / OSPF Failover

- **Status:** `Playbook Ready`
- **Target Devices:** `Dist-1`, `Core-1`, `Core-2`
- **Target Protocols:** `OSPF (Area 0)` + `HSRP Object Tracking`

---

## Objective

Test two Layer 3 uplink failure scenarios on **`Dist-1`**:
1. **Single Core Uplink Failure (`Gi1/0/1` to `Core-1`):** Verify `OSPF` reconverges via `Dist-1 -> Core-2` (`Gi1/0/2`) while `Dist-1` remains HSRP Active (`110 - 15 = 95`? Wait: verify decrement math vs Standby priority!).
   - *Design Note:* With `priority 110` and `track 1 decrement 15`, losing **one** uplink drops priority to `95 < 100`, triggering HSRP failover to `Dist-2` (which still has both Core uplinks). If you prefer `Dist-1` to stay Active on single-uplink loss and fail over only when **both** uplinks drop, change `decrement 15` to `decrement 8` (`110 - 8 = 102 > 100`, `110 - 16 = 94 < 100`). Documenting this behavior in a test report is a great real-world insight!
2. **Dual Core Uplink Failure (`Gi1/0/1` and `Gi1/0/2`):** Verify `Dist-1` is completely isolated from the Core and `HSRP` tracking forces `Dist-2` to take over Active gateway immediately rather than black-holing outbound traffic.

---

## 1. Pre-Test Baseline Verification (Cisco CLI)

```cisco
! On Dist-1
show ip ospf neighbor
show ip route 0.0.0.0
show track
show standby brief
```

Start continuous ping from a `VLAN 10` host (`10.10.10.10`) to `Core-1` Loopback (`1.1.1.1`) and `Core-2` Loopback (`2.2.2.2`).

---

## 2. Fault Injection Steps

### Phase A: Single Core Uplink Cut (`Dist-1 <-> Core-1`)
1. On **`Dist-1`**, shut down `Gi1/0/1`:
   ```cisco
   configure terminal
   interface GigabitEthernet1/0/1
    shutdown
   end
   ```
2. Check OSPF adjacency, routing table, and HSRP priority/state:
   ```cisco
   show ip ospf neighbor
   show ip route ospf
   show track
   show standby brief
   ```

### Phase B: Second Core Uplink Cut (`Dist-1 <-> Core-2`)
1. With `Gi1/0/1` still down, shut down `Gi1/0/2` on **`Dist-1`**:
   ```cisco
   configure terminal
   interface GigabitEthernet1/0/2
    shutdown
   end
   ```
2. Verify `Dist-1` has no OSPF neighbors left and verify **`Dist-2`** takes over as HSRP Active for `VLAN 10, 20, 99`, restoring reachability from `VLAN 10` hosts to `Core-1`/`Core-2` via `Dist-2`.
3. Restore both uplinks (`no shutdown`) and verify clean convergence.

---

## 3. Recorded Lab Results *(Fill in after execution)*

| Phase | Trigger | Packets Lost | Convergence Time | HSRP State (`Dist-1` / `Dist-2`) |
| :--- | :--- | :--- | :--- | :--- |
| **Phase A** | `Dist-1 Gi1/0/1 shutdown` | `[TBD]` | `[TBD]` | `[TBD]` |
| **Phase B** | `Dist-1 Gi1/0/2 shutdown` | `[TBD]` | `[TBD]` | `[TBD]` |
