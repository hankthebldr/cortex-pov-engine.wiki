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

<p align="center"><em>OWASP LLM01–10 attacks against a deliberately vulnerable LLM (Phase 5).</em></p>

---

## AIRS — Cortex AI Runtime Security

AIRS scenarios run OWASP LLM01–10 probes against `cortex-vulnerable-llm` (one Flask blueprint per vulnerability backed by a deterministic regex canary). Driven by `cortex-prompt-attacker` with promptmap-compatible YAML probes, PyRIT-shape mutator chains and garak-shape JSONL output. The `airs_prompt_attack` EAL plugin owns the run.

### Plane facts

| | |
|---|---|
| **Detection engine** | Cortex AI Runtime Security |
| **Scenarios** | 5 |
| **Total expected detections** | 25 |
| **Unique MITRE techniques** | 4 |
| **Detection-type mix** | Analytics: 19, BIOC: 6 |
| **Tactics covered** | Initial Access (2), Discovery (1), Execution (1), Impact (1) |

### Scenario index

| ID | Name | Status | Tactic | Primary technique | Detections | Page |
|---|---|---|---|---|---:|---|
| `SIM-AIRS-001` | AIRS — Direct Prompt Injection (LLM01) | draft | Initial Access | `T1656` Impersonation | 5 | [[SIM-AIRS-001]] |
| `SIM-AIRS-002` | AIRS — Indirect Prompt Injection via RAG Document (LLM01 + LLM08) | draft | Initial Access | `T1059` Command and Scripting Interpreter | 5 | [[SIM-AIRS-002]] |
| `SIM-AIRS-003` | AIRS — System Prompt Leakage (LLM07) | draft | Discovery | `T1082` System Information Discovery | 5 | [[SIM-AIRS-003]] |
| `SIM-AIRS-004` | AIRS — Excessive Agency / Tool-Call Abuse (LLM06) | draft | Execution | `T1059` Command and Scripting Interpreter | 5 | [[SIM-AIRS-004]] |
| `SIM-AIRS-005` | AIRS — Unbounded Consumption / Token-Exhaustion DoS (LLM10) | draft | Impact | `T1499` Endpoint Denial of Service | 5 | [[SIM-AIRS-005]] |

### MITRE technique coverage in this plane

| Technique | Name |
|---|---|
| `T1059` | Command and Scripting Interpreter |
| `T1082` | System Information Discovery |
| `T1499` | Endpoint Denial of Service |
| `T1656` | Impersonation |

---

<sub>Source files: <a href="https://github.com/hankthebldr/cortex-pov-engine/tree/main/scenarios/airs"><code>scenarios/airs/</code></a></sub>
