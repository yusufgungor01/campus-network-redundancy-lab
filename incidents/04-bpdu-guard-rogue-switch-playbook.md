# INC-004 Playbook: Rogue Switch Connection & BPDU Guard Incident

- **Status:** `Playbook Ready`
- **Target Devices:** `Access-1` (`Gi0/10`)
- **Target Protocols:** `Rapid PVST+`, `PortFast`, `BPDU Guard`

---

## Objective

Verify that connecting an unauthorized switch (or loopback cable) to an access port (`Access-1 Gi0/10`) triggers **`BPDU Guard`**, places the port into **`err-disabled`** state immediately, prevents STP topology disruption across the campus, and document the operator recovery workflow.

---

## 1. Pre-Test Baseline Verification (Cisco CLI)

```cisco
! On Access-1
show interfaces GigabitEthernet0/10 status
show spanning-tree interface GigabitEthernet0/10 detail
show errdisable recovery
```

---

## 2. Fault Injection Steps

1. Connect a second switch (sending STP BPDUs) directly to **`Access-1 Gi0/10`** (which is configured with `spanning-tree portfast` and `spanning-tree bpduguard enable`).
2. Inspect **`Access-1`** console/syslog and interface status:
   ```cisco
   show logging | last 20
   show interfaces status err-disabled
   show interfaces GigabitEthernet0/10
   ```
   Expected syslog pattern:
   `%SPANTREE-2-BLOCK_BPDUGUARD: Received BPDU on port Gi0/10 with BPDU Guard enabled. Disabling port.`
3. Verify the rest of `VLAN 10` on `Access-1` and `Dist-1` experienced zero outage.
4. **Incident Remediation (Manual Recovery):**
   - Disconnect the rogue switch from `Gi0/10`.
   - Bounce the interface to clear `err-disabled`:
     ```cisco
     configure terminal
     interface GigabitEthernet0/10
      shutdown
      no shutdown
     end
     ```
   - *(Optional Hardening Test):* Test `errdisable recovery cause bpduguard` and `errdisable recovery interval 300` so ports recover automatically only after the rogue device is removed.

---

## 3. Recorded Lab Results *(Fill in after execution)*

- **Port State After Rogue BPDU:** `[err-disabled?]`
- **Impact on Other `Access-1` Users:** `[Zero impact / Packet loss?]`
- **Syslog Captured:** `[Paste exact timestamped syslog line]`
- **Recovery Method Verified:** `[Manual shut/no shut vs errdisable recovery]`
