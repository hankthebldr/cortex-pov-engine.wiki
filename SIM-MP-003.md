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

## SIM-MP-003 — Staged Data Exfiltration via DNS Tunneling — XDR + NGFW Stitch

> **Plane:** `ANALYTICS` · **Status:** `active` · **Version:** 1.0 · **Source:** [`scenarios/multi_plane/mp-003-data-staged-exfil-dns-tunnel.yml`](https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/multi_plane/mp-003-data-staged-exfil-dns-tunnel.yml)

### Identity & alignment

| | |
|---|---|
| **Use case** | `UCS-MP-03` — Cross-Plane Incident Stitching |
| **Test case** | `TC-MP-03` — Exfiltration Chain - Endpoint Staging Through Network Covert Channel |
| **MITRE tactic** | `TA0010` — Exfiltration |
| **MITRE technique** | `T1048.003` — Exfiltration Over Alternative Protocol: Exfiltration Over Unencrypted Non-C2 Protocol |
| **Additional techniques** | `T1074.001` Data Staged: Local Data Staging, `T1572` Protocol Tunneling, `T1005` Data from Local System |
| **Detection types** | BIOC, Analytics |
| **Threat report** | Unit42 - DNS Tunneling as C2 and Exfil Channel · [link](https://unit42.paloaltonetworks.com/dns-tunneling-how-dns-can-be-abused/) |
| **Execution identities** | `www-data`, `root` |
| **Push supported** | ✅ |
| **Pull supported** | ✅ |
| **External tools** | — |
| **Tags** | `multi-plane`, `stitching`, `exfiltration`, `dns-tunneling`, `data-staging`, `xdr-ngfw-correlation` |

### Expected detections (10)

| Step | Plane | Type | Description |
|---|---|---|---|
| `step-01` | `EDR` | `BIOC` | XDR - /etc/passwd read followed by write to /tmp staging directory |
| `step-01` | `EDR` | `Analytics` | XDR - sensitive-file-path access from non-admin service account |
| `step-02` | `EDR` | `BIOC` | XDR - data staging: tar compression of recently-written files in /tmp by service account |
| `step-03` | `NDR` | `Analytics` | NGFW - DNS anomaly: sustained TXT query burst with high-entropy 60-char labels = tunneling signature |
| `step-03` | `NDR` | `Analytics` | NGFW - DNS query rate spike: >10x baseline from single source |
| `step-03` | `EDR` | `BIOC` | XDR - dig invocation in tight loop from service account (shell one-liner DNS exfil) |
| `step-03` | `ANALYTICS` | `Analytics` | XSIAM stitching - /tmp stage write (XDR) + DNS tunnel burst (NGFW) + same hostname = end-to-end exfiltration incident, MTTD measured from stage-to-tunnel |
| `step-04` | `NDR` | `Analytics` | NGFW - HTTP POST with file upload to IOC-listed domain |
| `step-04` | `EDR` | `BIOC` | XDR - curl -F file upload of recently-staged data by service account |
| `step-04` | `ANALYTICS` | `IOC` | XSIAM - IOC match on destination domain correlates with staged data hash |

### Run it

```bash
# Pull mode — Go beacon agent polls SimCore for this scenario
./bin/cortexsim-agent --server http://localhost:8888 --scenario SIM-MP-003

# Push mode — generate a self-contained bundle
curl -X POST http://localhost:8888/api/runs \
  -H "Content-Type: application/json" \
  -d '{"scenario_id":"SIM-MP-003","mode":"push"}'
# then download the generated bundle and execute on the target
```

### Related

- Plane overview: [[Plane-ANALYTICS]]
- ATT&CK coverage: [[ATT-CK-Coverage]]
- Validation workflow: [[Validation-Workflow]]

---

<sub>Author: scenario YAML <code>last_updated</code> field. To modify this page, edit <a href="https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/multi_plane/mp-003-data-staged-exfil-dns-tunnel.yml"><code>scenarios/multi_plane/mp-003-data-staged-exfil-dns-tunnel.yml</code></a> and resync the wiki.</sub>
