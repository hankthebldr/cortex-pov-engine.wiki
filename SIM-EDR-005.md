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

## SIM-EDR-005 — Lateral Movement — SSH Abuse, Tunneling, and Internal Recon

> **Plane:** `EDR` · **Status:** `active` · **Version:** 1.0 · **Source:** [`scenarios/edr/edr-005-lateral-movement.yml`](https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/edr/edr-005-lateral-movement.yml)

### Identity & alignment

| | |
|---|---|
| **Use case** | `UCS-EDR-05` — Lateral Movement Detection |
| **Test case** | `TC-EDR-05` — SSH-Based Lateral Movement and Network Tunneling |
| **MITRE tactic** | `TA0008` — Lateral Movement |
| **MITRE technique** | `T1021.004` — Remote Services: SSH |
| **Additional techniques** | `T1046` Network Service Discovery, `T1572` Protocol Tunneling, `T1018` Remote System Discovery |
| **Detection types** | BIOC, Analytics |
| **Threat report** | Unit42 - Linux Threat Landscape Report 2024 · [link](https://unit42.paloaltonetworks.com/2024-linux-threat-landscape/) |
| **Execution identities** | `www-data`, `root`, `svc-backup`, `postgres` |
| **Push supported** | ✅ |
| **Pull supported** | ✅ |
| **External tools** | — |
| **Tags** | `lateral-movement`, `ssh`, `tunneling`, `port-scan`, `network-recon`, `endpoint-security` |

### Expected detections (8)

| Step | Plane | Type | Description |
|---|---|---|---|
| `step-01` | `EDR` | `Analytics` | Network interface and routing enumeration from service account — internal recon preceding lateral movement |
| `step-02` | `EDR` | `BIOC` | Port scanning via bash /dev/tcp — network service discovery from web service account |
| `step-02` | `EDR` | `Analytics` | Sequential port connection attempts across multiple services — automated service enumeration |
| `step-03` | `EDR` | `BIOC` | SSH connection attempt from service account — lateral movement via remote service |
| `step-03` | `EDR` | `Analytics` | Batch-mode SSH with StrictHostKeyChecking disabled — automated lateral movement tool behavior |
| `step-04` | `EDR` | `BIOC` | SSH tunnel creation (-L/-D flags) — protocol tunneling for covert channel establishment |
| `step-04` | `EDR` | `Analytics` | SSH invoked with port forwarding from service account — data exfiltration channel pattern |
| `step-05` | `EDR` | `Analytics` | DNS and host file enumeration from service account — remote system discovery for lateral movement planning |

### Run it

```bash
# Pull mode — Go beacon agent polls SimCore for this scenario
./bin/cortexsim-agent --server http://localhost:8888 --scenario SIM-EDR-005

# Push mode — generate a self-contained bundle
curl -X POST http://localhost:8888/api/runs \
  -H "Content-Type: application/json" \
  -d '{"scenario_id":"SIM-EDR-005","mode":"push"}'
# then download the generated bundle and execute on the target
```

### Related

- Plane overview: [[Plane-EDR]]
- ATT&CK coverage: [[ATT-CK-Coverage]]
- Validation workflow: [[Validation-Workflow]]

---

<sub>Author: scenario YAML <code>last_updated</code> field. To modify this page, edit <a href="https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/edr/edr-005-lateral-movement.yml"><code>scenarios/edr/edr-005-lateral-movement.yml</code></a> and resync the wiki.</sub>
