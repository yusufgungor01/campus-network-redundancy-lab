# INC-001 Playbook: LACP Member Link Failure vs. Full Uplink Loss (Cisco IOS)

- **Status:** `Playbook Ready`
- **Target Devices:** `Access-1`, `Dist-1`, `Dist-2`
- **Target Protocols:** `LACP (802.3ad / EtherChannel)` + `Rapid PVST+ (802.1w)`

---

## Objective

Compare two distinct Layer 2 failure modes on the Access-to-Distribution uplink:
1. **Phase A (Single Member Failure):** Shut down one physical link inside `Port-Channel 1` (`Gi0/1`) and verify LACP maintains forwarding with zero/minimal packet loss.
2. **Phase B (Full Port-Channel Failure):** Shut down the entire `Port-Channel 1` (`Access-1 -> Dist-1`) and measure how fast `Rapid PVST+` transitions `Port-Channel 2` (`Access-1 -> Dist-2`) from `Altn BLK` to `Root FWD`.

---

## 1. Pre-Test Baseline Verification (Cisco CLI)

Run on **`Access-1`** and **`Dist-1`** before injecting any fault:

```cisco
! On Access-1
show etherchannel summary
show lacp neighbor
show spanning-tree vlan 10
show mac address-table dynamic vlan 10

! On Dist-1
show etherchannel summary
show spanning-tree vlan 10
```

Expected baseline on `Access-1`:
- `Po1` (`Gi0/1`, `Gi0/2`) is `SU` (Layer 2, in use) and `Root FWD` for `VLAN 10`.
- `Po2` (`Gi0/3`, `Gi0/4`) is `SU` and `Altn BLK` for `VLAN 10`.

Start a continuous ping from a `VLAN 10` host (e.g., `10.10.10.10`) to `Core-1` Loopback (`1.1.1.1`) or `VLAN 10` HSRP VIP (`10.10.10.1`):
- Windows: `ping -t 1.1.1.1`
- Cisco IOS Host/Router: `ping 1.1.1.1 repeat 500 timeout 1`

---

## 2. Fault Injection Steps

### Phase A: Single LACP Member Link Failure
1. On **`Access-1`**, shut down one member of `Po1`:
   ```cisco
   configure terminal
   interface GigabitEthernet0/1
    shutdown
   end
   ```
2. Observe continuous ping output and run verification:
   ```cisco
   show etherchannel summary
   show lacp internal
   show logging | last 20
   ```
3. Verify `Gi0/2` remains `P` (bundled) and `Po1` stays `SU` without STP topology recalculation.
4. Restore the link before Phase B:
   ```cisco
   configure terminal
   interface GigabitEthernet0/1
    no shutdown
   end
   ```

### Phase B: Full Port-Channel Failure (`Rapid PVST+` Failover)
1. Confirm `Po1` is back up with both `Gi0/1` and `Gi0/2` in `P` state.
2. On **`Access-1`**, shut down the entire `Port-channel1` interface:
   ```cisco
   configure terminal
   interface Port-channel1
    shutdown
   end
   ```
3. Immediately observe continuous ping drops and check STP convergence:
   ```cisco
   show spanning-tree vlan 10
   show spanning-tree vlan 10 detail | include ieee|topology|occurred
   show logging | last 30
   ```
4. Verify `Po2` (`Access-1 -> Dist-2`) is now `Root FWD` for `VLAN 10` and traffic flows via `Dist-2 -> Po10 -> Dist-1` (or routed via `Dist-2 -> Core`).
5. Restore `Po1` and measure failback (recovery) packet loss:
   ```cisco
   configure terminal
   interface Port-channel1
    no shutdown
   end
   ```

---

## 3. Recorded Lab Results *(Fill in after execution)*

| Phase | Action | Packets Lost | Failover Time | Expected vs. Actual Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Phase A** | `Access-1 Gi0/1 shutdown` | `[TBD]` | `[TBD]` | |
| **Phase B (Failover)** | `Access-1 Po1 shutdown` | `[TBD]` | `[TBD]` | |
| **Phase B (Failback)** | `Access-1 Po1 no shutdown` | `[TBD]` | `[TBD]` | |

- **Captured `show` Outputs / Syslog Notes:** `[Paste key log lines or link to separate postmortem file]`
