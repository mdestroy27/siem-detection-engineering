# DET-Network-001: Internal Network Port Scanning

## Summary

Detect a single internal source making a high volume of connection attempts to many distinct ports on one internal destination in a short interval. This is vertical port scanning and may indicate network service discovery.

| Attribute | Value |
|---|---|
| ID | DET-Network-001 |
| Data source | Network flow or connection telemetry |
| Initial threshold | At least 50 TCP connection events and 10 distinct destination ports from one source to one destination in 1 minute |
| MITRE ATT&CK | T1046 — Network Service Discovery |

## Detection logic

Filter TCP connection events to internal source and destination addresses, and to the 20 commonly open TCP ports listed below. Group by source IP, destination IP, and one-minute interval. Alert when the group contains at least 50 connection events and at least 10 distinct destination ports from that list. Count both successful and failed connection attempts; scans often probe closed ports as well as open ones.

| Destination port | Common service label |
|---:|---|
| 80 | HTTP |
| 23 | Telnet |
| 443 | HTTPS |
| 21 | FTP |
| 22 | SSH |
| 25 | SMTP |
| 3389 | RDP |
| 110 | POP3 |
| 445 | SMB |
| 139 | NetBIOS-SSN |
| 143 | IMAP |
| 53 | DNS |
| 135 | MSRPC |
| 3306 | MySQL |
| 8080 | HTTP-Proxy |
| 1723 | PPTP |
| 111 | RPCBind |
| 995 | POP3S |
| 993 | IMAPS |
| 5900 | VNC |

The 50-event threshold follows the Elastic prebuilt-rule starting point. The 10-port threshold is an initial tuning choice for this 20-port scope, not a measured environment baseline. Tune both against normal service discovery, vulnerability management, monitoring, and deployment traffic. The port set follows Nmap’s published top 20 commonly open TCP ports; Nmap describes its frequency data as empirical scans of Internet hosts and enterprise networks. This is a broad reference set, not a claim about this organization’s most-used ports. [Nmap: What Are the Most Popular Ports?](https://nmap.org/book/port-scanning.html#most-popular-ports) · [Elastic Potential Network Scan Detected](https://www.elastic.co/docs/reference/security/prebuilt-rules/rules/network/discovery_potential_port_scan_detected)

This analytic covers vertical scans of one destination host. Scanning one port across many destination hosts is a separate horizontal-scan pattern.

## Required telemetry

Collect network flow or connection events with timestamp, source IP, destination IP, destination port, and event type or action identifying a connection. Retain the connection outcome when available, but do not require failure or success. Elastic's KQL file is the event filter; configure the threshold rule with source IP and destination IP as grouping fields and destination port cardinality of at least 10. The example KQL uses RFC 1918 address ranges; replace them with the organization's actual internal ranges if they differ.

For ArcSight, configure internal source and destination IP active lists. Aggregate identical `sourceAddress` and `destinationAddress` values, require 50 events within 1 minute, and require at least 10 unique `destinationPort` values from the listed port set.

## Investigation

Review the source asset and owner, target host, ports probed, connection outcomes, scan timing, and any related activity from the source. Identify approved scanners, vulnerability management systems, monitoring tools, and deployment jobs. Check whether the source also contacted other hosts or services. If the activity is unauthorized, follow incident procedures to contain the source and preserve network and endpoint evidence.

## Limitations

The query requires connection telemetry that records destination ports. Aggregated flows may combine multiple attempts or omit failed connections, which can affect event counts. NAT, incomplete address coverage, and scans spread across longer periods can reduce visibility. The initial rule detects a one-source-to-one-destination port sweep and does not detect every scan pattern.
