# End-to-End SOC Investigation
*Fileless PowerShell Intrusion - Detection, Analysis & MITRE ATT&CK Mapping*

## Overview

A simulated intrusion was executed and investigated end-to-end in an isolated home lab, covering the full SOC analyst workflow: attack execution, log-based detection, MITRE ATT&CK mapping, and formal incident reporting.

The simulated attack used a **fileless PowerShell technique** to download and run a payload entirely in memory, conduct host/network reconnaissance, establish two independent persistence mechanisms, and exfiltrate data over a raw TCP connection - all within a **96-second window**. The intrusion was investigated retrospectively using Sysmon telemetry ingested into Splunk, with every stage reconstructed from raw log evidence and mapped to specific MITRE ATT&CK techniques.

📄 **[Full Incident Report (PDF)](./End-to-End%20SOC%20Investigation%20Write-up.pdf)**

## Key Highlights

- **13 MITRE ATT&CK techniques** identified and evidenced across 4 tactics (Execution, Discovery, Persistence, Exfiltration)
- **Full attack chain reconstructed** entirely from Sysmon logs - no direct access to the victim machine used during investigation
- **Attribution via process correlation** identified a process Sysmon failed to label (`<unknown process>`) by cross-referencing its ProcessId against other events in the timeline
- **Hybrid detection analysis** honestly frames the investigation as retrospective (given Splunk Free tier's lack of alerting), while identifying which specific indicators would trigger near-immediate detection with proper correlation rules in place
- **96-second dwell time** measured end-to-end, from initial execution to data exfiltration

## Lab Environment

| Component | Details |
|---|---|
| Attacker machine | Kali Linux (VirtualBox VM) |
| Victim machine | Windows 10, Build 19045 (VirtualBox VM) |
| Network | Isolated VirtualBox NAT Network - no external exposure |
| SIEM | Splunk (Free tier) |
| Log shipping | Splunk Universal Forwarder |
| Endpoint telemetry | Sysmon (SwiftOnSecurity configuration) |

## Attack Stages

| Stage | MITRE ATT&CK | Description |
|---|---|---|
| 1. Download & Execution | T1059.001, T1105, T1620 | In-memory PowerShell download cradle - no disk artifact |
| 2. Reconnaissance | T1033, T1069, T1082, T1087.001, T1016, T1016.001, T1049, T1057 | 10 discovery commands, full host/network profile in under 7 seconds |
| 3. Persistence | T1547.001, T1053.005 | Redundant registry Run key + scheduled task, disguised as Windows Update |
| 4. Exfiltration | T1048.003 | Recon data sent as plaintext over raw TCP to attacker listener |

## Repository Contents

```
├── End-to-End SOC Investigation Write-up.pdf          # Full 11-section incident report
├── Appendix_File_A_stolen_data.txt                    # Full exfiltrated data as received by attacker
├── Appendix_File_B_raw_sysmon_logs.txt                # Full raw Sysmon events for all 5 stages
└── screenshots/                                       # Evidence referenced in the report (Fig. 1–11)
```

## Skills Demonstrated

Log analysis (Splunk SPL) · Sysmon telemetry interpretation · MITRE ATT&CK mapping · Incident timeline reconstruction · Root cause analysis · Detection engineering thinking · Technical report writing

---

*Part of a SOC analyst portfolio. See also: [SIEM Detection Engineering with Rule Tuning](https://github.com/kushwanthrn/SIEM-Detection-Engineering-Rule-Tuning) · [Network Threat Detection (Wireshark)](https://github.com/kushwanthrn/Network-Threat-Detection-Wireshark)*
