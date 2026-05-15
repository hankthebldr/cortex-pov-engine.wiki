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

## SIM-BROWSER-004 — Browser — Cross-Origin SaaS Copy-Paste DLP

> **Plane:** `BROWSER` · **Status:** `draft` · **Version:** 1.0 · **Source:** [`scenarios/browser/sim-browser-004-saas-cross-origin-dlp.yml`](https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/browser/sim-browser-004-saas-cross-origin-dlp.yml)

### Identity & alignment

| | |
|---|---|
| **Use case** | `UCS-BROWSER-04` — Cross-SaaS Data Movement Detection |
| **Test case** | `TC-BROWSER-04` — User Copies from Sanctioned CRM, Pastes Into Personal Webmail |
| **MITRE tactic** | `TA0010` — Exfiltration |
| **MITRE technique** | `T1567` — Exfiltration Over Web Service |
| **Additional techniques** | — |
| **Detection types** | Analytics, BIOC |
| **Threat report** | Unit42 - Insider Risk via Browser Exfil 2026 · [link](https://unit42.paloaltonetworks.com/) |
| **Execution identities** | `container-runtime` |
| **Push supported** | ✅ |
| **Pull supported** | ✅ |
| **External tools** | [`cortex-browser-attacker`](https://github.com/hankthebldr/cortex-pov-engine) |
| **Tags** | `browser`, `prisma-browser`, `dlp`, `cross-origin`, `exfiltration` |

### Expected detections (5)

| Step | Plane | Type | Description |
|---|---|---|---|
| `step-01` | `BROWSER` | `Analytics` | Pre-flight: managed user opens sanctioned CRM origin |
| `step-02` | `BROWSER` | `Analytics` | Prisma Browser — clipboard write captured with source-origin tag (sanctioned CRM) |
| `step-03` | `BROWSER` | `BIOC` | Prisma Browser — cross-origin paste from sanctioned CRM into personal webmail (DLP rule) |
| `step-03` | `BROWSER` | `Analytics` | Prisma Browser — clipboard origin tag mismatch with paste destination origin |
| `step-03` | `ANALYTICS` | `Analytics` | XSIAM stitching — copy + paste correlated by clipboard payload hash |

### Run it

```bash
# Pull mode — Go beacon agent polls SimCore for this scenario
./bin/cortexsim-agent --server http://localhost:8888 --scenario SIM-BROWSER-004

# Push mode — generate a self-contained bundle
curl -X POST http://localhost:8888/api/runs \
  -H "Content-Type: application/json" \
  -d '{"scenario_id":"SIM-BROWSER-004","mode":"push"}'
# then download the generated bundle and execute on the target
```

### Related

- Plane overview: [[Plane-BROWSER]]
- ATT&CK coverage: [[ATT-CK-Coverage]]
- Validation workflow: [[Validation-Workflow]]

---

<sub>Author: scenario YAML <code>last_updated</code> field. To modify this page, edit <a href="https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/browser/sim-browser-004-saas-cross-origin-dlp.yml"><code>scenarios/browser/sim-browser-004-saas-cross-origin-dlp.yml</code></a> and resync the wiki.</sub>
