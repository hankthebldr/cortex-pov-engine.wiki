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

<p align="center"><em>Endpoint signal generation for Linux/macOS targets via the identity harness.</em></p>

---

## EDR — Cortex XDR Agent

EDR scenarios exercise the Cortex XDR endpoint agent's BIOC and analytics rules. Each scenario runs against a Linux target via the identity harness (`runuser`, `sudo -u`, `su -s`) so every command produces a realistic causality chain — the parent service account is preserved, the child process is the suspicious binary.

### Plane facts

| | |
|---|---|
| **Detection engine** | Cortex XDR Agent |
| **Scenarios** | 5 |
| **Total expected detections** | 47 |
| **Unique MITRE techniques** | 18 |
| **Detection-type mix** | Analytics: 24, BIOC: 22, IOC: 1 |
| **Tactics covered** | Credential Access (1), Command and Control (1), Persistence (1), Defense Evasion (1), Lateral Movement (1) |

### Scenario index

| ID | Name | Status | Tactic | Primary technique | Detections | Page |
|---|---|---|---|---|---:|---|
| `SIM-EDR-001` | Credential Dumping — /etc/shadow and Mimipenguin | active | Credential Access | `T1003.008` OS Credential Dumping: /etc/passwd and /etc/shadow | 10 | [[SIM-EDR-001]] |
| `SIM-EDR-002` | Reverse Shell — Multi-Method Callback | active | Command and Control | `T1059.004` Command and Scripting Interpreter: Unix Shell | 9 | [[SIM-EDR-002]] |
| `SIM-EDR-003` | Linux Persistence — Cron, Systemd, and Backdoor Users | active | Persistence | `T1053.003` Scheduled Task/Job: Cron | 10 | [[SIM-EDR-003]] |
| `SIM-EDR-004` | Defense Evasion — Log Tampering, Timestomping, and Process Hiding | active | Defense Evasion | `T1070.002` Indicator Removal: Clear Linux or Mac System Logs | 10 | [[SIM-EDR-004]] |
| `SIM-EDR-005` | Lateral Movement — SSH Abuse, Tunneling, and Internal Recon | active | Lateral Movement | `T1021.004` Remote Services: SSH | 8 | [[SIM-EDR-005]] |

### MITRE technique coverage in this plane

| Technique | Name |
|---|---|
| `T1003` | OS Credential Dumping |
| `T1003.008` | OS Credential Dumping: /etc/passwd and /etc/shadow |
| `T1018` | Remote System Discovery |
| `T1021.004` | Remote Services: SSH |
| `T1036.005` | Masquerading: Match Legitimate Name or Location |
| `T1046` | Network Service Discovery |
| `T1053.003` | Scheduled Task/Job: Cron |
| `T1059.004` | Command and Scripting Interpreter: Unix Shell |
| `T1059.006` | Command and Scripting Interpreter: Python |
| `T1070.002` | Indicator Removal: Clear Linux or Mac System Logs |
| `T1070.006` | Indicator Removal: Timestomp |
| `T1071.001` | Application Layer Protocol: Web Protocols |
| `T1098.004` | Account Manipulation: SSH Authorized Keys |
| `T1136.001` | Create Account: Local Account |
| `T1543.002` | Create or Modify System Process: Systemd Service |
| `T1552.001` | Unsecured Credentials: Credentials In Files |
| `T1562.001` | Impair Defenses: Disable or Modify Tools |
| `T1572` | Protocol Tunneling |

---

<sub>Source files: <a href="https://github.com/hankthebldr/cortex-pov-engine/tree/main/scenarios/edr"><code>scenarios/edr/</code></a></sub>
