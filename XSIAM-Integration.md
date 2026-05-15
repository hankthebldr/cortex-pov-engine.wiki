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

<p align="center"><em>Phase 9 — Closed-loop validation against a real XSIAM tenant.</em></p>

---

> **Status:** 🚧 design in progress. This page will be filled in once Phase 9 ships.

## Why

Today the validation loop is open: CortexSim fires the signal, the DC sits in the Cortex console, and manually marks Result rows as observed. That works for a live demo but doesn't scale to overnight runs, regression sweeps, or automated POV regeneration.

Phase 9 closes the loop. CortexSim's new XSIAM tenant integration will:

1. Query the tenant after every step.
2. Match alerts to scenario steps via correlation tags.
3. Auto-mark Result rows as observed and compute MTTD per detection.
4. Surface unmatched alerts as "bonus" detections (or false positives, depending on the run's expected set).

## API surface (planned)

```http
POST /api/xsiam/tenants               # register a tenant (URL + auth)
GET  /api/xsiam/tenants               # list registered tenants
POST /api/xsiam/tenants/{id}/test     # health check
POST /api/runs/{id}/validate/auto     # query tenant, auto-mark Results
```

## Auth model

Standard XSIAM API key (advanced API key for stricter tenants). Stored encrypted in SimCore's secrets table. Header shape per Cortex docs:

```
Authorization: <api_key>
x-xdr-auth-id: <key_id>
```

## Detailed plan

See the Phase 9 design doc once published. The research and architecture work is tracked in this repo under [`docs/phase-9-xsiam-integration/`](https://github.com/hankthebldr/cortex-pov-engine/tree/main/docs/phase-9-xsiam-integration) (coming soon).
