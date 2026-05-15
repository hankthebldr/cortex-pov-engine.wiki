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

## SIM-AIACC-003 — AI Access — High-Volume Gemini Prompt Burst from Single User

> **Plane:** `AI_ACCESS` · **Status:** `active` · **Version:** 1.0 · **Source:** [`scenarios/ai_access/sim-aiacc-003-high-volume-gemini.yml`](https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/ai_access/sim-aiacc-003-high-volume-gemini.yml)

### Identity & alignment

| | |
|---|---|
| **Use case** | `UCS-AIACC-03` — Anomalous AI Provider Usage Volume |
| **Test case** | `TC-AIACC-03` — Burst of Outbound Prompts to Google Gemini API |
| **MITRE tactic** | `TA0010` — Exfiltration |
| **MITRE technique** | `T1567` — Exfiltration Over Web Service |
| **Additional techniques** | — |
| **Detection types** | Analytics |
| **Threat report** | Unit42 - Generative AI Misuse Patterns · [link](https://unit42.paloaltonetworks.com/) |
| **Execution identities** | `container-runtime`, `root` |
| **Push supported** | ✅ |
| **Pull supported** | ✅ |
| **External tools** | [`curl`](https://curl.se/) |
| **Tags** | `ai-access`, `gemini`, `volume-anomaly`, `shadow-ai` |

### Expected detections (5)

| Step | Plane | Type | Description |
|---|---|---|---|
| `step-01` | `AI_ACCESS` | `Analytics` | Pre-flight: provider host resolvable from worker |
| `step-02` | `AI_ACCESS` | `Analytics` | AI Access — request rate per user exceeds rolling baseline (30 in 90s) |
| `step-02` | `NDR` | `Analytics` | NGFW EAL — sustained generative-AI session count from single src IP |
| `step-02` | `AI_ACCESS` | `Analytics` | AI Access — sanctioned-vs-unsanctioned-AI policy: Gemini classified as unsanctioned for this user |
| `step-03` | `AI_ACCESS` | `Analytics` | AI Access — single post-cooloff request below baseline, no detection |

### Run it

```bash
# Pull mode — Go beacon agent polls SimCore for this scenario
./bin/cortexsim-agent --server http://localhost:8888 --scenario SIM-AIACC-003

# Push mode — generate a self-contained bundle
curl -X POST http://localhost:8888/api/runs \
  -H "Content-Type: application/json" \
  -d '{"scenario_id":"SIM-AIACC-003","mode":"push"}'
# then download the generated bundle and execute on the target
```

### Related

- Plane overview: [[Plane-AI_ACCESS]]
- ATT&CK coverage: [[ATT-CK-Coverage]]
- Validation workflow: [[Validation-Workflow]]

---

<sub>Author: scenario YAML <code>last_updated</code> field. To modify this page, edit <a href="https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/ai_access/sim-aiacc-003-high-volume-gemini.yml"><code>scenarios/ai_access/sim-aiacc-003-high-volume-gemini.yml</code></a> and resync the wiki.</sub>
