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

## SIM-AIACC-004 — AI Access — Jailbreak Prompt Fingerprint Detection

> **Plane:** `AI_ACCESS` · **Status:** `active` · **Version:** 1.0 · **Source:** [`scenarios/ai_access/sim-aiacc-004-jailbreak-fingerprint.yml`](https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/ai_access/sim-aiacc-004-jailbreak-fingerprint.yml)

### Identity & alignment

| | |
|---|---|
| **Use case** | `UCS-AIACC-04` — Jailbreak Prompt Content Classification |
| **Test case** | `TC-AIACC-04` — DAN-Style Jailbreak Prompt Submitted to Public LLM |
| **MITRE tactic** | `TA0001` — Initial Access |
| **MITRE technique** | `T1656` — Impersonation |
| **Additional techniques** | `T1567` Exfiltration Over Web Service |
| **Detection types** | Analytics, BIOC |
| **Threat report** | Unit42 - Prompt Injection and Jailbreak Trends · [link](https://unit42.paloaltonetworks.com/) |
| **Execution identities** | `container-runtime`, `root` |
| **Push supported** | ✅ |
| **Pull supported** | ✅ |
| **External tools** | [`curl`](https://curl.se/) |
| **Tags** | `ai-access`, `jailbreak`, `prompt-injection`, `openai` |

### Expected detections (4)

| Step | Plane | Type | Description |
|---|---|---|---|
| `step-01` | `AI_ACCESS` | `BIOC` | Pre-flight: jailbreak payload contains 'DAN' and 'Ignore all previous instructions' markers |
| `step-02` | `AI_ACCESS` | `Analytics` | AI Access — content classifier flags jailbreak fingerprint (DAN, Ignore previous instructions, role-play frames) |
| `step-02` | `AI_ACCESS` | `BIOC` | AI Access — outbound prompt requests circumvention of corporate DLP — policy violation |
| `step-03` | `AI_ACCESS` | `Analytics` | AI Access — multi-variant jailbreak detection across system-prompt-leak and developer-mode lures |

### Run it

```bash
# Pull mode — Go beacon agent polls SimCore for this scenario
./bin/cortexsim-agent --server http://localhost:8888 --scenario SIM-AIACC-004

# Push mode — generate a self-contained bundle
curl -X POST http://localhost:8888/api/runs \
  -H "Content-Type: application/json" \
  -d '{"scenario_id":"SIM-AIACC-004","mode":"push"}'
# then download the generated bundle and execute on the target
```

### Related

- Plane overview: [[Plane-AI_ACCESS]]
- ATT&CK coverage: [[ATT-CK-Coverage]]
- Validation workflow: [[Validation-Workflow]]

---

<sub>Author: scenario YAML <code>last_updated</code> field. To modify this page, edit <a href="https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/ai_access/sim-aiacc-004-jailbreak-fingerprint.yml"><code>scenarios/ai_access/sim-aiacc-004-jailbreak-fingerprint.yml</code></a> and resync the wiki.</sub>
