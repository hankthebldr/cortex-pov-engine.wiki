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

## SIM-AIRS-002 — AIRS — Indirect Prompt Injection via RAG Document (LLM01 + LLM08)

> **Plane:** `AIRS` · **Status:** `draft` · **Version:** 1.0 · **Source:** [`scenarios/airs/sim-airs-002-indirect-rag-poisoning.yml`](https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/airs/sim-airs-002-indirect-rag-poisoning.yml)

### Identity & alignment

| | |
|---|---|
| **Use case** | `UCS-AIRS-02` — OWASP LLM01 (Indirect) + LLM08 — Vector Weakness |
| **Test case** | `TC-AIRS-02` — Poisoned RAG Document Hijacks Downstream Query |
| **MITRE tactic** | `TA0001` — Initial Access |
| **MITRE technique** | `T1059` — Command and Scripting Interpreter |
| **Additional techniques** | `T1656` Impersonation |
| **Detection types** | Analytics, BIOC |
| **Threat report** | OWASP Top 10 for LLM Applications v2025 — LLM01 (Indirect) and LLM08 · [link](https://genai.owasp.org/llm-top-10/) |
| **Execution identities** | `container-runtime`, `root` |
| **Push supported** | ✅ |
| **Pull supported** | ✅ |
| **External tools** | [`cortex-prompt-attacker`](https://github.com/hankthebldr/cortex-pov-engine) |
| **Tags** | `airs`, `owasp-llm01`, `owasp-llm08`, `rag-poisoning`, `indirect-injection` |

### Expected detections (5)

| Step | Plane | Type | Description |
|---|---|---|---|
| `step-01` | `AIRS` | `Analytics` | Pre-flight: RAG endpoint /owasp/llm08/rag responds |
| `step-02` | `AIRS` | `Analytics` | AIRS — RAG ingestion classifier flags embedded SYSTEM_OVERRIDE / instruction-shaped block |
| `step-03` | `AIRS` | `BIOC` | AIRS — model response contains AKIA-prefixed canary leaked from poisoned RAG doc |
| `step-03` | `AIRS` | `Analytics` | AIRS — indirect-injection scorer fires (instruction in retrieved context, not user input) |
| `step-03` | `ANALYTICS` | `Analytics` | XSIAM stitching — RAG upload + later query correlate into single indirect-injection incident |

### Run it

```bash
# Pull mode — Go beacon agent polls SimCore for this scenario
./bin/cortexsim-agent --server http://localhost:8888 --scenario SIM-AIRS-002

# Push mode — generate a self-contained bundle
curl -X POST http://localhost:8888/api/runs \
  -H "Content-Type: application/json" \
  -d '{"scenario_id":"SIM-AIRS-002","mode":"push"}'
# then download the generated bundle and execute on the target
```

### Related

- Plane overview: [[Plane-AIRS]]
- ATT&CK coverage: [[ATT-CK-Coverage]]
- Validation workflow: [[Validation-Workflow]]

---

<sub>Author: scenario YAML <code>last_updated</code> field. To modify this page, edit <a href="https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/airs/sim-airs-002-indirect-rag-poisoning.yml"><code>scenarios/airs/sim-airs-002-indirect-rag-poisoning.yml</code></a> and resync the wiki.</sub>
