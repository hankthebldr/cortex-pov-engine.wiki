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

## SIM-MP-001 — C2 Beacon Callback — NGFW + XDR Stitch Validation

> **Plane:** `ANALYTICS` · **Status:** `active` · **Version:** 1.0 · **Source:** [`scenarios/multi_plane/mp-001-c2-beacon-ngfw-xdr-stitch.yml`](https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/multi_plane/mp-001-c2-beacon-ngfw-xdr-stitch.yml)

### Identity & alignment

| | |
|---|---|
| **Use case** | `UCS-MP-01` — Cross-Plane Incident Stitching |
| **Test case** | `TC-MP-01` — NGFW Session + XDR Process Lineage Correlation |
| **MITRE tactic** | `TA0011` — Command and Control |
| **MITRE technique** | `T1071.001` — Application Layer Protocol: Web Protocols |
| **Additional techniques** | `T1059.004` Command and Scripting Interpreter: Unix Shell, `T1105` Ingress Tool Transfer |
| **Detection types** | Analytics, BIOC, IOC |
| **Threat report** | Unit42 - Cobalt Strike Beacon Network Analysis · [link](https://unit42.paloaltonetworks.com/cobalt-strike-malleable-c2-profile/) |
| **Execution identities** | `www-data`, `root` |
| **Push supported** | ✅ |
| **Pull supported** | ✅ |
| **External tools** | [`testmynids`](https://github.com/3CORESec/testmynids.org) |
| **Tags** | `multi-plane`, `stitching`, `ngfw-xdr-correlation`, `c2-beacon`, `dns-tunneling` |

### Expected detections (10)

| Step | Plane | Type | Description |
|---|---|---|---|
| `step-01` | `EDR` | `BIOC` | XDR — interactive bash spawned from www-data service context |
| `step-02` | `NDR` | `Analytics` | NGFW — repetitive HTTP beacon to testmynids.org (known IOC list) |
| `step-02` | `EDR` | `BIOC` | XDR — curl executed from www-data with suspicious user-agent |
| `step-02` | `ANALYTICS` | `Analytics` | XSIAM correlation — NGFW outbound session + XDR process event sharing src_host + session_time stitched into single incident |
| `step-03` | `NDR` | `Analytics` | NGFW — DNS anomaly: high TXT query volume with high-entropy labels |
| `step-03` | `EDR` | `Analytics` | XDR — repetitive dig invocation from service account |
| `step-03` | `ANALYTICS` | `Analytics` | XSIAM stitching — DNS exfil pattern correlated with process lineage into unified exfiltration incident |
| `step-04` | `NDR` | `Analytics` | NGFW — download from IOC-listed domain matching threat intel feed |
| `step-04` | `EDR` | `BIOC` | XDR — file written to /tmp/ by curl from service account |
| `step-04` | `ANALYTICS` | `IOC` | XSIAM — IOC match on downloaded URL cross-references TIM feed and endpoint file hash |

### Run it

```bash
# Pull mode — Go beacon agent polls SimCore for this scenario
./bin/cortexsim-agent --server http://localhost:8888 --scenario SIM-MP-001

# Push mode — generate a self-contained bundle
curl -X POST http://localhost:8888/api/runs \
  -H "Content-Type: application/json" \
  -d '{"scenario_id":"SIM-MP-001","mode":"push"}'
# then download the generated bundle and execute on the target
```

### Related

- Plane overview: [[Plane-ANALYTICS]]
- ATT&CK coverage: [[ATT-CK-Coverage]]
- Validation workflow: [[Validation-Workflow]]

---

<sub>Author: scenario YAML <code>last_updated</code> field. To modify this page, edit <a href="https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/multi_plane/mp-001-c2-beacon-ngfw-xdr-stitch.yml"><code>scenarios/multi_plane/mp-001-c2-beacon-ngfw-xdr-stitch.yml</code></a> and resync the wiki.</sub>
