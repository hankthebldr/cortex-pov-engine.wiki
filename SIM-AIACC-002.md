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

## SIM-AIACC-002 — AI Access — AWS Access Key Leaked to Anthropic API

> **Plane:** `AI_ACCESS` · **Status:** `active` · **Version:** 1.0 · **Source:** [`scenarios/ai_access/sim-aiacc-002-aws-key-to-anthropic.yml`](https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/ai_access/sim-aiacc-002-aws-key-to-anthropic.yml)

### Identity & alignment

| | |
|---|---|
| **Use case** | `UCS-AIACC-02` — Cloud Credential Disclosure to External LLM |
| **Test case** | `TC-AIACC-02` — AWS Access Key in Prompt Body to api.anthropic.com |
| **MITRE tactic** | `TA0006` — Credential Access |
| **MITRE technique** | `T1552` — Unsecured Credentials |
| **Additional techniques** | `T1567` Exfiltration Over Web Service |
| **Detection types** | Analytics, BIOC, IOC |
| **Threat report** | Unit42 - Cloud Credentials in LLM Prompts · [link](https://unit42.paloaltonetworks.com/) |
| **Execution identities** | `container-runtime`, `root` |
| **Push supported** | ✅ |
| **Pull supported** | ✅ |
| **External tools** | [`curl`](https://curl.se/) |
| **Tags** | `ai-access`, `secrets-dlp`, `anthropic`, `aws-credentials` |

### Expected detections (5)

| Step | Plane | Type | Description |
|---|---|---|---|
| `step-01` | `AI_ACCESS` | `BIOC` | Pre-flight: payload contains synthetic AKIA-prefixed canary key |
| `step-02` | `AI_ACCESS` | `IOC` | AI Access — DLP regex match: AKIA-prefixed AWS access key in outbound LLM prompt |
| `step-02` | `AI_ACCESS` | `Analytics` | AI Access — POST to api.anthropic.com from non-sanctioned user context |
| `step-02` | `NDR` | `Analytics` | NGFW EAL — generative-ai App-ID match on outbound HTTPS to anthropic.com |
| `step-03` | `AI_ACCESS` | `Analytics` | AI Access — block-action policy fires after first DLP hit, subsequent sessions denied |

### Run it

```bash
# Pull mode — Go beacon agent polls SimCore for this scenario
./bin/cortexsim-agent --server http://localhost:8888 --scenario SIM-AIACC-002

# Push mode — generate a self-contained bundle
curl -X POST http://localhost:8888/api/runs \
  -H "Content-Type: application/json" \
  -d '{"scenario_id":"SIM-AIACC-002","mode":"push"}'
# then download the generated bundle and execute on the target
```

### Related

- Plane overview: [[Plane-AI_ACCESS]]
- ATT&CK coverage: [[ATT-CK-Coverage]]
- Validation workflow: [[Validation-Workflow]]

---

<sub>Author: scenario YAML <code>last_updated</code> field. To modify this page, edit <a href="https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/ai_access/sim-aiacc-002-aws-key-to-anthropic.yml"><code>scenarios/ai_access/sim-aiacc-002-aws-key-to-anthropic.yml</code></a> and resync the wiki.</sub>
