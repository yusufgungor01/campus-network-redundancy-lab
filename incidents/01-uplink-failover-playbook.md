# INC-001 Playbook: Uplink & LACP Member Failure

- **Status:** `Playbook Ready (Awaiting Lab Execution)`
- **Target Protocols:** `LACP (802.3ad)` + `RSTP (802.1w)`

## Objective

Verify that losing one physical link inside an LACP Port-Channel causes zero (or minimal) packet loss, and compare that behavior against losing the entire Port-Channel so `RSTP` must reconverge to the redundant uplink.

---

## Pre-Test Checklist

1. Confirm `NTP` is configured across switches (or note relative timestamps).
2. Verify baseline redundancy state:
   ```text
   show etherchannel summary
   show spanning-tree summary
   show spanning-tree vlan 10
   ```
3. Start a continuous ping from an access-layer host to the default gateway / core server.

## Test Execution Steps

### Phase A: Single LACP Member Link Failure
1. Shut down one member interface of the active `Port-Channel` (e.g., `interface Gi0/1` -> `shutdown`).
2. Record ping drops and verify the remaining member link stays `P` (bundled in port-channel).

### Phase B: Full Port-Channel Failure (RSTP Failover)
1. Shut down the entire `Port-Channel` interface (or all remaining member links).
2. Observe `RSTP` transitioning the alternate uplink from `Blocking/Alternate` to `Forwarding`.
3. Record total packet loss and convergence time.
4. Restore interfaces (`no shutdown`) and verify clean fallback.

---

## Recorded Results *(Fill in after running the lab)*

- **Lab Tool Used:** `[Packet Tracer / GNS3 / EVE-NG / Hardware]`
- **Phase A Packet Loss:** `[TBD]`
- **Phase B Packet Loss & Convergence Time:** `[TBD]`
- **Notes / Anomalies Observed:** `[TBD]`
