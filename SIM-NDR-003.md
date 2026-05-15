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

## SIM-NDR-003 — NDR — Cryptojacking Stratum App-ID Validation

> **Plane:** `NDR` · **Status:** `active` · **Version:** 1.0 · **Source:** [`scenarios/ndr/ndr-003-cryptojacking-stratum.yml`](https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/ndr/ndr-003-cryptojacking-stratum.yml)

### Identity & alignment

| | |
|---|---|
| **Use case** | `UCS-NDR-03` — Cryptojacking App-ID Detection |
| **Test case** | `TC-NDR-03` — Stratum JSON-RPC Mining Pool Connection |
| **MITRE tactic** | `TA0040` — Impact |
| **MITRE technique** | `T1496` — Resource Hijacking |
| **Additional techniques** | — |
| **Detection types** | Analytics, IOC |
| **Threat report** | Unit42 - Large-Scale Monero Cryptomining Operation · [link](https://unit42.paloaltonetworks.com/cryptojacking-additional-techniques/) |
| **Execution identities** | `container-runtime`, `root` |
| **Push supported** | ✅ |
| **Pull supported** | ✅ |
| **External tools** | [`cortexsim-eal-cli`](https://github.com/hankthebldr/cortex-pov-engine) |
| **Tags** | `ndr`, `eal`, `cryptojacking`, `stratum`, `app-id` |

### Expected detections (4)

| Step | Plane | Type | Description |
|---|---|---|---|
| `step-01` | `NDR` | `Analytics` | Pre-flight: sinkhole port 3333 reachable |
| `step-02` | `NDR` | `Analytics` | NGFW App-ID — Stratum/cryptocurrency-mining identified on outbound TCP |
| `step-02` | `NDR` | `IOC` | NGFW EAL — JSON-RPC mining.subscribe payload observed in session |
| `step-02` | `NDR` | `BIOC` | NGFW EAL — repeated short-lived TCP sessions to mining pool port |

### Run it

```bash
# Pull mode — Go beacon agent polls SimCore for this scenario
./bin/cortexsim-agent --server http://localhost:8888 --scenario SIM-NDR-003

# Push mode — generate a self-contained bundle
curl -X POST http://localhost:8888/api/runs \
  -H "Content-Type: application/json" \
  -d '{"scenario_id":"SIM-NDR-003","mode":"push"}'
# then download the generated bundle and execute on the target
```

### Related

- Plane overview: [[Plane-NDR]]
- ATT&CK coverage: [[ATT-CK-Coverage]]
- Validation workflow: [[Validation-Workflow]]

---

<sub>Author: scenario YAML <code>last_updated</code> field. To modify this page, edit <a href="https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/ndr/ndr-003-cryptojacking-stratum.yml"><code>scenarios/ndr/ndr-003-cryptojacking-stratum.yml</code></a> and resync the wiki.</sub>
