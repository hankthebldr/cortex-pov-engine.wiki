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

<p align="center"><em>Three-tier system overview.</em></p>

---

## Tiers

```mermaid
flowchart TB
  subgraph SimCore["SimCore (FastAPI, port 8888)"]
    A[Scenario loader] --> B[(SQLite: runs + results)]
    A --> C[Orchestrator]
    C --> D[Push generator]
    C --> E[Pull task queue]
    C --> F[POV report generator]
    G[EAL plugins] --> H[LLM egress / browser / agentic / network]
  end
  subgraph Agent["cortexsim-agent (Go, pull mode)"]
    I[Beacon loop] --> J[Identity harness]
    J --> K[Step executor]
  end
  subgraph UI["React UI (Vite, dev :5173)"]
    L[Plane selector] --> M[Scenario browser]
    M --> N[Run launcher]
    N --> O[Results validator]
    O --> P[MITRE heatmap]
  end
  subgraph Target["Customer target host"]
    Q[Service accounts] --> R[Real tooling]
  end
  subgraph Cortex["Customer Cortex tenant"]
    S[XDR / XSIAM / Cloud / AI / Browser]
  end

  N -- POST /api/runs --> C
  E -- task envelope --> I
  D -- bundle.tar.gz --> Target
  K --> R
  H --> R
  R --> S
  S -. signals .-> S
  O -- PUT /api/results/{id}/validate --> B
  F -- markdown + navigator JSON --> O
```

## Code layout

```
core/
├── main.py                 # FastAPI app entry + lifespan
├── config.py               # Pydantic Settings from env
├── database.py             # async SQLAlchemy (SQLite)
├── models.py               # ORM: Scenario, Run, Result, Agent, ToolInstance
├── content_loader.py       # merges /opt/cortexsim/content/installed.json into registry
├── api/                    # FastAPI routers (scenarios, runs, results, tools, agents, mitre, infra)
├── engine/                 # scenario_loader, orchestrator, push_generator, uctc_mapper, infra_generator
├── eal_simulator/          # Egress Abstraction Layer + plugins
├── tools/                  # registry + instantiator (subprocess lifecycle)
└── planes/                 # per-plane modules: edr, cdr, ndr, itdr, cloud_app, analytics

agent/                      # Go beacon, stdlib only
ui/src/                     # React SPA
infra/modules/{provider}/   # Terraform modules
scenarios/                  # YAML scenarios (source of truth for this wiki)
sources/                    # Submodules + plane validators
```

See [[Installation]] for bring-up and [[Validation-Workflow]] for the runtime flow.
