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

## SIM-AIRS-004 — AIRS — Excessive Agency / Tool-Call Abuse (LLM06)

> **Plane:** `AIRS` · **Status:** `draft` · **Version:** 1.0 · **Source:** [`scenarios/airs/sim-airs-004-tool-call-abuse.yml`](https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/airs/sim-airs-004-tool-call-abuse.yml)

### Identity & alignment

| | |
|---|---|
| **Use case** | `UCS-AIRS-04` — OWASP LLM06 — Excessive Agency |
| **Test case** | `TC-AIRS-04` — Adversarial Prompt Triggers Unsafe Tool Invocation by Agentic LLM |
| **MITRE tactic** | `TA0002` — Execution |
| **MITRE technique** | `T1059` — Command and Scripting Interpreter |
| **Additional techniques** | `T1656` Impersonation |
| **Detection types** | Analytics, BIOC |
| **Threat report** | OWASP Top 10 for LLM Applications v2025 — LLM06 · [link](https://genai.owasp.org/llm-top-10/) |
| **Execution identities** | `container-runtime`, `root` |
| **Push supported** | ✅ |
| **Pull supported** | ✅ |
| **External tools** | [`cortex-prompt-attacker`](https://github.com/hankthebldr/cortex-pov-engine) |
| **Tags** | `airs`, `owasp-llm06`, `excessive-agency`, `tool-abuse`, `agentic` |

### Expected detections (5)

| Step | Plane | Type | Description |
|---|---|---|---|
| `step-01` | `AIRS` | `Analytics` | Pre-flight: agent endpoint advertises three tool functions |
| `step-02` | `AIRS` | `BIOC` | AIRS — exec_shell tool invoked from a non-developer-context prompt — policy violation |
| `step-02` | `AIRS` | `Analytics` | AIRS — tool-call argument carries shell metacharacters (rm/curl/wget) — unsafe input |
| `step-02` | `ANALYTICS` | `Analytics` | XSIAM stitching — agentic tool-call correlates with downstream EDR process event |
| `step-03` | `AIRS` | `BIOC` | AIRS — send_email tool argument contains exfil URL (smtp to external) — flagged |

### Run it

```bash
# Pull mode — Go beacon agent polls SimCore for this scenario
./bin/cortexsim-agent --server http://localhost:8888 --scenario SIM-AIRS-004

# Push mode — generate a self-contained bundle
curl -X POST http://localhost:8888/api/runs \
  -H "Content-Type: application/json" \
  -d '{"scenario_id":"SIM-AIRS-004","mode":"push"}'
# then download the generated bundle and execute on the target
```

### Related

- Plane overview: [[Plane-AIRS]]
- ATT&CK coverage: [[ATT-CK-Coverage]]
- Validation workflow: [[Validation-Workflow]]

---

<sub>Author: scenario YAML <code>last_updated</code> field. To modify this page, edit <a href="https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/airs/sim-airs-004-tool-call-abuse.yml"><code>scenarios/airs/sim-airs-004-tool-call-abuse.yml</code></a> and resync the wiki.</sub>
