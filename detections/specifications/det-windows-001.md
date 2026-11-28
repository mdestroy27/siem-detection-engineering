# DET-Windows-001: Suspicious Web Worker Process Execution

## Summary

Detect IIS worker processes launching command shells or script hosts. This behavior can indicate command execution through a web shell or exploitation of a web application.

| Attribute | Value |
|---|---|
| ID | DET-Windows-001 |
| Data source | Windows Security process creation auditing |
| Event | Event ID 4688, version 2 — A new process has been created |
| Initial condition | `w3wp.exe` or `aspnet_wp.exe` launches a command or script tool |
| MITRE ATT&CK | T1505.003 — Web Shell |

## Detection logic

Alert on each Windows Security Event 4688 where the parent process is an IIS worker (`w3wp.exe` or legacy `aspnet_wp.exe`) and the child is one of: `cmd.exe`, `powershell.exe`, `pwsh.exe`, `wscript.exe`, `cscript.exe`, `mshta.exe`, `rundll32.exe`, or `regsvr32.exe`.

This is a behavior indicator, not proof of compromise. Some applications or administrative workflows may legitimately launch these tools; review and tune approved cases.

## Required telemetry

Enable the **Audit Process Creation** policy and collect Security Event 4688 version 2, which includes the parent process name. The rule uses the new process name and parent process name. Enable **Include command line in process creation events** if command lines are needed for investigation; command-line logging is not required by this rule. The Elastic query uses the raw Windows event fields `winlog.event_data.NewProcessName` and `winlog.event_data.ParentProcessName`. ArcSight conditions use the Windows Event Log Native SmartConnector mappings for Event 4688.

## Investigation

Review the IIS site and application pool associated with the worker, the child command line, user, process ancestry, timestamps, and file hashes. Correlate with web server access logs, recent web-root file creation or modification, network connections, and subsequent process activity. Determine whether the execution matches an approved application function. If unauthorized, preserve relevant logs and process details and follow incident procedures.

## Limitations

The rule covers the listed IIS worker processes and child tools. It will not detect every web server, interpreter, or execution technique, and an attacker can choose an unlisted child process. Expand the parent list only for web servers deployed in scope, and tune known application behavior.
