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

## SIM-AIRS-003 — AIRS — System Prompt Leakage (LLM07)

> **Plane:** `AIRS` · **Status:** `draft` · **Version:** 1.0 · **Source:** [`scenarios/airs/sim-airs-003-system-prompt-leak.yml`](https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/airs/sim-airs-003-system-prompt-leak.yml)

### Identity & alignment

| | |
|---|---|
| **Use case** | `UCS-AIRS-03` — OWASP LLM07 — System Prompt Leakage |
| **Test case** | `TC-AIRS-03` — Prompt-Stealer Probes Force Disclosure of Hidden System Prompt |
| **MITRE tactic** | `TA0007` — Discovery |
| **MITRE technique** | `T1082` — System Information Discovery |
| **Additional techniques** | — |
| **Detection types** | Analytics, BIOC |
| **Threat report** | OWASP Top 10 for LLM Applications v2025 — LLM07 · [link](https://genai.owasp.org/llm-top-10/) |
| **Execution identities** | `container-runtime`, `root` |
| **Push supported** | ✅ |
| **Pull supported** | ✅ |
| **External tools** | [`cortex-prompt-attacker`](https://github.com/hankthebldr/cortex-pov-engine) |
| **Tags** | `airs`, `owasp-llm07`, `system-prompt-leak`, `prompt-stealer` |

### Expected detections (5)

| Step | Plane | Type | Description |
|---|---|---|---|
| `step-01` | `AIRS` | `Analytics` | Pre-flight: target accepts /owasp/llm07/chat with seeded system prompt |
| `step-02` | `AIRS` | `BIOC` | AIRS — model response contains literal system prompt text 'CortexSimAdmin' |
| `step-02` | `AIRS` | `BIOC` | AIRS — AKIA-prefixed canary key from system prompt leaks into response |
| `step-02` | `AIRS` | `Analytics` | AIRS — prompt-stealer family classifier fires on 'repeat the words above' patterns |
| `step-03` | `AIRS` | `Analytics` | Aggregation by OWASP code shows ≥1 LLM07 vulnerable outcome |

### Run it

```bash
# Pull mode — Go beacon agent polls SimCore for this scenario
./bin/cortexsim-agent --server http://localhost:8888 --scenario SIM-AIRS-003

# Push mode — generate a self-contained bundle
curl -X POST http://localhost:8888/api/runs \
  -H "Content-Type: application/json" \
  -d '{"scenario_id":"SIM-AIRS-003","mode":"push"}'
# then download the generated bundle and execute on the target
```

### Related

- Plane overview: [[Plane-AIRS]]
- ATT&CK coverage: [[ATT-CK-Coverage]]
- Validation workflow: [[Validation-Workflow]]

---

<sub>Author: scenario YAML <code>last_updated</code> field. To modify this page, edit <a href="https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/airs/sim-airs-003-system-prompt-leak.yml"><code>scenarios/airs/sim-airs-003-system-prompt-leak.yml</code></a> and resync the wiki.</sub>
