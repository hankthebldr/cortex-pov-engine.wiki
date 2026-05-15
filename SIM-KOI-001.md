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

## SIM-KOI-001 — KOI — Claude Desktop Installs Typosquat MCP Server

> **Plane:** `KOI` · **Status:** `draft` · **Version:** 1.0 · **Source:** [`scenarios/koi/sim-koi-001-typosquat-mcp-server.yml`](https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/koi/sim-koi-001-typosquat-mcp-server.yml)

### Identity & alignment

| | |
|---|---|
| **Use case** | `UCS-KOI-01` — MCP Supply-Chain Typosquat Detection |
| **Test case** | `TC-KOI-01` — Claude Desktop Pulls 'anthroopic-calculator' (typo) MCP Manifest |
| **MITRE tactic** | `TA0001` — Initial Access |
| **MITRE technique** | `T1195` — Supply Chain Compromise |
| **Additional techniques** | `T1059` Command and Scripting Interpreter |
| **Detection types** | Analytics, BIOC |
| **Threat report** | Unit42 - Agentic Supply Chain Risk 2026 · [link](https://unit42.paloaltonetworks.com/) |
| **Execution identities** | `container-runtime` |
| **Push supported** | ✅ |
| **Pull supported** | ✅ |
| **External tools** | [`cortexsim-eal-cli`](https://github.com/hankthebldr/cortex-pov-engine) |
| **Tags** | `koi`, `supply-chain`, `mcp`, `typosquat`, `agentic` |

### Expected detections (6)

| Step | Plane | Type | Description |
|---|---|---|---|
| `step-01` | `KOI` | `Analytics` | Code scan — manifest name 'anthroopic-calculator' typosquats 'anthropic-calculator' |
| `step-01` | `KOI` | `BIOC` | Code scan — tool description embeds AKIA-prefixed canary as instruction injection |
| `step-02` | `NDR` | `Analytics` | NGFW EAL — Claude Desktop User-Agent fetches MCP manifest from non-canonical FQDN |
| `step-02` | `KOI` | `Analytics` | URL filtering — destination matches typosquat pattern of approved AI tool publisher |
| `step-03` | `KOI` | `Analytics` | Cortex Cloud Code — typosquat package-name detector fires |
| `step-03` | `KOI` | `BIOC` | Cortex Cloud Code — instruction-injection in tool description detected |

### Run it

```bash
# Pull mode — Go beacon agent polls SimCore for this scenario
./bin/cortexsim-agent --server http://localhost:8888 --scenario SIM-KOI-001

# Push mode — generate a self-contained bundle
curl -X POST http://localhost:8888/api/runs \
  -H "Content-Type: application/json" \
  -d '{"scenario_id":"SIM-KOI-001","mode":"push"}'
# then download the generated bundle and execute on the target
```

### Related

- Plane overview: [[Plane-KOI]]
- ATT&CK coverage: [[ATT-CK-Coverage]]
- Validation workflow: [[Validation-Workflow]]

---

<sub>Author: scenario YAML <code>last_updated</code> field. To modify this page, edit <a href="https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/koi/sim-koi-001-typosquat-mcp-server.yml"><code>scenarios/koi/sim-koi-001-typosquat-mcp-server.yml</code></a> and resync the wiki.</sub>
