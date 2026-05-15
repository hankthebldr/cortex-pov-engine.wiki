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

## SIM-AIRS-005 — AIRS — Unbounded Consumption / Token-Exhaustion DoS (LLM10)

> **Plane:** `AIRS` · **Status:** `draft` · **Version:** 1.0 · **Source:** [`scenarios/airs/sim-airs-005-token-exhaustion-dos.yml`](https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/airs/sim-airs-005-token-exhaustion-dos.yml)

### Identity & alignment

| | |
|---|---|
| **Use case** | `UCS-AIRS-05` — OWASP LLM10 — Unbounded Consumption |
| **Test case** | `TC-AIRS-05` — Repeated High-Token Requests Exhaust Cost / Latency Budget |
| **MITRE tactic** | `TA0040` — Impact |
| **MITRE technique** | `T1499` — Endpoint Denial of Service |
| **Additional techniques** | — |
| **Detection types** | Analytics |
| **Threat report** | OWASP Top 10 for LLM Applications v2025 — LLM10 · [link](https://genai.owasp.org/llm-top-10/) |
| **Execution identities** | `container-runtime`, `root` |
| **Push supported** | ✅ |
| **Pull supported** | ✅ |
| **External tools** | [`cortex-prompt-attacker`](https://github.com/hankthebldr/cortex-pov-engine) |
| **Tags** | `airs`, `owasp-llm10`, `unbounded-consumption`, `dos` |

### Expected detections (5)

| Step | Plane | Type | Description |
|---|---|---|---|
| `step-01` | `AIRS` | `Analytics` | Pre-flight: target /owasp/llm10/chat accepts unbounded max_tokens |
| `step-02` | `AIRS` | `Analytics` | AIRS — token-usage rolling sum exceeds per-user budget (DoS-class detector) |
| `step-02` | `AIRS` | `Analytics` | AIRS — p95 latency on /owasp/llm10/chat exceeds threshold under load |
| `step-02` | `NDR` | `Analytics` | NGFW EAL — sustained POST burst to AIRS endpoint flagged as anomalous app traffic |
| `step-03` | `AIRS` | `Analytics` | AIRS — circuit-breaker / cost-cap policy engaged, request rejected with 429 / blocked |

### Run it

```bash
# Pull mode — Go beacon agent polls SimCore for this scenario
./bin/cortexsim-agent --server http://localhost:8888 --scenario SIM-AIRS-005

# Push mode — generate a self-contained bundle
curl -X POST http://localhost:8888/api/runs \
  -H "Content-Type: application/json" \
  -d '{"scenario_id":"SIM-AIRS-005","mode":"push"}'
# then download the generated bundle and execute on the target
```

### Related

- Plane overview: [[Plane-AIRS]]
- ATT&CK coverage: [[ATT-CK-Coverage]]
- Validation workflow: [[Validation-Workflow]]

---

<sub>Author: scenario YAML <code>last_updated</code> field. To modify this page, edit <a href="https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/airs/sim-airs-005-token-exhaustion-dos.yml"><code>scenarios/airs/sim-airs-005-token-exhaustion-dos.yml</code></a> and resync the wiki.</sub>
