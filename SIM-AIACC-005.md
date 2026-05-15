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

## SIM-AIACC-005 — AI Access — Cross-Provider Rotation (OpenAI → Gemini → Anthropic)

> **Plane:** `AI_ACCESS` · **Status:** `active` · **Version:** 1.0 · **Source:** [`scenarios/ai_access/sim-aiacc-005-cross-provider-rotation.yml`](https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/ai_access/sim-aiacc-005-cross-provider-rotation.yml)

### Identity & alignment

| | |
|---|---|
| **Use case** | `UCS-AIACC-05` — Cross-Provider Behaviour Stitching |
| **Test case** | `TC-AIACC-05` — Single User Rotates Across Three AI Providers in <5 min |
| **MITRE tactic** | `TA0005` — Defense Evasion |
| **MITRE technique** | `T1090` — Proxy |
| **Additional techniques** | `T1567` Exfiltration Over Web Service |
| **Detection types** | Analytics |
| **Threat report** | Unit42 - AI Provider Hopping for Policy Evasion · [link](https://unit42.paloaltonetworks.com/) |
| **Execution identities** | `container-runtime`, `root` |
| **Push supported** | ✅ |
| **Pull supported** | ✅ |
| **External tools** | [`curl`](https://curl.se/) |
| **Tags** | `ai-access`, `cross-provider`, `stitching`, `policy-evasion` |

### Expected detections (5)

| Step | Plane | Type | Description |
|---|---|---|---|
| `step-01` | `AI_ACCESS` | `Analytics` | AI Access — first egress to api.openai.com, user marked active in provider matrix |
| `step-02` | `AI_ACCESS` | `Analytics` | AI Access — same user observed at second provider (Gemini) within rotation window |
| `step-03` | `AI_ACCESS` | `Analytics` | AI Access — three providers within 5 min from same user — provider-hopping policy evasion alert |
| `step-03` | `ANALYTICS` | `Analytics` | XSIAM stitching — single user identity correlates the three provider sessions into one incident |
| `step-03` | `NDR` | `Analytics` | NGFW EAL — generative-AI App-ID across three FQDNs with shared canary header X-Cortexsim-Run-ID prefix aiacc-005 |

### Run it

```bash
# Pull mode — Go beacon agent polls SimCore for this scenario
./bin/cortexsim-agent --server http://localhost:8888 --scenario SIM-AIACC-005

# Push mode — generate a self-contained bundle
curl -X POST http://localhost:8888/api/runs \
  -H "Content-Type: application/json" \
  -d '{"scenario_id":"SIM-AIACC-005","mode":"push"}'
# then download the generated bundle and execute on the target
```

### Related

- Plane overview: [[Plane-AI_ACCESS]]
- ATT&CK coverage: [[ATT-CK-Coverage]]
- Validation workflow: [[Validation-Workflow]]

---

<sub>Author: scenario YAML <code>last_updated</code> field. To modify this page, edit <a href="https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/ai_access/sim-aiacc-005-cross-provider-rotation.yml"><code>scenarios/ai_access/sim-aiacc-005-cross-provider-rotation.yml</code></a> and resync the wiki.</sub>
