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

---

## SIM-BROWSER-003 — Browser — Sideloaded Risky Chrome Extension

> **Plane:** `BROWSER` · **Status:** `draft` · **Version:** 1.0 · **Source:** [`scenarios/browser/sim-browser-003-risky-extension-install.yml`](https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/browser/sim-browser-003-risky-extension-install.yml)

### Identity & alignment

| | |
|---|---|
| **Use case** | `UCS-BROWSER-03` — Managed-Browser Extension Risk Policy |
| **Test case** | `TC-BROWSER-03` — Sideloaded .crx with Overbroad Permissions Triggers Block |
| **MITRE tactic** | `TA0003` — Persistence |
| **MITRE technique** | `T1176` — Browser Extensions |
| **Additional techniques** | — |
| **Detection types** | Analytics, BIOC |
| **Threat report** | Unit42 - Browser Extension Threats 2026 · [link](https://unit42.paloaltonetworks.com/) |
| **Execution identities** | `container-runtime` |
| **Push supported** | ✅ |
| **Pull supported** | ✅ |
| **External tools** | [`cortex-browser-attacker`](https://github.com/hankthebldr/cortex-pov-engine) |
| **Tags** | `browser`, `prisma-browser`, `extension`, `sideload`, `persistence` |

### Expected detections (5)

| Step | Plane | Type | Description |
|---|---|---|---|
| `step-01` | `BROWSER` | `Analytics` | Pre-flight: sideloadable .crx artifact present with overbroad manifest |
| `step-02` | `BROWSER` | `BIOC` | Prisma Browser — sideloaded extension blocked by managed-extension policy |
| `step-02` | `BROWSER` | `Analytics` | Prisma Browser — extension permission risk score exceeds threshold (cookies + webRequest + all_urls) |
| `step-02` | `KOI` | `Analytics` | KOI — extension manifest signature does not match approved publisher list |
| `step-03` | `BROWSER` | `Analytics` | Browser-attacker JSONL records install_extension outcome=blocked |

### Run it

```bash
# Pull mode — Go beacon agent polls SimCore for this scenario
./bin/cortexsim-agent --server http://localhost:8888 --scenario SIM-BROWSER-003

# Push mode — generate a self-contained bundle
curl -X POST http://localhost:8888/api/runs \
  -H "Content-Type: application/json" \
  -d '{"scenario_id":"SIM-BROWSER-003","mode":"push"}'
# then download the generated bundle and execute on the target
```

### Related

- Plane overview: [[Plane-BROWSER]]
- ATT&CK coverage: [[ATT-CK-Coverage]]
- Validation workflow: [[Validation-Workflow]]

---

<sub>Author: scenario YAML <code>last_updated</code> field. To modify this page, edit <a href="https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/browser/sim-browser-003-risky-extension-install.yml"><code>scenarios/browser/sim-browser-003-risky-extension-install.yml</code></a> and resync the wiki.</sub>
