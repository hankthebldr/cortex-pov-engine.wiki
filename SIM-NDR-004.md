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

## SIM-NDR-004 — NDR — SMB/RPC Lateral Sweep EAL Validation

> **Plane:** `NDR` · **Status:** `active` · **Version:** 1.0 · **Source:** [`scenarios/ndr/ndr-004-smb-lateral-sweep.yml`](https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/ndr/ndr-004-smb-lateral-sweep.yml)

### Identity & alignment

| | |
|---|---|
| **Use case** | `UCS-NDR-04` — Lateral Reconnaissance Detection via NGFW EAL |
| **Test case** | `TC-NDR-04` — Host Sweeping Across SMB/RPC Ports |
| **MITRE tactic** | `TA0007` — Discovery |
| **MITRE technique** | `T1046` — Network Service Discovery |
| **Additional techniques** | `T1018` Remote System Discovery, `T1021.002` SMB/Windows Admin Shares |
| **Detection types** | Analytics, BIOC |
| **Threat report** | Unit42 - Lateral Movement Tradecraft 2025 · [link](https://unit42.paloaltonetworks.com/) |
| **Execution identities** | `container-runtime`, `root` |
| **Push supported** | ✅ |
| **Pull supported** | ✅ |
| **External tools** | [`cortexsim-eal-cli`](https://github.com/hankthebldr/cortex-pov-engine) |
| **Tags** | `ndr`, `eal`, `lateral`, `smb`, `rpc` |

### Expected detections (4)

| Step | Plane | Type | Description |
|---|---|---|---|
| `step-01` | `NDR` | `Analytics` | Dry-run report shows planned host count and ports |
| `step-02` | `NDR` | `Analytics` | NGFW EAL — host sweeping pattern (1 src → many dst on TCP/445) |
| `step-02` | `NDR` | `BIOC` | NGFW EAL — anomalous SMB traffic outside admin baseline |
| `step-02` | `ANALYTICS` | `Analytics` | XSIAM correlation — sweep src host stitched with workstation context |

### Run it

```bash
# Pull mode — Go beacon agent polls SimCore for this scenario
./bin/cortexsim-agent --server http://localhost:8888 --scenario SIM-NDR-004

# Push mode — generate a self-contained bundle
curl -X POST http://localhost:8888/api/runs \
  -H "Content-Type: application/json" \
  -d '{"scenario_id":"SIM-NDR-004","mode":"push"}'
# then download the generated bundle and execute on the target
```

### Related

- Plane overview: [[Plane-NDR]]
- ATT&CK coverage: [[ATT-CK-Coverage]]
- Validation workflow: [[Validation-Workflow]]

---

<sub>Author: scenario YAML <code>last_updated</code> field. To modify this page, edit <a href="https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/ndr/ndr-004-smb-lateral-sweep.yml"><code>scenarios/ndr/ndr-004-smb-lateral-sweep.yml</code></a> and resync the wiki.</sub>
