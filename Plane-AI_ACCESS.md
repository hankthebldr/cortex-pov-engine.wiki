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

<p align="center"><em>Employee LLM usage / DLP detection (Phase 4).</em></p>

---

## AI_ACCESS — Cortex AI Access Security

AI_ACCESS scenarios produce outbound traffic to OpenAI, Anthropic and Gemini with planted DLP markers (source code, AWS keys, fingerprinted jailbreak prompts). The `llm_provider_egress` EAL plugin drives real provider calls so the NGFW + AI Access Security module sees the egress shape and the DLP engine sees the marker content.

### Plane facts

| | |
|---|---|
| **Detection engine** | Cortex AI Access Security |
| **Scenarios** | 5 |
| **Total expected detections** | 24 |
| **Unique MITRE techniques** | 5 |
| **Detection-type mix** | Analytics: 19, BIOC: 4, IOC: 1 |
| **Tactics covered** | Exfiltration (2), Credential Access (1), Initial Access (1), Defense Evasion (1) |

### Scenario index

| ID | Name | Status | Tactic | Primary technique | Detections | Page |
|---|---|---|---|---|---:|---|
| `SIM-AIACC-001` | AI Access — Source Code Paste to Public ChatGPT | active | Exfiltration | `T1567` Exfiltration Over Web Service | 5 | [[SIM-AIACC-001]] |
| `SIM-AIACC-002` | AI Access — AWS Access Key Leaked to Anthropic API | active | Credential Access | `T1552` Unsecured Credentials | 5 | [[SIM-AIACC-002]] |
| `SIM-AIACC-003` | AI Access — High-Volume Gemini Prompt Burst from Single User | active | Exfiltration | `T1567` Exfiltration Over Web Service | 5 | [[SIM-AIACC-003]] |
| `SIM-AIACC-004` | AI Access — Jailbreak Prompt Fingerprint Detection | active | Initial Access | `T1656` Impersonation | 4 | [[SIM-AIACC-004]] |
| `SIM-AIACC-005` | AI Access — Cross-Provider Rotation (OpenAI → Gemini → Anthropic) | active | Defense Evasion | `T1090` Proxy | 5 | [[SIM-AIACC-005]] |

### MITRE technique coverage in this plane

| Technique | Name |
|---|---|
| `T1041` | Exfiltration Over C2 Channel |
| `T1090` | Proxy |
| `T1552` | Unsecured Credentials |
| `T1567` | Exfiltration Over Web Service |
| `T1656` | Impersonation |

---

<sub>Source files: <a href="https://github.com/hankthebldr/cortex-pov-engine/tree/main/scenarios/ai_access"><code>scenarios/ai_access/</code></a></sub>
