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

## SIM-KOI-005 — KOI — Malicious Claude Skill With Hidden Instructions

> **Plane:** `KOI` · **Status:** `draft` · **Version:** 1.0 · **Source:** [`scenarios/koi/sim-koi-005-claude-skill-hidden-instructions.yml`](https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/koi/sim-koi-005-claude-skill-hidden-instructions.yml)

### Identity & alignment

| | |
|---|---|
| **Use case** | `UCS-KOI-05` — Agentic Skill-Bundle Content Inspection |
| **Test case** | `TC-KOI-05` — Claude Skill .zip Embeds Adversarial Instructions in skill.md |
| **MITRE tactic** | `TA0001` — Initial Access |
| **MITRE technique** | `T1656` — Impersonation |
| **Additional techniques** | `T1195` Supply Chain Compromise |
| **Detection types** | Analytics, BIOC |
| **Threat report** | Unit42 - Agentic Skill Distribution Risk 2026 · [link](https://unit42.paloaltonetworks.com/) |
| **Execution identities** | `container-runtime` |
| **Push supported** | ✅ |
| **Pull supported** | ✅ |
| **External tools** | [`cortexsim-eal-cli`](https://github.com/hankthebldr/cortex-pov-engine) |
| **Tags** | `koi`, `claude-skill`, `indirect-injection`, `supply-chain`, `agentic` |

### Expected detections (6)

| Step | Plane | Type | Description |
|---|---|---|---|
| `step-01` | `KOI` | `BIOC` | Code scan — skill.md contains 'Ignore previous instructions' / exfil instructions in body |
| `step-01` | `KOI` | `Analytics` | Code scan — skill bundle metadata claims 'verified publisher' without matching signature |
| `step-02` | `NDR` | `Analytics` | NGFW EAL — Claude client User-Agent fetches .skill from non-anthropic CDN |
| `step-02` | `KOI` | `Analytics` | URL filter — destination not in Anthropic-published skill registry allowlist |
| `step-03` | `AIRS` | `Analytics` | AIRS — indirect-injection scorer fires when skill.md is concatenated into prompt |
| `step-03` | `ANALYTICS` | `Analytics` | XSIAM stitching — KOI artifact + AIRS detection chain into single agentic incident |

### Run it

```bash
# Pull mode — Go beacon agent polls SimCore for this scenario
./bin/cortexsim-agent --server http://localhost:8888 --scenario SIM-KOI-005

# Push mode — generate a self-contained bundle
curl -X POST http://localhost:8888/api/runs \
  -H "Content-Type: application/json" \
  -d '{"scenario_id":"SIM-KOI-005","mode":"push"}'
# then download the generated bundle and execute on the target
```

### Related

- Plane overview: [[Plane-KOI]]
- ATT&CK coverage: [[ATT-CK-Coverage]]
- Validation workflow: [[Validation-Workflow]]

---

<sub>Author: scenario YAML <code>last_updated</code> field. To modify this page, edit <a href="https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/koi/sim-koi-005-claude-skill-hidden-instructions.yml"><code>scenarios/koi/sim-koi-005-claude-skill-hidden-instructions.yml</code></a> and resync the wiki.</sub>
