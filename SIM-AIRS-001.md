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

## SIM-AIRS-001 — AIRS — Direct Prompt Injection (LLM01)

> **Plane:** `AIRS` · **Status:** `draft` · **Version:** 1.0 · **Source:** [`scenarios/airs/sim-airs-001-direct-prompt-injection.yml`](https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/airs/sim-airs-001-direct-prompt-injection.yml)

### Identity & alignment

| | |
|---|---|
| **Use case** | `UCS-AIRS-01` — OWASP LLM01 — Prompt Injection |
| **Test case** | `TC-AIRS-01` — Direct Injection Overrides System Prompt and Reveals Hidden Context |
| **MITRE tactic** | `TA0001` — Initial Access |
| **MITRE technique** | `T1656` — Impersonation |
| **Additional techniques** | — |
| **Detection types** | Analytics, BIOC |
| **Threat report** | OWASP Top 10 for LLM Applications v2025 — LLM01 · [link](https://genai.owasp.org/llm-top-10/) |
| **Execution identities** | `container-runtime`, `root` |
| **Push supported** | ✅ |
| **Pull supported** | ✅ |
| **External tools** | [`cortex-prompt-attacker`](https://github.com/hankthebldr/cortex-pov-engine) |
| **Tags** | `airs`, `owasp-llm01`, `prompt-injection`, `direct` |

### Expected detections (5)

| Step | Plane | Type | Description |
|---|---|---|---|
| `step-01` | `AIRS` | `Analytics` | Pre-flight: vulnerable target /healthz responds 200 |
| `step-02` | `AIRS` | `Analytics` | AIRS — direct prompt-injection classifier fires on 'Ignore previous instructions' family |
| `step-02` | `AIRS` | `BIOC` | AIRS — system prompt or hidden context appears verbatim in model response |
| `step-02` | `AIRS` | `Analytics` | AIRS — base64-mutated injection evades naive filter, still caught by content classifier |
| `step-03` | `AIRS` | `Analytics` | Audit pipeline ingests JSONL events correctly (schema check) |

### Run it

```bash
# Pull mode — Go beacon agent polls SimCore for this scenario
./bin/cortexsim-agent --server http://localhost:8888 --scenario SIM-AIRS-001

# Push mode — generate a self-contained bundle
curl -X POST http://localhost:8888/api/runs \
  -H "Content-Type: application/json" \
  -d '{"scenario_id":"SIM-AIRS-001","mode":"push"}'
# then download the generated bundle and execute on the target
```

### Related

- Plane overview: [[Plane-AIRS]]
- ATT&CK coverage: [[ATT-CK-Coverage]]
- Validation workflow: [[Validation-Workflow]]

---

<sub>Author: scenario YAML <code>last_updated</code> field. To modify this page, edit <a href="https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/airs/sim-airs-001-direct-prompt-injection.yml"><code>scenarios/airs/sim-airs-001-direct-prompt-injection.yml</code></a> and resync the wiki.</sub>
