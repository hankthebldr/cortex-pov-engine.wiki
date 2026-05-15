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

<p align="center"><em>Navigator JSON layer schema and usage.</em></p>

---

## What this page covers

CortexSim's Phase 8 export endpoint produces a [MITRE ATT&CK Navigator](https://mitre-attack.github.io/attack-navigator/) layer JSON. This page documents the export format so you can integrate it with your customer's existing coverage dashboards.

## Endpoint

```http
GET /api/runs/{run_id}/report?format=navigator
```

Returns `application/json`. Layer version: `4.5`. Domain: `enterprise-attack`.

## Schema

```json
{
  "name": "CortexSim Run <run_id>",
  "versions": { "attack": "14", "navigator": "4.9.1", "layer": "4.5" },
  "domain": "enterprise-attack",
  "description": "Detections observed in scenario run <run_id> at <timestamp>.",
  "techniques": [
    {
      "techniqueID": "T1059.004",
      "score": 100,
      "comment": "SIM-EDR-001 step-03 — observed at 2026-05-15T14:32:09Z (MTTD: 8s)",
      "color": "#00E87B"
    }
  ],
  "gradient": {
    "colors": ["#FA582D", "#FFC500", "#00E87B"],
    "minValue": 0,
    "maxValue": 100
  }
}
```

## Scoring rules

| Score | Colour | Meaning |
|---|---|---|
| `100` | green `#00E87B` | Expected detection was observed in this run. |
| `50` | amber `#FFC500` | Expected detection was seeded but never marked observed. |
| `0` | red `#FA582D` | Technique exercised by no scenario in this run. |

## Aggregate across multiple runs

```bash
# Aggregate the last 30 days of runs into one layer
curl -s "http://localhost:8888/api/mitre/coverage?days=30&format=navigator" \
  > cortexsim-30day-coverage.json
```

The aggregate endpoint applies `MAX(score)` per technique across the window — green wins over amber wins over red.
