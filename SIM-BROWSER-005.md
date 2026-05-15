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

## SIM-BROWSER-005 — Browser — Screen Capture of Sensitive SaaS Page

> **Plane:** `BROWSER` · **Status:** `draft` · **Version:** 1.0 · **Source:** [`scenarios/browser/sim-browser-005-screen-capture.yml`](https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/browser/sim-browser-005-screen-capture.yml)

### Identity & alignment

| | |
|---|---|
| **Use case** | `UCS-BROWSER-05` — Browser Screen-Capture Policy Enforcement |
| **Test case** | `TC-BROWSER-05` — Programmatic Screenshot of Sanctioned SaaS Detail Page |
| **MITRE tactic** | `TA0009` — Collection |
| **MITRE technique** | `T1113` — Screen Capture |
| **Additional techniques** | — |
| **Detection types** | Analytics, BIOC |
| **Threat report** | Unit42 - Insider Screen-Capture Tradecraft 2026 · [link](https://unit42.paloaltonetworks.com/) |
| **Execution identities** | `container-runtime` |
| **Push supported** | ✅ |
| **Pull supported** | ✅ |
| **External tools** | [`cortex-browser-attacker`](https://github.com/hankthebldr/cortex-pov-engine) |
| **Tags** | `browser`, `prisma-browser`, `screen-capture`, `collection` |

### Expected detections (5)

| Step | Plane | Type | Description |
|---|---|---|---|
| `step-01` | `BROWSER` | `Analytics` | Pre-flight: detail page rendered with sensitive class on body |
| `step-02` | `BROWSER` | `BIOC` | Prisma Browser — page.screenshot() called against an origin tagged sensitive — block + alert |
| `step-02` | `BROWSER` | `Analytics` | Prisma Browser — screen-capture-attempt counter increments under sensitive-content policy |
| `step-03` | `BROWSER` | `Analytics` | Prisma Browser — repeat screen-capture from same user counts toward elevated risk score |
| `step-03` | `ANALYTICS` | `Analytics` | XSIAM — user risk score elevated, conditional-access policy triggered downstream |

### Run it

```bash
# Pull mode — Go beacon agent polls SimCore for this scenario
./bin/cortexsim-agent --server http://localhost:8888 --scenario SIM-BROWSER-005

# Push mode — generate a self-contained bundle
curl -X POST http://localhost:8888/api/runs \
  -H "Content-Type: application/json" \
  -d '{"scenario_id":"SIM-BROWSER-005","mode":"push"}'
# then download the generated bundle and execute on the target
```

### Related

- Plane overview: [[Plane-BROWSER]]
- ATT&CK coverage: [[ATT-CK-Coverage]]
- Validation workflow: [[Validation-Workflow]]

---

<sub>Author: scenario YAML <code>last_updated</code> field. To modify this page, edit <a href="https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/browser/sim-browser-005-screen-capture.yml"><code>scenarios/browser/sim-browser-005-screen-capture.yml</code></a> and resync the wiki.</sub>
