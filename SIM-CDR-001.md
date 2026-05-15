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

## SIM-CDR-001 — Container Enumeration via DEEPCE

> **Plane:** `CDR` · **Status:** `active` · **Version:** 1.0 · **Source:** [`scenarios/cdr/cdr-001-container-enum.yml`](https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/cdr/cdr-001-container-enum.yml)

### Identity & alignment

| | |
|---|---|
| **Use case** | `UCS-CDR-01` — Container Runtime Threat Detection |
| **Test case** | `TC-CDR-01` — Container Enumeration and Discovery |
| **MITRE tactic** | `TA0007` — Discovery |
| **MITRE technique** | `T1613` — Container and Resource Discovery |
| **Additional techniques** | `T1082` System Information Discovery |
| **Detection types** | BIOC, Analytics |
| **Threat report** | Unit42 - Hildegard: New TeamTNT Cryptojacking Malware Targeting Kubernetes · [link](https://unit42.paloaltonetworks.com/hildegard-malware-teamtnt/) |
| **Execution identities** | `container-runtime`, `root`, `www-data` |
| **Push supported** | ✅ |
| **Pull supported** | ✅ |
| **External tools** | [`deepce`](https://github.com/stealthcopter/deepce), [`linpeas`](https://github.com/carlospolop/PEASS-ng) |
| **Tags** | `container-security`, `enumeration`, `deepce`, `linpeas`, `cloud-native`, `discovery` |

### Expected detections (9)

| Step | Plane | Type | Description |
|---|---|---|---|
| `step-01` | `CDR` | `Analytics` | Package manager execution inside running container — unusual install pattern indicates post-exploitation activity |
| `step-02` | `CDR` | `BIOC` | DEEPCE container enumeration script execution — known tool signature matched by CDR BIOC rule |
| `step-02` | `CDR` | `Analytics` | Suspicious curl download followed by bash execution in container context (curl-pipe-bash pattern) |
| `step-03` | `CDR` | `BIOC` | Container privileged mode enumeration — /proc/1/status capability read indicating escape preparation |
| `step-03` | `CDR` | `Analytics` | Suspicious device enumeration and capability inspection sequence in container |
| `step-04` | `CDR` | `BIOC` | Service account token access from within container — credential harvesting behavior |
| `step-04` | `CDR` | `Analytics` | Broad filesystem credential search pattern (find / -name token) in container context |
| `step-05` | `CDR` | `BIOC` | LinPEAS execution in container — post-exploitation privilege escalation tool signature |
| `step-05` | `CDR` | `Analytics` | Multiple system enumeration commands executed in sequence — automated discovery behavior |

### Run it

```bash
# Pull mode — Go beacon agent polls SimCore for this scenario
./bin/cortexsim-agent --server http://localhost:8888 --scenario SIM-CDR-001

# Push mode — generate a self-contained bundle
curl -X POST http://localhost:8888/api/runs \
  -H "Content-Type: application/json" \
  -d '{"scenario_id":"SIM-CDR-001","mode":"push"}'
# then download the generated bundle and execute on the target
```

### Related

- Plane overview: [[Plane-CDR]]
- ATT&CK coverage: [[ATT-CK-Coverage]]
- Validation workflow: [[Validation-Workflow]]

---

<sub>Author: scenario YAML <code>last_updated</code> field. To modify this page, edit <a href="https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/cdr/cdr-001-container-enum.yml"><code>scenarios/cdr/cdr-001-container-enum.yml</code></a> and resync the wiki.</sub>
