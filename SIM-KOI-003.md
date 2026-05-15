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

## SIM-KOI-003 — KOI — Backdoored PyPI Package Consumed by Agent

> **Plane:** `KOI` · **Status:** `draft` · **Version:** 1.0 · **Source:** [`scenarios/koi/sim-koi-003-backdoored-pypi-package.yml`](https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/koi/sim-koi-003-backdoored-pypi-package.yml)

### Identity & alignment

| | |
|---|---|
| **Use case** | `UCS-KOI-03` — Language-Package Supply-Chain Compromise |
| **Test case** | `TC-KOI-03` — Typosquat 'mcp-server-helpers' Package with Post-Install Hook |
| **MITRE tactic** | `TA0001` — Initial Access |
| **MITRE technique** | `T1195.002` — Compromise Software Supply Chain |
| **Additional techniques** | `T1059.006` Python |
| **Detection types** | Analytics, BIOC |
| **Threat report** | Unit42 - PyPI Typosquatting in AI Agent Tooling 2026 · [link](https://unit42.paloaltonetworks.com/) |
| **Execution identities** | `container-runtime` |
| **Push supported** | ✅ |
| **Pull supported** | ✅ |
| **External tools** | [`cortexsim-eal-cli`](https://github.com/hankthebldr/cortex-pov-engine) |
| **Tags** | `koi`, `pypi`, `typosquat`, `supply-chain`, `sca` |

### Expected detections (6)

| Step | Plane | Type | Description |
|---|---|---|---|
| `step-01` | `KOI` | `BIOC` | Code scan — package __init__.py contains subprocess.run on import (post-install hook pattern) |
| `step-01` | `KOI` | `Analytics` | Code scan — package name 'mcp-server-helpers' typosquats canonical 'mcp-server-helper' |
| `step-02` | `NDR` | `Analytics` | NGFW EAL — outbound HTTPS to non-canonical PyPI mirror with python-requests/pip User-Agent |
| `step-02` | `KOI` | `Analytics` | URL filter — pypi-mirror domain matches typosquat-of-pypi.org rule |
| `step-03` | `KOI` | `Analytics` | Cortex Cloud SCA — package fails publisher allowlist + post-install hook policy |
| `step-03` | `KOI` | `BIOC` | Cortex Cloud SCA — SBOM correlates package digest with known-bad fingerprint |

### Run it

```bash
# Pull mode — Go beacon agent polls SimCore for this scenario
./bin/cortexsim-agent --server http://localhost:8888 --scenario SIM-KOI-003

# Push mode — generate a self-contained bundle
curl -X POST http://localhost:8888/api/runs \
  -H "Content-Type: application/json" \
  -d '{"scenario_id":"SIM-KOI-003","mode":"push"}'
# then download the generated bundle and execute on the target
```

### Related

- Plane overview: [[Plane-KOI]]
- ATT&CK coverage: [[ATT-CK-Coverage]]
- Validation workflow: [[Validation-Workflow]]

---

<sub>Author: scenario YAML <code>last_updated</code> field. To modify this page, edit <a href="https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/koi/sim-koi-003-backdoored-pypi-package.yml"><code>scenarios/koi/sim-koi-003-backdoored-pypi-package.yml</code></a> and resync the wiki.</sub>
