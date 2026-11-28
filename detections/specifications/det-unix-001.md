# DET-Unix-001: Suspicious Sudo Command Execution

## Summary

Detect commands from the SY08 suspicious sudo blacklist when observed in privileged Linux command-execution telemetry. The supplied ArcSight blacklist includes destructive permission or deletion commands, account and sudoers edits, kernel module changes, preload settings, persistence files, and compiler tools.

| Attribute | Value |
|---|---|
| ID | DET-Unix-001 |
| Data source | Linux Auditd process execution events |
| Initial condition | A command line or file-name field matches a blacklist indicator |
| MITRE ATT&CK | T1548.003 — Sudo and Sudo Caching |

## Detection logic

Alert when the command or file-name field contains a configured SY08 blacklist indicator. The indicators and matching style are listed in the ArcSight rule conditions and represented in the Elastic KQL. Preserve full command line, user, effective UID, parent process, terminal, host, and timestamp for investigation. A blacklist match is an indicator, not proof of malicious intent.

## Required telemetry

Collect Linux command-execution telemetry with the executable or file-name field, command line/arguments, user, effective UID, parent process, terminal, host, and timestamp. In Elastic, the query assumes the command line is normalized to `process.command_line`. The ArcSight conditions use the `File Name` field shown in the supplied SY08 filter.

## Investigation

Review the initiating user, effective UID, executable and arguments, parent process, terminal, host, and time. Confirm the user’s authorization and whether the command was expected. Inspect subsequent commands run in the same session and any changes to accounts, sudoers, services, or security settings. If unauthorized, follow incident procedures to contain the session and preserve audit records.

## Limitations

This rule only detects the configured indicators. Equivalent commands, quoting, spacing, or encoding differences may evade simple contains matching. Legitimate administration may match the blacklist; tune against approved workflows.
