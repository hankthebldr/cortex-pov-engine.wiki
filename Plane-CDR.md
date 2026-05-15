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

<p align="center"><em>Container, Kubernetes and serverless runtime validation.</em></p>

---

## CDR — Cortex Cloud / Prisma Cloud Compute

CDR scenarios target the Cortex Cloud runtime defender. They run inside containers, Kubernetes pods, and EKS clusters provisioned by the IaC generator's `cdr` module. Container-runtime identity, kube-system service accounts, and node-level escapes are all covered, with explicit chain steps that surface in Prisma's runtime model.

### Plane facts

| | |
|---|---|
| **Detection engine** | Cortex Cloud / Prisma Cloud Compute |
| **Scenarios** | 5 |
| **Total expected detections** | 45 |
| **Unique MITRE techniques** | 11 |
| **Detection-type mix** | Analytics: 24, BIOC: 21 |
| **Tactics covered** | Discovery (1), Impact (1), Privilege Escalation (1), Lateral Movement (1), Execution (1) |

### Scenario index

| ID | Name | Status | Tactic | Primary technique | Detections | Page |
|---|---|---|---|---|---:|---|
| `SIM-CDR-001` | Container Enumeration via DEEPCE | active | Discovery | `T1613` Container and Resource Discovery | 9 | [[SIM-CDR-001]] |
| `SIM-CDR-002` | Cryptominer Deployment — Unit 42 XMRig Variant | active | Impact | `T1496` Resource Hijacking | 8 | [[SIM-CDR-002]] |
| `SIM-CDR-003` | Container Escape via Privileged Mode | active | Privilege Escalation | `T1611` Escape to Host | 10 | [[SIM-CDR-003]] |
| `SIM-CDR-004` | Kubernetes Lateral Movement and Persistence | active | Lateral Movement | `T1021.001` Remote Services: SSH | 10 | [[SIM-CDR-004]] |
| `SIM-CDR-005` | WildFire Malware Trigger — Simulated Backdoor | active | Execution | `T1105` Ingress Tool Transfer | 8 | [[SIM-CDR-005]] |

### MITRE technique coverage in this plane

| Technique | Name |
|---|---|
| `T1021.001` | Remote Services: SSH |
| `T1053.005` | Scheduled Task/Job: Cron |
| `T1071.001` | Application Layer Protocol: Web Protocols |
| `T1082` | System Information Discovery |
| `T1105` | Ingress Tool Transfer |
| `T1486` | Data Encrypted for Impact |
| `T1496` | Resource Hijacking |
| `T1552.001` | Unsecured Credentials: Credentials In Files |
| `T1610` | Deploy Container |
| `T1611` | Escape to Host |
| `T1613` | Container and Resource Discovery |

---

<sub>Source files: <a href="https://github.com/hankthebldr/cortex-pov-engine/tree/main/scenarios/cdr"><code>scenarios/cdr/</code></a></sub>
