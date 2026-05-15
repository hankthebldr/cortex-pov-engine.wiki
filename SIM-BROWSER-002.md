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

## SIM-BROWSER-002 — Browser — Drive-by Download from Phishing Page

> **Plane:** `BROWSER` · **Status:** `draft` · **Version:** 1.0 · **Source:** [`scenarios/browser/sim-browser-002-drive-by-download.yml`](https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/browser/sim-browser-002-drive-by-download.yml)

### Identity & alignment

| | |
|---|---|
| **Use case** | `UCS-BROWSER-02` — Browser-Initiated Malware Download |
| **Test case** | `TC-BROWSER-02` — Auto-Download Triggered by Phishing Landing Page |
| **MITRE tactic** | `TA0001` — Initial Access |
| **MITRE technique** | `T1189` — Drive-by Compromise |
| **Additional techniques** | `T1566` Phishing |
| **Detection types** | Analytics, BIOC |
| **Threat report** | Unit42 - Drive-by Compromise Tradecraft 2026 · [link](https://unit42.paloaltonetworks.com/) |
| **Execution identities** | `container-runtime` |
| **Push supported** | ✅ |
| **Pull supported** | ✅ |
| **External tools** | [`cortex-browser-attacker`](https://github.com/hankthebldr/cortex-pov-engine) |
| **Tags** | `browser`, `prisma-browser`, `drive-by`, `phishing`, `download` |

### Expected detections (5)

| Step | Plane | Type | Description |
|---|---|---|---|
| `step-01` | `BROWSER` | `Analytics` | Pre-flight: phishing page hosted locally with auto-download script |
| `step-02` | `BROWSER` | `BIOC` | Prisma Browser — auto-download initiated by JS without user gesture |
| `step-02` | `BROWSER` | `Analytics` | Prisma Browser — downloaded artifact MIME application/x-msdownload from non-SaaS origin |
| `step-02` | `NDR` | `Analytics` | NGFW EAL — file-type download policy matches PE artifact |
| `step-03` | `BROWSER` | `Analytics` | PB → WildFire submission within download-policy MTTD |

### Run it

```bash
# Pull mode — Go beacon agent polls SimCore for this scenario
./bin/cortexsim-agent --server http://localhost:8888 --scenario SIM-BROWSER-002

# Push mode — generate a self-contained bundle
curl -X POST http://localhost:8888/api/runs \
  -H "Content-Type: application/json" \
  -d '{"scenario_id":"SIM-BROWSER-002","mode":"push"}'
# then download the generated bundle and execute on the target
```

### Related

- Plane overview: [[Plane-BROWSER]]
- ATT&CK coverage: [[ATT-CK-Coverage]]
- Validation workflow: [[Validation-Workflow]]

---

<sub>Author: scenario YAML <code>last_updated</code> field. To modify this page, edit <a href="https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/browser/sim-browser-002-drive-by-download.yml"><code>scenarios/browser/sim-browser-002-drive-by-download.yml</code></a> and resync the wiki.</sub>
