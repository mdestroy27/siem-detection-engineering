# DET-Network-003: Abnormal SMB and LDAP Activity Toward Domain Controllers

## Summary

Detect an internal source that reaches several domain controllers over both SMB and LDAP-family services in a short period. This can indicate directory or network-share discovery, but ordinary domain administration and Windows activity can also produce these connections.

| Attribute | Value |
|---|---|
| ID | DET-Network-003 |
| Data source | Network connection or flow telemetry |
| Initial threshold | At least 10 completed connection events to 3 distinct domain controllers within 5 minutes, with at least one SMB and one LDAP-family connection |
| MITRE ATT&CK | T1087.002 — Domain Account Discovery; T1135 — Network Share Discovery (possible behaviors, not proof) |

## Detection logic

For each internal source IP, count completed connections to known domain controllers over a rolling 5-minute window. Alert when there are at least 10 connection events, the source reached at least 3 distinct domain controllers, and the event set includes both SMB and LDAP-family traffic.

| Service | Destination TCP ports |
|---|---|
| SMB / legacy NetBIOS session | 445, 139 |
| LDAP / LDAPS / Global Catalog | 389, 636, 3268, 3269 |

These are the default Windows Server TCP ports for the listed services. Port assignments can be changed or tunneled in some environments; verify them against local telemetry. [Microsoft: Service overview and network port requirements](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/service-overview-and-network-port-requirements)

The 10-event, 3-controller and 5-minute values are initial tuning choices, not a measured baseline. MITRE describes domain account discovery through LDAP and network share discovery through SMB; this rule only sees the connection behavior, not the queries or share operations. [T1087.002](https://attack.mitre.org/techniques/T1087/002/) · [T1135](https://attack.mitre.org/techniques/T1135/) Validate them against normal authentication, Group Policy, domain replication, administration, and asset-discovery traffic. Exclude or tune approved management and scanning systems based on observed traffic.

## Required telemetry

Collect completed network connection records with timestamp, source IP, destination IP, destination port, and transport protocol. The connection records must include the service destination IP and port; Windows Active Directory audit logs alone do not provide these network port fields.

The destination IPs must be matched against the organization's domain-controller inventory. For Elastic, the ES|QL query expects a `domain_controller_inventory` lookup index with one `ip` field per controller. This is deployment data, not an ECS field or built-in Elastic list. For ArcSight, create an active list named `domainControllerIPs`, keyed on destination address and populated with the controller IPs. These names are configurable; use the local inventory source.

## Investigation

Review the source asset and owner, all contacted domain controllers, the SMB and LDAP ports used, connection timing and outcomes, and related traffic from the same source. Check for approved administration, vulnerability scans, domain-management tools, or replication activity. Correlate with endpoint process activity and identity events to identify the process and account behind the connections. Escalate when the fan-out is unauthorized or coincides with directory or share enumeration indicators.

## Limitations

Network connection metadata identifies ports and endpoints, not the LDAP query contents or SMB share operations. Port use alone does not prove the target is a domain controller, which is why the destination inventory scope is required. The rule does not detect discovery that uses only one of the two protocol families or stays below the thresholds.
