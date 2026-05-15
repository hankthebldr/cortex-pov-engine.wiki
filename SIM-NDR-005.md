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

## SIM-NDR-005 — NDR — Bulk HTTPS Exfiltration EAL Validation

> **Plane:** `NDR` · **Status:** `active` · **Version:** 1.0 · **Source:** [`scenarios/ndr/ndr-005-bulk-https-exfil.yml`](https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/ndr/ndr-005-bulk-https-exfil.yml)

### Identity & alignment

| | |
|---|---|
| **Use case** | `UCS-NDR-05` — Anomalous Outbound Bytes Detection |
| **Test case** | `TC-NDR-05` — Multi-Gigabyte HTTPS Upload Exceeding Host Baseline |
| **MITRE tactic** | `TA0010` — Exfiltration |
| **MITRE technique** | `T1041` — Exfiltration Over C2 Channel |
| **Additional techniques** | `T1567` Exfiltration Over Web Service |
| **Detection types** | Analytics, BIOC |
| **Threat report** | Unit42 - APT Exfiltration via Cloud Storage · [link](https://unit42.paloaltonetworks.com/) |
| **Execution identities** | `container-runtime`, `root` |
| **Push supported** | ✅ |
| **Pull supported** | ✅ |
| **External tools** | [`cortexsim-eal-cli`](https://github.com/hankthebldr/cortex-pov-engine) |
| **Tags** | `ndr`, `eal`, `exfiltration`, `https` |

### Expected detections (4)

| Step | Plane | Type | Description |
|---|---|---|---|
| `step-01` | `NDR` | `Analytics` | Pre-flight: receiver endpoint resolves |
| `step-02` | `NDR` | `Analytics` | NGFW EAL — outbound bytes per session greatly exceeds host baseline |
| `step-02` | `NDR` | `BIOC` | NGFW EAL — long-lived HTTPS upload (>5 min duration) |
| `step-02` | `ANALYTICS` | `Analytics` | XSIAM stitching — exfil session correlated with originating process |

### Run it

```bash
# Pull mode — Go beacon agent polls SimCore for this scenario
./bin/cortexsim-agent --server http://localhost:8888 --scenario SIM-NDR-005

# Push mode — generate a self-contained bundle
curl -X POST http://localhost:8888/api/runs \
  -H "Content-Type: application/json" \
  -d '{"scenario_id":"SIM-NDR-005","mode":"push"}'
# then download the generated bundle and execute on the target
```

### Related

- Plane overview: [[Plane-NDR]]
- ATT&CK coverage: [[ATT-CK-Coverage]]
- Validation workflow: [[Validation-Workflow]]

---

<sub>Author: scenario YAML <code>last_updated</code> field. To modify this page, edit <a href="https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/ndr/ndr-005-bulk-https-exfil.yml"><code>scenarios/ndr/ndr-005-bulk-https-exfil.yml</code></a> and resync the wiki.</sub>
