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

## SIM-NDR-001 — NDR — C2 Beaconing EAL Validation

> **Plane:** `NDR` · **Status:** `active` · **Version:** 1.0 · **Source:** [`scenarios/ndr/ndr-001-c2-beacon-eal-validation.yml`](https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/ndr/ndr-001-c2-beacon-eal-validation.yml)

### Identity & alignment

| | |
|---|---|
| **Use case** | `UCS-NDR-01` — NGFW Enhanced Application Log Validation |
| **Test case** | `TC-NDR-01` — Periodic HTTP Beacon Detection via EAL Analytics |
| **MITRE tactic** | `TA0011` — Command and Control |
| **MITRE technique** | `T1071.001` — Application Layer Protocol: Web Protocols |
| **Additional techniques** | `T1568` Dynamic Resolution |
| **Detection types** | Analytics, BIOC |
| **Threat report** | Unit42 - Cobalt Strike Malleable C2 Profile Analysis · [link](https://unit42.paloaltonetworks.com/cobalt-strike-malleable-c2-profile/) |
| **Execution identities** | `container-runtime`, `root` |
| **Push supported** | ✅ |
| **Pull supported** | ✅ |
| **External tools** | [`cortexsim-eal-cli`](https://github.com/hankthebldr/cortex-pov-engine) |
| **Tags** | `ndr`, `eal`, `c2-beacon`, `http` |

### Expected detections (5)

| Step | Plane | Type | Description |
|---|---|---|---|
| `step-01` | `NDR` | `Analytics` | Pre-flight: simulator manifest visible to operator |
| `step-02` | `NDR` | `Analytics` | Dry-run: no NGFW EAL fires (safety policy active) |
| `step-03` | `NDR` | `Analytics` | NGFW EAL — periodic HTTP beacon (regular interval, anomalous User-Agent) |
| `step-03` | `NDR` | `Analytics` | NGFW EAL — DGA-style URI parameter on outbound HTTP |
| `step-03` | `NDR` | `BIOC` | NGFW EAL — outbound HTTP carrying X-Simulation-Run-ID header (operator filter) |

### Run it

```bash
# Pull mode — Go beacon agent polls SimCore for this scenario
./bin/cortexsim-agent --server http://localhost:8888 --scenario SIM-NDR-001

# Push mode — generate a self-contained bundle
curl -X POST http://localhost:8888/api/runs \
  -H "Content-Type: application/json" \
  -d '{"scenario_id":"SIM-NDR-001","mode":"push"}'
# then download the generated bundle and execute on the target
```

### Related

- Plane overview: [[Plane-NDR]]
- ATT&CK coverage: [[ATT-CK-Coverage]]
- Validation workflow: [[Validation-Workflow]]

---

<sub>Author: scenario YAML <code>last_updated</code> field. To modify this page, edit <a href="https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/ndr/ndr-001-c2-beacon-eal-validation.yml"><code>scenarios/ndr/ndr-001-c2-beacon-eal-validation.yml</code></a> and resync the wiki.</sub>
