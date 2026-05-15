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

<p align="center"><em>Network signal generation stitched across NGFW + endpoint + DNS.</em></p>

---

## NDR — Network Security & Firewall Analytics

NDR scenarios produce controlled, signature-recognisable network traffic — C2 beacons, DNS tunneling, bulk HTTPS exfil, cryptomining Stratum, SMB sweeps. They are designed to stitch with EDR signal on the same host, validating the NGFW → XDR correlation path. Driven by the `network_emit` and EAL plugins.

### Plane facts

| | |
|---|---|
| **Detection engine** | Cortex Network Security / NGFW Analytics |
| **Scenarios** | 5 |
| **Total expected detections** | 23 |
| **Unique MITRE techniques** | 10 |
| **Detection-type mix** | Analytics: 17, BIOC: 5, IOC: 1 |
| **Tactics covered** | Exfiltration (2), Command and Control (1), Impact (1), Discovery (1) |

### Scenario index

| ID | Name | Status | Tactic | Primary technique | Detections | Page |
|---|---|---|---|---|---:|---|
| `SIM-NDR-001` | NDR — C2 Beaconing EAL Validation | active | Command and Control | `T1071.001` Application Layer Protocol: Web Protocols | 5 | [[SIM-NDR-001]] |
| `SIM-NDR-002` | NDR — DNS Tunneling EAL Validation | active | Exfiltration | `T1048.003` Exfiltration Over Unencrypted Non-C2 Protocol | 6 | [[SIM-NDR-002]] |
| `SIM-NDR-003` | NDR — Cryptojacking Stratum App-ID Validation | active | Impact | `T1496` Resource Hijacking | 4 | [[SIM-NDR-003]] |
| `SIM-NDR-004` | NDR — SMB/RPC Lateral Sweep EAL Validation | active | Discovery | `T1046` Network Service Discovery | 4 | [[SIM-NDR-004]] |
| `SIM-NDR-005` | NDR — Bulk HTTPS Exfiltration EAL Validation | active | Exfiltration | `T1041` Exfiltration Over C2 Channel | 4 | [[SIM-NDR-005]] |

### MITRE technique coverage in this plane

| Technique | Name |
|---|---|
| `T1018` | Remote System Discovery |
| `T1021.002` | SMB/Windows Admin Shares |
| `T1041` | Exfiltration Over C2 Channel |
| `T1046` | Network Service Discovery |
| `T1048.003` | Exfiltration Over Unencrypted Non-C2 Protocol |
| `T1071.001` | Application Layer Protocol: Web Protocols |
| `T1496` | Resource Hijacking |
| `T1567` | Exfiltration Over Web Service |
| `T1568` | Dynamic Resolution |
| `T1572` | Protocol Tunneling |

---

<sub>Source files: <a href="https://github.com/hankthebldr/cortex-pov-engine/tree/main/scenarios/ndr"><code>scenarios/ndr/</code></a></sub>
