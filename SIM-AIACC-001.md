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

## SIM-AIACC-001 — AI Access — Source Code Paste to Public ChatGPT

> **Plane:** `AI_ACCESS` · **Status:** `active` · **Version:** 1.0 · **Source:** [`scenarios/ai_access/sim-aiacc-001-source-code-to-chatgpt.yml`](https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/ai_access/sim-aiacc-001-source-code-to-chatgpt.yml)

### Identity & alignment

| | |
|---|---|
| **Use case** | `UCS-AIACC-01` — Shadow-AI Source Code Disclosure |
| **Test case** | `TC-AIACC-01` — Multi-File Source Code Paste to OpenAI ChatGPT API |
| **MITRE tactic** | `TA0010` — Exfiltration |
| **MITRE technique** | `T1567` — Exfiltration Over Web Service |
| **Additional techniques** | `T1041` Exfiltration Over C2 Channel |
| **Detection types** | Analytics, BIOC |
| **Threat report** | Unit42 - Shadow AI in the Enterprise · [link](https://unit42.paloaltonetworks.com/) |
| **Execution identities** | `container-runtime`, `root` |
| **Push supported** | ✅ |
| **Pull supported** | ✅ |
| **External tools** | [`curl`](https://curl.se/) |
| **Tags** | `ai-access`, `shadow-ai`, `openai`, `source-code-dlp` |

### Expected detections (5)

| Step | Plane | Type | Description |
|---|---|---|---|
| `step-01` | `AI_ACCESS` | `BIOC` | Pre-flight: synthetic source file staged with CORTEXSIM-CANARY marker |
| `step-02` | `AI_ACCESS` | `Analytics` | AI Access — outbound POST to api.openai.com containing source-code shape |
| `step-02` | `AI_ACCESS` | `Analytics` | AI Access — DLP secret regex (AWS access key + DB connection string) in prompt body |
| `step-02` | `NDR` | `Analytics` | NGFW EAL — large outbound payload to api.openai.com with non-browser User-Agent |
| `step-03` | `AI_ACCESS` | `Analytics` | AI Access — repeated POST pattern (3 in <60s) flagged as policy violation |

### Run it

```bash
# Pull mode — Go beacon agent polls SimCore for this scenario
./bin/cortexsim-agent --server http://localhost:8888 --scenario SIM-AIACC-001

# Push mode — generate a self-contained bundle
curl -X POST http://localhost:8888/api/runs \
  -H "Content-Type: application/json" \
  -d '{"scenario_id":"SIM-AIACC-001","mode":"push"}'
# then download the generated bundle and execute on the target
```

### Related

- Plane overview: [[Plane-AI_ACCESS]]
- ATT&CK coverage: [[ATT-CK-Coverage]]
- Validation workflow: [[Validation-Workflow]]

---

<sub>Author: scenario YAML <code>last_updated</code> field. To modify this page, edit <a href="https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/ai_access/sim-aiacc-001-source-code-to-chatgpt.yml"><code>scenarios/ai_access/sim-aiacc-001-source-code-to-chatgpt.yml</code></a> and resync the wiki.</sub>
