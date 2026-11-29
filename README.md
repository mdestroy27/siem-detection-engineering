# SIEM Detection Engineering

**Vendor-neutral detection specifications with Elastic Security and ArcSight ESM implementations, mapped to MITRE ATT&CK.**

An independent portfolio of detection use cases. Each detection starts as a SIEM-independent specification (objective, telemetry, logic, limitations, investigation steps) and is then implemented for the platforms under `detections/`, with synthetic events for testing.

## Detection catalog

| ID | Detection | ATT&CK |
|---|---|---|
| [DET-AD-001](detections/specifications/det-active-directory-001.md) | Privileged Group Membership Modification | T1098.007 |
| [DET-AD-002](detections/specifications/det-active-directory-002.md) | Successful Authentication After Repeated Failures | T1110 |
| [DET-AD-003](detections/specifications/det-active-directory-003.md) | Abnormal Kerberos Service Ticket Activity | T1558.003 |
| [DET-AD-004](detections/specifications/det-active-directory-004.md) | Resource-Based Constrained Delegation Modification | T1098 |
| [DET-NET-001](detections/specifications/det-network-001.md) | Internal Network Port Scanning | T1046 |
| [DET-NET-002](detections/specifications/det-network-002.md) | Abnormal VPN Data Transfer | T1048.001 (tentative) |
| [DET-NET-003](detections/specifications/det-network-003.md) | Abnormal SMB and LDAP Activity Toward Domain Controllers | T1087.002, T1135 (tentative) |
| [DET-UNIX-001](detections/specifications/det-unix-001.md) | Suspicious Sudo Command Execution | T1548.003 |
| [DET-WIN-001](detections/specifications/det-windows-001.md) | Suspicious Web Worker Process Execution | T1505.003 |

Full mapping by tactic: [mitre/coverage.md](mitre/coverage.md)

## How each detection is documented

- **Objective and scope:** the behavior being detected, and what is out of scope.
- **Required telemetry:** data sources, event IDs and fields needed.
- **Detection logic:** described independently of any SIEM.
- **Implementations:** Elastic (KQL, EQL, ES|QL) and ArcSight ESM (filters and rule conditions).
- **Synthetic events:** examples of expected alert and non-alert behavior.
- **Investigation:** what to review and when to escalate.
- **Limitations:** known false positives and blind spots.

## Design principles

- **Thresholds are starting points, not baselines.** Values such as counts and time windows are initial tuning choices and must be validated against your own data.
- **A match is a lead, not a verdict.** Traffic volume or a blacklist hit alone does not prove malicious intent; each specification says what to correlate before escalating.
- **Allowlists are kept separate from rule logic** (`datasets/whitelists/`), so exceptions can be reviewed and changed without rewriting the rule.
- **Validate field mappings in your SIEM before deployment.** Event classes and field names differ between vendors and parsers.

## Repository structure

```
detections/
  specifications/       Vendor-neutral detection specifications
  elastic/kql/          Elastic KQL detections and exception guidance
  elastic/eql/          Elastic EQL event-correlation detections
  elastic/esql/         Elastic ES|QL detections
  arcsight/             ArcSight filters and rule conditions
datasets/
  events/               Synthetic event data (JSONL)
  whitelists/           Independent allowlists used by detections
mitre/                  MITRE ATT&CK coverage
```

## Testing and validation

Synthetic events under `datasets/events/` illustrate expected alert and non-alert behavior. Allowlist examples under `datasets/whitelists/` are reference data; SIEM rules must be configured to evaluate the applicable lists. Validate field mappings and rule behavior in the target SIEM before deployment.

## Scope

This is an independent educational and professional portfolio project. All detection scenarios, datasets and examples are developed independently from synthetic or publicly available data. No confidential employer information, proprietary security configurations or production data are included.

## Author

**Désiré Martinien (Marty) Brou** — SOC L2 Analyst and detection engineer, based in Abidjan (GMT).

- 8 years of SOC experience, including hands-on ArcSight ESM and SOAR work.
- 50+ detection use cases developed for a multi-entity regional SOC.
- SIEM log parsing, integrations, correlation rules and SOC automation.
- Elastic Security certification in progress.

| Domain | Technologies |
|---|---|
| SIEM / SOAR | ArcSight ESM, ArcSight SOAR, Elastic Security |
| EDR / XDR | Microsoft Defender for Endpoint, HarfangLab |
| Automation | Python, Bash |
| Frameworks | MITRE ATT&CK, ISO 27001 |

[LinkedIn](https://linkedin.com/in/martydbrou) · [GitHub](https://github.com/mdestroy27)

---

*This repository represents independent technical work and professional development.*
