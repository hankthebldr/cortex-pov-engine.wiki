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

## SIM-CDR-002 — Cryptominer Deployment — Unit 42 XMRig Variant

> **Plane:** `CDR` · **Status:** `active` · **Version:** 1.0 · **Source:** [`scenarios/cdr/cdr-002-cryptominer.yml`](https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/cdr/cdr-002-cryptominer.yml)

### Identity & alignment

| | |
|---|---|
| **Use case** | `UCS-CDR-02` — Cryptomining Activity Detection |
| **Test case** | `TC-CDR-02` — XMRig Deployment and Execution |
| **MITRE tactic** | `TA0040` — Impact |
| **MITRE technique** | `T1496` — Resource Hijacking |
| **Additional techniques** | `T1105` Ingress Tool Transfer |
| **Detection types** | BIOC, Analytics |
| **Threat report** | Unit42 - Large-Scale Monero Cryptomining Operation Using XMRig · [link](https://unit42.paloaltonetworks.com/unit42-large-scale-monero-cryptocurrency-mining-operation-using-xmrig/) |
| **Execution identities** | `container-runtime`, `nobody` |
| **Push supported** | ✅ |
| **Pull supported** | ✅ |
| **External tools** | [`xmrig`](https://github.com/xmrig/xmrig) |
| **Tags** | `cryptomining`, `xmrig`, `unit42`, `resource-hijacking`, `persistence`, `cloud-native` |

### Expected detections (8)

| Step | Plane | Type | Description |
|---|---|---|---|
| `step-01` | `CDR` | `Analytics` | System limit modification in container — ulimit/sysctl tuning consistent with cryptominer pre-deployment |
| `step-02` | `CDR` | `BIOC` | XMRig binary download and extraction — cryptominer tool transfer signature |
| `step-02` | `CDR` | `Analytics` | Compressed binary downloaded and extracted to /tmp hidden directory in container |
| `step-03` | `CDR` | `Analytics` | Known cryptomining pool domain/IP in config file — pool.minexmr.com association |
| `step-04` | `CDR` | `BIOC` | Cryptominer binary execution — XMRig process tree detected by CDR runtime BIOC |
| `step-04` | `CDR` | `Analytics` | Sustained CPU spike from container process consistent with cryptomining workload |
| `step-05` | `CDR` | `BIOC` | Crontab modification to persist cryptominer — scheduled task creation from container |
| `step-05` | `CDR` | `Analytics` | Cryptominer binary added to cron schedule — multi-stage malware persistence behavior |

### Run it

```bash
# Pull mode — Go beacon agent polls SimCore for this scenario
./bin/cortexsim-agent --server http://localhost:8888 --scenario SIM-CDR-002

# Push mode — generate a self-contained bundle
curl -X POST http://localhost:8888/api/runs \
  -H "Content-Type: application/json" \
  -d '{"scenario_id":"SIM-CDR-002","mode":"push"}'
# then download the generated bundle and execute on the target
```

### Related

- Plane overview: [[Plane-CDR]]
- ATT&CK coverage: [[ATT-CK-Coverage]]
- Validation workflow: [[Validation-Workflow]]

---

<sub>Author: scenario YAML <code>last_updated</code> field. To modify this page, edit <a href="https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/cdr/cdr-002-cryptominer.yml"><code>scenarios/cdr/cdr-002-cryptominer.yml</code></a> and resync the wiki.</sub>
