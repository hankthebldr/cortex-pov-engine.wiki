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

<p align="center"><em>MCP servers, malicious skills, IDE extensions and PyPI backdoors.</em></p>

---

## KOI — Agentic Endpoint & Supply-chain

KOI scenarios validate detection of malicious agentic content — typosquat MCP servers, tool-response prompt injection, backdoored PyPI packages, VS Code extensions reading `~/.aws/credentials`, Claude skills with hidden override instructions. The artifact pack `cortex-malicious-agentic-pack` ships the static tree; the `agentic_egress` EAL plugin tarballs it and POSTs against an authorised staging host so the NGFW + agentic plane see the egress shape. All real side-effects gate on `CORTEXSIM_C2_URL`.

### Plane facts

| | |
|---|---|
| **Detection engine** | KOI (agentic-endpoint plane) |
| **Scenarios** | 5 |
| **Total expected detections** | 29 |
| **Unique MITRE techniques** | 6 |
| **Detection-type mix** | Analytics: 21, BIOC: 8 |
| **Tactics covered** | Initial Access (4), Persistence (1) |

### Scenario index

| ID | Name | Status | Tactic | Primary technique | Detections | Page |
|---|---|---|---|---|---:|---|
| `SIM-KOI-001` | KOI — Claude Desktop Installs Typosquat MCP Server | draft | Initial Access | `T1195` Supply Chain Compromise | 6 | [[SIM-KOI-001]] |
| `SIM-KOI-002` | KOI — Hidden Prompt Injection in MCP Tool Response | draft | Initial Access | `T1059` Command and Scripting Interpreter | 5 | [[SIM-KOI-002]] |
| `SIM-KOI-003` | KOI — Backdoored PyPI Package Consumed by Agent | draft | Initial Access | `T1195.002` Compromise Software Supply Chain | 6 | [[SIM-KOI-003]] |
| `SIM-KOI-004` | KOI — Malicious VS Code Extension Permission Escalation | draft | Persistence | `T1176` Browser Extensions | 6 | [[SIM-KOI-004]] |
| `SIM-KOI-005` | KOI — Malicious Claude Skill With Hidden Instructions | draft | Initial Access | `T1656` Impersonation | 6 | [[SIM-KOI-005]] |

### MITRE technique coverage in this plane

| Technique | Name |
|---|---|
| `T1059` | Command and Scripting Interpreter |
| `T1059.006` | Python |
| `T1176` | Browser Extensions |
| `T1195` | Supply Chain Compromise |
| `T1195.002` | Compromise Software Supply Chain |
| `T1656` | Impersonation |

---

<sub>Source files: <a href="https://github.com/hankthebldr/cortex-pov-engine/tree/main/scenarios/koi"><code>scenarios/koi/</code></a></sub>
