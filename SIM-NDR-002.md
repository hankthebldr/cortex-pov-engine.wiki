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

## SIM-NDR-002 — NDR — DNS Tunneling EAL Validation

> **Plane:** `NDR` · **Status:** `active` · **Version:** 1.0 · **Source:** [`scenarios/ndr/ndr-002-dns-tunnel-eal.yml`](https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/ndr/ndr-002-dns-tunnel-eal.yml)

### Identity & alignment

| | |
|---|---|
| **Use case** | `UCS-NDR-02` — DNS Anomaly Detection via NGFW EAL |
| **Test case** | `TC-NDR-02` — High-Entropy Subdomain Burst Detection |
| **MITRE tactic** | `TA0010` — Exfiltration |
| **MITRE technique** | `T1048.003` — Exfiltration Over Unencrypted Non-C2 Protocol |
| **Additional techniques** | `T1572` Protocol Tunneling |
| **Detection types** | Analytics, BIOC |
| **Threat report** | Unit42 - DNS Tunneling Tradecraft Survey · [link](https://unit42.paloaltonetworks.com/dns-tunneling/) |
| **Execution identities** | `container-runtime`, `root` |
| **Push supported** | ✅ |
| **Pull supported** | ✅ |
| **External tools** | [`cortexsim-eal-cli`](https://github.com/hankthebldr/cortex-pov-engine) |
| **Tags** | `ndr`, `eal`, `dns-tunnel`, `exfiltration` |

### Expected detections (6)

| Step | Plane | Type | Description |
|---|---|---|---|
| `step-01` | `NDR` | `Analytics` | Pre-flight: dns_tunnel_exfil plugin exposes expected params schema |
| `step-02` | `NDR` | `Analytics` | NGFW EAL — anomalous DNS query volume from single source |
| `step-02` | `NDR` | `Analytics` | NGFW EAL — high-entropy DNS labels (base32 character profile) |
| `step-02` | `NDR` | `BIOC` | NGFW EAL — long FQDN exceeding host baseline |
| `step-03` | `NDR` | `Analytics` | NGFW EAL — TXT query burst from single host |
| `step-03` | `ANALYTICS` | `Analytics` | XSIAM stitching — DNS exfil + endpoint process lineage correlated |

### Run it

```bash
# Pull mode — Go beacon agent polls SimCore for this scenario
./bin/cortexsim-agent --server http://localhost:8888 --scenario SIM-NDR-002

# Push mode — generate a self-contained bundle
curl -X POST http://localhost:8888/api/runs \
  -H "Content-Type: application/json" \
  -d '{"scenario_id":"SIM-NDR-002","mode":"push"}'
# then download the generated bundle and execute on the target
```

### Related

- Plane overview: [[Plane-NDR]]
- ATT&CK coverage: [[ATT-CK-Coverage]]
- Validation workflow: [[Validation-Workflow]]

---

<sub>Author: scenario YAML <code>last_updated</code> field. To modify this page, edit <a href="https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/ndr/ndr-002-dns-tunnel-eal.yml"><code>scenarios/ndr/ndr-002-dns-tunnel-eal.yml</code></a> and resync the wiki.</sub>
