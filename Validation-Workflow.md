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

<p align="center"><em>End-to-end walkthrough of a CortexSim validation pass — from scenario selection to POV report export.</em></p>

---

## The closed loop

```mermaid
sequenceDiagram
  autonumber
  participant DC as Domain Consultant
  participant UI as React UI
  participant SC as SimCore (FastAPI)
  participant AG as cortexsim-agent
  participant TG as Target host
  participant CX as Cortex tenant

  DC->>UI: Pick plane → pick scenario → choose mode
  UI->>SC: POST /api/runs {scenario_id, mode}
  SC->>SC: Auto-seed Result rows from expected_detections
  alt pull mode
    AG->>SC: Poll /api/agent/tasks
    SC-->>AG: Task envelope (steps, identity harness, tools)
    AG->>TG: Execute step under identity (runuser / sudo -u)
    TG->>CX: Signal lands (process / DNS / HTTP / API egress)
  else push mode
    SC->>DC: Download bash bundle (tar.gz)
    DC->>TG: Execute bundle offline
    TG->>CX: Signal lands
  end
  Note over CX: Detection fires (BIOC / Analytics / IOC)
  DC->>UI: Mark Result row as observed
  UI->>SC: PUT /api/results/{id}/validate {observed_at}
  SC->>SC: Compute mttd_seconds = observed_at - executed_at
  DC->>UI: Export POV report
  UI->>SC: GET /api/runs/{id}/report?format=markdown
  SC-->>DC: Cortex-branded report + ATT&CK Navigator JSON
```

## Step-by-step

### 1. Select & launch

The UI's three-column layout (plane → scenario browser → tool status) is the canonical entry point. Scenarios load from disk at SimCore startup and are validated against the Pydantic schema; invalid YAMLs are rejected at startup, never silently skipped.

### 2. Result row auto-seeding

On Run creation, the orchestrator reads every `expected_detection` across every step and writes one `Result` row per expected detection. Each row is created with:

- `executed_at = step start time`
- `observed_at = NULL`
- `mttd_seconds = NULL`
- `status = "pending"`

This is the seed for the closed loop. Until a row is validated, it counts as a miss.

### 3. Execution

| Mode | What runs where |
|---|---|
| **Pull** | `cortexsim-agent` (Go binary) polls SimCore every N seconds. Receives a task envelope. Executes each step via the identity harness (`runuser -l`, `sudo -u`, `su -s /bin/bash`). Streams stdout/stderr back. |
| **Push** | SimCore generates a self-contained bash or K8s bundle. DC downloads, transfers to target, executes. Bundle includes dependency checks (`command -v`), identity wrappers, and idempotent cleanup. |

In both modes, **every command produces a realistic causality chain** because the identity harness preserves the parent service account context.

### 4. Signal lands in Cortex

This is the bit CortexSim does not own. The customer's existing Cortex tenant ingests the signal via:

- Cortex XDR agent (EDR plane)
- NGFW logs → Log Forwarder → XSIAM (NDR plane)
- Cortex Cloud runtime defender (CDR plane)
- AI Access / AI Runtime / Prisma Browser (AI / Browser planes)
- Custom HTTP push (KOI plane via `agentic_egress`)

### 5. Manual validation (today) → automated validation (Phase 9)

**Today** — the DC sits with the customer in the Cortex console, watches alerts fire, and marks Result rows as observed in the CortexSim UI. The UI compares expected vs observed and computes MTTD.

**Phase 9 (in design)** — CortexSim's new XSIAM Tenant Integration will programmatically query the tenant after each step, match alerts to scenario steps via correlation tags, and auto-mark the Result rows. The DC moves from clicker-of-checkboxes to reviewer-of-anomalies. See [[XSIAM-Integration]].

### 6. POV report export

Once results are validated:

```http
GET /api/runs/{id}/report?format=markdown
GET /api/runs/{id}/report?format=navigator
```

Produces:

- A Cortex-branded markdown report (executive summary + technical detail per scenario step).
- A MITRE ATT&CK Navigator JSON layer with green/amber/red scoring.
- A CSV of every Result row for spreadsheet pivoting.

This is the artifact the customer takes to their CISO. CortexSim's job is done.

## What "good" looks like

- ✅ Every expected detection observed within MTTD < 60s
- ✅ Stitching scenarios produce **one incident**, not N alerts
- ✅ Causality chain in XSIAM shows the harness's service-account parent
- ⚠️ Some BIOCs fire amber (low confidence) — tune correlation rule
- ❌ Expected detection never fires — file a Cortex content gap for `scenarios/<plane>/<id>.yml` step `<step_id>`
