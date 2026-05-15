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

## SIM-EDR-001 — Credential Dumping — /etc/shadow and Mimipenguin

> **Plane:** `EDR` · **Status:** `active` · **Version:** 1.0 · **Source:** [`scenarios/edr/edr-001-credential-dumping.yml`](https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/edr/edr-001-credential-dumping.yml)

### Identity & alignment

| | |
|---|---|
| **Use case** | `UCS-EDR-01` — Endpoint Credential Theft Detection |
| **Test case** | `TC-EDR-01` — Linux Credential Harvesting |
| **MITRE tactic** | `TA0006` — Credential Access |
| **MITRE technique** | `T1003.008` — OS Credential Dumping: /etc/passwd and /etc/shadow |
| **Additional techniques** | `T1552.001` Unsecured Credentials: Credentials In Files, `T1003` OS Credential Dumping |
| **Detection types** | BIOC, Analytics, IOC |
| **Threat report** | Unit42 - Rocke: The Champion of Monero Miners · [link](https://unit42.paloaltonetworks.com/malware-used-by-rocke-group-evolves-to-evade-detection-by-cloud-security-products/) |
| **Execution identities** | `www-data`, `root`, `nobody`, `svc-backup` |
| **Push supported** | ✅ |
| **Pull supported** | ✅ |
| **External tools** | [`mimipenguin`](https://github.com/huntergregal/mimipenguin) |
| **Tags** | `credential-access`, `mimipenguin`, `shadow-file`, `ssh-keys`, `endpoint-security` |

### Expected detections (10)

| Step | Plane | Type | Description |
|---|---|---|---|
| `step-01` | `EDR` | `Analytics` | Non-root process reading /etc/passwd — user enumeration behavior from web service account |
| `step-02` | `EDR` | `BIOC` | Credential file access — /etc/shadow read attempt from non-root service account (www-data) |
| `step-02` | `EDR` | `Analytics` | Unauthorized shadow file access pattern — credential harvesting behavior |
| `step-03` | `EDR` | `BIOC` | Broad credential file search across home directories — SSH key and history file harvesting |
| `step-03` | `EDR` | `Analytics` | Recursive filesystem search for credential artifacts from service account context |
| `step-04` | `EDR` | `BIOC` | Process memory reading via /proc — credential extraction from service process memory spaces |
| `step-04` | `EDR` | `Analytics` | Sequential /proc/pid/environ access pattern — automated credential harvesting across multiple processes |
| `step-05` | `EDR` | `BIOC` | Mimipenguin execution — known credential dumping tool signature detected by XDR Agent |
| `step-05` | `EDR` | `IOC` | Mimipenguin script hash matches known credential theft tool IOC |
| `step-05` | `EDR` | `Analytics` | Credential extraction tool downloaded and executed — curl-to-bash pattern with /proc memory access |

### Run it

```bash
# Pull mode — Go beacon agent polls SimCore for this scenario
./bin/cortexsim-agent --server http://localhost:8888 --scenario SIM-EDR-001

# Push mode — generate a self-contained bundle
curl -X POST http://localhost:8888/api/runs \
  -H "Content-Type: application/json" \
  -d '{"scenario_id":"SIM-EDR-001","mode":"push"}'
# then download the generated bundle and execute on the target
```

### Related

- Plane overview: [[Plane-EDR]]
- ATT&CK coverage: [[ATT-CK-Coverage]]
- Validation workflow: [[Validation-Workflow]]

---

<sub>Author: scenario YAML <code>last_updated</code> field. To modify this page, edit <a href="https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/edr/edr-001-credential-dumping.yml"><code>scenarios/edr/edr-001-credential-dumping.yml</code></a> and resync the wiki.</sub>
