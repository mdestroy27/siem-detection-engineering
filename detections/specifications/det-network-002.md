# DET-Network-002: Abnormal VPN Data Transfer

## Summary

Detect a completed VPN session with an unusually large transfer in either direction. A large transfer can be legitimate; the alert is a review signal, not proof of data theft.

| Attribute | Value |
|---|---|
| ID | DET-Network-002 |
| Data source | VPN gateway session accounting or completed session summary events |
| Initial threshold | At least 1 GiB (1,073,741,824 bytes) in either direction during one completed session |
| MITRE ATT&CK | Potential mapping: T1048.001 — Exfiltration Over Symmetric Encrypted Non-C2 Protocol; transfer volume alone does not establish exfiltration |

## Detection logic

Alert on each completed VPN session summary where either direction transferred at least 1 GiB. Count the two directions separately: `source.bytes` or `destination.bytes` in Elastic, and `bytesIn` or `bytesOut` in ArcSight. The source and destination orientation must be consistent in the normalized session record.

The 1 GiB value is an initial tuning point, not an industry-wide baseline. Tune it using VPN session-volume history, user roles, business hours, approved bulk-transfer workflows, and the VPN service's normal usage. Do not infer maliciousness from volume alone.

## Required telemetry

Collect one completed-session summary per VPN session with the user, client and VPN endpoint addresses, event time, and byte totals for both directions. In Elastic, normalize the source as `observer.type: vpn`, categorize the record as `event.category: network` and `event.type: connection` plus `end`, and map directional byte totals to `source.bytes` and `destination.bytes`. ECS defines `network.bytes` as a two-direction total; this rule uses directional fields to apply the same per-direction threshold as ArcSight.

In ArcSight, scope the rule to completed VPN session-accounting events from the deployed gateway. The event class used for completed sessions is vendor-specific; do not assume a universal event ID. CEF `bytesIn` and `bytesOut` represent the two directions relative to the source-to-destination relationship. Confirm the gateway's event class and byte-field mapping before enabling the rule. [ArcSight CEF field reference](https://www.microfocus.com/documentation/arcsight/arcsight-smartconnectors-8.3/cef-implementation-standard/Content/CEF/Chapter%202%20ArcSight%20Extension.htm)

## Investigation

Review the VPN user, assigned client address, gateway, session start and end times, directional byte totals, and destination or internal resource context available from related network telemetry. Compare the transfer with the user's normal activity and role. Check for approved backups, software distribution, file synchronization, and other bulk-transfer jobs. Correlate with endpoint, identity, DNS, and network security events. Escalate only when surrounding evidence supports unauthorized activity.

## Limitations

The rule requires completed-session accounting with directional byte totals. Flow-level or periodic cumulative records can represent the same session multiple times and should be normalized or deduplicated before use. A fixed threshold can miss smaller transfers and may alert on legitimate large transfers. Volume alone does not identify the data transferred or prove exfiltration.
