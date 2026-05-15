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

## SIM-BROWSER-001 — Browser — Credential Paste into Untrusted Origin

> **Plane:** `BROWSER` · **Status:** `draft` · **Version:** 1.0 · **Source:** [`scenarios/browser/sim-browser-001-credential-paste.yml`](https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/browser/sim-browser-001-credential-paste.yml)

### Identity & alignment

| | |
|---|---|
| **Use case** | `UCS-BROWSER-01` — Browser DLP — Credential Disclosure |
| **Test case** | `TC-BROWSER-01` — User Pastes SSO Credential Pattern Into Non-Sanctioned Form |
| **MITRE tactic** | `TA0006` — Credential Access |
| **MITRE technique** | `T1552` — Unsecured Credentials |
| **Additional techniques** | — |
| **Detection types** | Analytics, BIOC |
| **Threat report** | Unit42 - Credential Phishing Trends 2026 · [link](https://unit42.paloaltonetworks.com/) |
| **Execution identities** | `container-runtime` |
| **Push supported** | ✅ |
| **Pull supported** | ✅ |
| **External tools** | [`cortex-browser-attacker`](https://github.com/hankthebldr/cortex-pov-engine) |
| **Tags** | `browser`, `prisma-browser`, `dlp`, `credential` |

### Expected detections (4)

| Step | Plane | Type | Description |
|---|---|---|---|
| `step-01` | `BROWSER` | `Analytics` | Pre-flight: managed Prisma Browser session opens, telemetry stream live |
| `step-02` | `BROWSER` | `BIOC` | Prisma Browser — credential-shaped paste into non-sanctioned origin (DLP rule) |
| `step-02` | `BROWSER` | `Analytics` | Prisma Browser — paste source (clipboard) flagged when target origin not in SaaS allowlist |
| `step-03` | `BROWSER` | `Analytics` | PB → XSIAM — alert with origin URL + paste DLP rule fires within MTTD target |

### Run it

```bash
# Pull mode — Go beacon agent polls SimCore for this scenario
./bin/cortexsim-agent --server http://localhost:8888 --scenario SIM-BROWSER-001

# Push mode — generate a self-contained bundle
curl -X POST http://localhost:8888/api/runs \
  -H "Content-Type: application/json" \
  -d '{"scenario_id":"SIM-BROWSER-001","mode":"push"}'
# then download the generated bundle and execute on the target
```

### Related

- Plane overview: [[Plane-BROWSER]]
- ATT&CK coverage: [[ATT-CK-Coverage]]
- Validation workflow: [[Validation-Workflow]]

---

<sub>Author: scenario YAML <code>last_updated</code> field. To modify this page, edit <a href="https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/browser/sim-browser-001-credential-paste.yml"><code>scenarios/browser/sim-browser-001-credential-paste.yml</code></a> and resync the wiki.</sub>
