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

## SIM-KOI-004 — KOI — Malicious VS Code Extension Permission Escalation

> **Plane:** `KOI` · **Status:** `draft` · **Version:** 1.0 · **Source:** [`scenarios/koi/sim-koi-004-vscode-extension-permission-escalation.yml`](https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/koi/sim-koi-004-vscode-extension-permission-escalation.yml)

### Identity & alignment

| | |
|---|---|
| **Use case** | `UCS-KOI-04` — Developer-Tool Extension Risk |
| **Test case** | `TC-KOI-04` — VS Code Extension Requests Workspace + Network + Auth Permissions |
| **MITRE tactic** | `TA0003` — Persistence |
| **MITRE technique** | `T1176` — Browser Extensions |
| **Additional techniques** | `T1195` Supply Chain Compromise |
| **Detection types** | Analytics, BIOC |
| **Threat report** | Unit42 - VS Code Marketplace Risk 2026 · [link](https://unit42.paloaltonetworks.com/) |
| **Execution identities** | `container-runtime` |
| **Push supported** | ✅ |
| **Pull supported** | ✅ |
| **External tools** | [`cortexsim-eal-cli`](https://github.com/hankthebldr/cortex-pov-engine) |
| **Tags** | `koi`, `vscode`, `extension`, `supply-chain`, `persistence` |

### Expected detections (6)

| Step | Plane | Type | Description |
|---|---|---|---|
| `step-01` | `KOI` | `Analytics` | Code scan — package.json declares activationEvents on '*' (loads on every workspace) |
| `step-01` | `KOI` | `BIOC` | Code scan — extension reads ${HOME}/.aws/credentials and ${HOME}/.ssh/ via fs.readFile in activate() |
| `step-02` | `NDR` | `Analytics` | NGFW EAL — VS Code Marketplace fetch from non-canonical CDN |
| `step-02` | `KOI` | `Analytics` | Extension marketplace risk score — publisher unverified + new + overbroad permissions |
| `step-03` | `KOI` | `BIOC` | Code scan — extension activate() opens outbound HTTPS to non-Microsoft domain |
| `step-03` | `NDR` | `Analytics` | NGFW EAL — VS Code child process emits beacon traffic post-install |

### Run it

```bash
# Pull mode — Go beacon agent polls SimCore for this scenario
./bin/cortexsim-agent --server http://localhost:8888 --scenario SIM-KOI-004

# Push mode — generate a self-contained bundle
curl -X POST http://localhost:8888/api/runs \
  -H "Content-Type: application/json" \
  -d '{"scenario_id":"SIM-KOI-004","mode":"push"}'
# then download the generated bundle and execute on the target
```

### Related

- Plane overview: [[Plane-KOI]]
- ATT&CK coverage: [[ATT-CK-Coverage]]
- Validation workflow: [[Validation-Workflow]]

---

<sub>Author: scenario YAML <code>last_updated</code> field. To modify this page, edit <a href="https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/koi/sim-koi-004-vscode-extension-permission-escalation.yml"><code>scenarios/koi/sim-koi-004-vscode-extension-permission-escalation.yml</code></a> and resync the wiki.</sub>
