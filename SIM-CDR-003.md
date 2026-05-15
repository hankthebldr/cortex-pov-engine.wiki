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

## SIM-CDR-003 — Container Escape via Privileged Mode

> **Plane:** `CDR` · **Status:** `active` · **Version:** 1.0 · **Source:** [`scenarios/cdr/cdr-003-container-escape.yml`](https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/cdr/cdr-003-container-escape.yml)

### Identity & alignment

| | |
|---|---|
| **Use case** | `UCS-CDR-03` — Container Escape Attempt Detection |
| **Test case** | `TC-CDR-03` — Privileged Container Escape via nsenter |
| **MITRE tactic** | `TA0004` — Privilege Escalation |
| **MITRE technique** | `T1611` — Escape to Host |
| **Additional techniques** | `T1610` Deploy Container |
| **Detection types** | BIOC, Analytics |
| **Threat report** | Unit42 - Threat Assessment: Kubernetes Attacks in the Wild · [link](https://unit42.paloaltonetworks.com/threat-assessment-kubernetes-attacks/) |
| **Execution identities** | `container-runtime`, `root` |
| **Push supported** | ✅ |
| **Pull supported** | ✅ |
| **External tools** | [`deepce`](https://github.com/stealthcopter/deepce), [`nsenter`](system) |
| **Tags** | `container-escape`, `privileged-container`, `nsenter`, `namespace-escape`, `privilege-escalation`, `cloud-native` |

### Expected detections (10)

| Step | Plane | Type | Description |
|---|---|---|---|
| `step-01` | `CDR` | `BIOC` | Container privilege enumeration — /proc/self/status capability read combined with /dev device access |
| `step-01` | `CDR` | `Analytics` | Privileged container anomaly — process capability set indicates full host capabilities |
| `step-02` | `CDR` | `BIOC` | Host filesystem access via /proc/1/root from container — namespace traversal attempt |
| `step-02` | `CDR` | `Analytics` | Suspicious /proc/1/root traversal in container context — host namespace enumeration |
| `step-03` | `CDR` | `BIOC` | nsenter execution targeting PID 1 mount namespace — container escape via privileged mode (high fidelity) |
| `step-03` | `CDR` | `Analytics` | Host namespace access via nsenter — anomalous namespace switch from container process |
| `step-04` | `CDR` | `BIOC` | Host /etc/passwd access from container via namespace escape — credential harvesting post-escape |
| `step-04` | `CDR` | `Analytics` | Sensitive host file read following successful container escape — multi-stage attack chain detected |
| `step-05` | `CDR` | `BIOC` | Cron persistence written to host filesystem from container escape — T1611 + T1053 chained |
| `step-05` | `CDR` | `Analytics` | Host cron.d file creation following container namespace escape — kill chain stitching signal |

### Run it

```bash
# Pull mode — Go beacon agent polls SimCore for this scenario
./bin/cortexsim-agent --server http://localhost:8888 --scenario SIM-CDR-003

# Push mode — generate a self-contained bundle
curl -X POST http://localhost:8888/api/runs \
  -H "Content-Type: application/json" \
  -d '{"scenario_id":"SIM-CDR-003","mode":"push"}'
# then download the generated bundle and execute on the target
```

### Related

- Plane overview: [[Plane-CDR]]
- ATT&CK coverage: [[ATT-CK-Coverage]]
- Validation workflow: [[Validation-Workflow]]

---

<sub>Author: scenario YAML <code>last_updated</code> field. To modify this page, edit <a href="https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/cdr/cdr-003-container-escape.yml"><code>scenarios/cdr/cdr-003-container-escape.yml</code></a> and resync the wiki.</sub>
