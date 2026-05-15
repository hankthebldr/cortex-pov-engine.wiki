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

## SIM-EDR-002 — Reverse Shell — Multi-Method Callback

> **Plane:** `EDR` · **Status:** `active` · **Version:** 1.0 · **Source:** [`scenarios/edr/edr-002-reverse-shell.yml`](https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/edr/edr-002-reverse-shell.yml)

### Identity & alignment

| | |
|---|---|
| **Use case** | `UCS-EDR-02` — Command and Control Detection |
| **Test case** | `TC-EDR-02` — Reverse Shell Execution |
| **MITRE tactic** | `TA0011` — Command and Control |
| **MITRE technique** | `T1059.004` — Command and Scripting Interpreter: Unix Shell |
| **Additional techniques** | `T1071.001` Application Layer Protocol: Web Protocols, `T1059.006` Command and Scripting Interpreter: Python |
| **Detection types** | BIOC, Analytics |
| **Threat report** | Unit42 - Mirai Variant Targets Linux and IoT Devices · [link](https://unit42.paloaltonetworks.com/mirai-variant-v3g4/) |
| **Execution identities** | `www-data`, `node`, `nobody`, `root` |
| **Push supported** | ✅ |
| **Pull supported** | ✅ |
| **External tools** | — |
| **Tags** | `reverse-shell`, `command-and-control`, `c2-callback`, `endpoint-security`, `bash`, `python`, `netcat` |

### Expected detections (9)

| Step | Plane | Type | Description |
|---|---|---|---|
| `step-01` | `EDR` | `BIOC` | Bash reverse shell pattern — /dev/tcp redirection detected by XDR Agent behavioral rule |
| `step-01` | `EDR` | `Analytics` | Interactive bash spawned from service account with network redirect — C2 callback pattern |
| `step-02` | `EDR` | `BIOC` | Python reverse shell pattern — socket+subprocess import with connect call from service account |
| `step-02` | `EDR` | `Analytics` | Python process spawned by www-data with socket operations — scripting interpreter abuse |
| `step-03` | `EDR` | `BIOC` | Netcat with -e flag — classic reverse shell pattern detected by endpoint BIOC rule |
| `step-03` | `EDR` | `Analytics` | Network utility (nc/ncat) invoked with shell execution flag from web service context |
| `step-04` | `EDR` | `BIOC` | Perl socket-based reverse shell pattern — one-liner execution from service account |
| `step-05` | `EDR` | `BIOC` | OpenSSL s_client invoked from non-interactive service account — encrypted C2 channel attempt |
| `step-05` | `EDR` | `Analytics` | Sequence of multiple reverse shell methods from same process lineage — automated C2 testing behavior |

### Run it

```bash
# Pull mode — Go beacon agent polls SimCore for this scenario
./bin/cortexsim-agent --server http://localhost:8888 --scenario SIM-EDR-002

# Push mode — generate a self-contained bundle
curl -X POST http://localhost:8888/api/runs \
  -H "Content-Type: application/json" \
  -d '{"scenario_id":"SIM-EDR-002","mode":"push"}'
# then download the generated bundle and execute on the target
```

### Related

- Plane overview: [[Plane-EDR]]
- ATT&CK coverage: [[ATT-CK-Coverage]]
- Validation workflow: [[Validation-Workflow]]

---

<sub>Author: scenario YAML <code>last_updated</code> field. To modify this page, edit <a href="https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/edr/edr-002-reverse-shell.yml"><code>scenarios/edr/edr-002-reverse-shell.yml</code></a> and resync the wiki.</sub>
