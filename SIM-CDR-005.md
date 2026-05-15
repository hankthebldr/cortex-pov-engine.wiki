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

## SIM-CDR-005 — WildFire Malware Trigger — Simulated Backdoor

> **Plane:** `CDR` · **Status:** `active` · **Version:** 1.0 · **Source:** [`scenarios/cdr/cdr-005-wildfire-trigger.yml`](https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/cdr/cdr-005-wildfire-trigger.yml)

### Identity & alignment

| | |
|---|---|
| **Use case** | `UCS-CDR-05` — WildFire Cloud Intelligence Validation |
| **Test case** | `TC-CDR-05` — Known-Bad File Execution and C2 Simulation |
| **MITRE tactic** | `TA0002` — Execution |
| **MITRE technique** | `T1105` — Ingress Tool Transfer |
| **Additional techniques** | `T1486` Data Encrypted for Impact, `T1071.001` Application Layer Protocol: Web Protocols |
| **Detection types** | BIOC, Analytics |
| **Threat report** | Unit42 - WildFire Cloud-Delivered Security Prevents Never-Before-Seen Malware · [link](https://unit42.paloaltonetworks.com/wildfire-cloud-delivered-security/) |
| **Execution identities** | `container-runtime`, `www-data` |
| **Push supported** | ✅ |
| **Pull supported** | ✅ |
| **External tools** | [`wildfire-testfile`](https://www.wicar.org/test-malware.html) |
| **Tags** | `wildfire`, `malware-simulation`, `c2-beacon`, `ransomware-simulation`, `known-bad-execution`, `cloud-native` |

### Expected detections (8)

| Step | Plane | Type | Description |
|---|---|---|---|
| `step-01` | `CDR` | `BIOC` | WildFire test file download in container — known-bad file signature matched by WildFire cloud intelligence |
| `step-01` | `CDR` | `Analytics` | Executable file downloaded to /tmp and made executable — download-then-execute pattern in container |
| `step-02` | `CDR` | `BIOC` | WildFire test file execution — malicious ELF execution in container triggers CDR BIOC rule |
| `step-02` | `CDR` | `Analytics` | Downloaded binary executed from /tmp by www-data context — high-risk execution chain in container |
| `step-03` | `CDR` | `Analytics` | Regular periodic outbound HTTP connections from container — C2 beacon interval pattern (3 attempts to 192.0.2.1) |
| `step-03` | `CDR` | `BIOC` | C2 communication pattern following malware execution — post-execution network activity in container |
| `step-04` | `CDR` | `BIOC` | Mass file modification pattern in container — ransomware-style encryption simulation matches T1486 behavioral rule |
| `step-04` | `CDR` | `Analytics` | Bulk file rename with .enc extension following malware execution — post-execution encryption behavior in container |

### Run it

```bash
# Pull mode — Go beacon agent polls SimCore for this scenario
./bin/cortexsim-agent --server http://localhost:8888 --scenario SIM-CDR-005

# Push mode — generate a self-contained bundle
curl -X POST http://localhost:8888/api/runs \
  -H "Content-Type: application/json" \
  -d '{"scenario_id":"SIM-CDR-005","mode":"push"}'
# then download the generated bundle and execute on the target
```

### Related

- Plane overview: [[Plane-CDR]]
- ATT&CK coverage: [[ATT-CK-Coverage]]
- Validation workflow: [[Validation-Workflow]]

---

<sub>Author: scenario YAML <code>last_updated</code> field. To modify this page, edit <a href="https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/cdr/cdr-005-wildfire-trigger.yml"><code>scenarios/cdr/cdr-005-wildfire-trigger.yml</code></a> and resync the wiki.</sub>
