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

<p align="center"><em>Managed-browser DLP, extension risk and phishing (Phase 6).</em></p>

---

## BROWSER — Prisma Browser

BROWSER scenarios drive real Chromium / Prisma Browser via Playwright. Each scenario is a YAML-declared action sequence (navigate, paste, copy, click, download, install_extension, screenshot). The `browser_attack_runner` EAL plugin shells out to `cortex-browser-attacker` and emits garak-shape JSONL so SOC tooling consumes the result stream the same way it consumes AIRS output.

### Plane facts

| | |
|---|---|
| **Detection engine** | Prisma Browser |
| **Scenarios** | 5 |
| **Total expected detections** | 24 |
| **Unique MITRE techniques** | 6 |
| **Detection-type mix** | Analytics: 19, BIOC: 5 |
| **Tactics covered** | Credential Access (1), Initial Access (1), Persistence (1), Exfiltration (1), Collection (1) |

### Scenario index

| ID | Name | Status | Tactic | Primary technique | Detections | Page |
|---|---|---|---|---|---:|---|
| `SIM-BROWSER-001` | Browser — Credential Paste into Untrusted Origin | draft | Credential Access | `T1552` Unsecured Credentials | 4 | [[SIM-BROWSER-001]] |
| `SIM-BROWSER-002` | Browser — Drive-by Download from Phishing Page | draft | Initial Access | `T1189` Drive-by Compromise | 5 | [[SIM-BROWSER-002]] |
| `SIM-BROWSER-003` | Browser — Sideloaded Risky Chrome Extension | draft | Persistence | `T1176` Browser Extensions | 5 | [[SIM-BROWSER-003]] |
| `SIM-BROWSER-004` | Browser — Cross-Origin SaaS Copy-Paste DLP | draft | Exfiltration | `T1567` Exfiltration Over Web Service | 5 | [[SIM-BROWSER-004]] |
| `SIM-BROWSER-005` | Browser — Screen Capture of Sensitive SaaS Page | draft | Collection | `T1113` Screen Capture | 5 | [[SIM-BROWSER-005]] |

### MITRE technique coverage in this plane

| Technique | Name |
|---|---|
| `T1113` | Screen Capture |
| `T1176` | Browser Extensions |
| `T1189` | Drive-by Compromise |
| `T1552` | Unsecured Credentials |
| `T1566` | Phishing |
| `T1567` | Exfiltration Over Web Service |

---

<sub>Source files: <a href="https://github.com/hankthebldr/cortex-pov-engine/tree/main/scenarios/browser"><code>scenarios/browser/</code></a></sub>
