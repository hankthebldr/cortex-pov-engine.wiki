<h1 align="center">CortexSim</h1>

<p align="center">
  <strong>Detection simulation engine for Palo Alto Networks Cortex</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/scenarios-39-1a1a2e?style=flat&labelColor=1a1a2e&color=00C0E8" alt="Scenarios">
  <img src="https://img.shields.io/badge/planes-8-1a1a2e?style=flat&labelColor=1a1a2e&color=00C0E8" alt="Planes">
  <img src="https://img.shields.io/badge/expected_detections-260-1a1a2e?style=flat&labelColor=1a1a2e&color=00E87B" alt="Detections">
  <img src="https://img.shields.io/badge/MITRE_techniques-55-1a1a2e?style=flat&labelColor=1a1a2e&color=00E87B" alt="MITRE techniques">
  <img src="https://img.shields.io/badge/ATT%26CK_tactics-12%2F14-1a1a2e?style=flat&labelColor=1a1a2e&color=FA582D" alt="Tactics">
</p>

<p align="center"><em>Cross-plane scenarios that exercise the XSIAM correlation engine.</em></p>

---

## ANALYTICS — Multi-plane Correlation (XSIAM Stitching)

ANALYTICS scenarios are multi-plane chains designed to validate XSIAM stitching across firewall + endpoint + identity signal. They are the hardest scenarios to detect correctly — each plane sees fragments; only the correlation engine sees the whole story. A correctly tuned XSIAM should raise ONE incident with N evidences, not N alerts.

### Plane facts

| | |
|---|---|
| **Detection engine** | XSIAM Correlation Engine |
| **Scenarios** | 4 |
| **Total expected detections** | 43 |
| **Unique MITRE techniques** | 16 |
| **Detection-type mix** | Analytics: 24, BIOC: 16, IOC: 3 |
| **Tactics covered** | Credential Access (2), Command and Control (1), Exfiltration (1) |

### Scenario index

| ID | Name | Status | Tactic | Primary technique | Detections | Page |
|---|---|---|---|---|---:|---|
| `SIM-MP-001` | C2 Beacon Callback — NGFW + XDR Stitch Validation | active | Command and Control | `T1071.001` Application Layer Protocol: Web Protocols | 10 | [[SIM-MP-001]] |
| `SIM-MP-002` | Kerberoast + Pass-the-Hash Lateral Movement — ITDR + EDR + NDR Stitch | active | Credential Access | `T1558.003` Steal or Forge Kerberos Tickets: Kerberoasting | 11 | [[SIM-MP-002]] |
| `SIM-MP-003` | Staged Data Exfiltration via DNS Tunneling — XDR + NGFW Stitch | active | Exfiltration | `T1048.003` Exfiltration Over Alternative Protocol: Exfiltration Over Unencrypted Non-C2 Protocol | 10 | [[SIM-MP-003]] |
| `SIM-MP-004` | APT29 Cloud Credential Theft → Lateral → Exfil | active | Credential Access | `T1552.001` Unsecured Credentials: Credentials In Files | 12 | [[SIM-MP-004]] |

### MITRE technique coverage in this plane

| Technique | Name |
|---|---|
| `T1003.006` | OS Credential Dumping: DCSync |
| `T1005` | Data from Local System |
| `T1021.002` | Remote Services: SMB/Windows Admin Shares |
| `T1048.003` | Exfiltration Over Alternative Protocol: Exfiltration Over Unencrypted Non-C2 Protocol |
| `T1059.004` | Command and Scripting Interpreter: Unix Shell |
| `T1071.001` | Application Layer Protocol: Web Protocols |
| `T1074.001` | Data Staged: Local Data Staging |
| `T1078.004` | Valid Accounts: Cloud Accounts |
| `T1105` | Ingress Tool Transfer |
| `T1530` | Data from Cloud Storage |
| `T1537` | Transfer Data to Cloud Account |
| `T1550.002` | Use Alternate Authentication Material: Pass the Hash |
| `T1552.001` | Unsecured Credentials: Credentials In Files |
| `T1558.003` | Steal or Forge Kerberos Tickets: Kerberoasting |
| `T1572` | Protocol Tunneling |
| `T1580` | Cloud Infrastructure Discovery |

---

<sub>Source files: <a href="https://github.com/hankthebldr/cortex-pov-engine/tree/main/scenarios/analytics"><code>scenarios/analytics/</code></a></sub>
