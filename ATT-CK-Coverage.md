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

<p align="center"><em>Full MITRE ATT&CK tactic × technique coverage across every CortexSim scenario.</em></p>

---

## Coverage summary

| | |
|---|---|
| **Tactics covered** | 12 of 14 |
| **Unique techniques** | 55 |
| **Scenarios** | 39 |
| **Total expected detections** | 260 |

### Tactics not covered (by design)

- `TA0043` **Reconnaissance** — pre-engagement; not a runtime-detectable tactic on most planes.
- `TA0042` **Resource Development** — adversary infrastructure prep; mostly invisible to defender telemetry.

Both are tracked on the ASM (Attack Surface Management) plane, which CortexSim's IaC generator provisions but the scenario catalog does not yet exercise. Planned for Phase 10.

## Coverage by tactic

### Initial Access

**8 scenarios** · **8 techniques**

| Scenario | Plane | Technique(s) |
|---|---|---|
| [[SIM-AIACC-004]] | `AI_ACCESS` | `T1656`, `T1567` |
| [[SIM-AIRS-001]] | `AIRS` | `T1656` |
| [[SIM-AIRS-002]] | `AIRS` | `T1059`, `T1656` |
| [[SIM-BROWSER-002]] | `BROWSER` | `T1189`, `T1566` |
| [[SIM-KOI-001]] | `KOI` | `T1195`, `T1059` |
| [[SIM-KOI-002]] | `KOI` | `T1059`, `T1656` |
| [[SIM-KOI-003]] | `KOI` | `T1195.002`, `T1059.006` |
| [[SIM-KOI-005]] | `KOI` | `T1656`, `T1195` |

### Execution

**2 scenarios** · **5 techniques**

| Scenario | Plane | Technique(s) |
|---|---|---|
| [[SIM-AIRS-004]] | `AIRS` | `T1059`, `T1656` |
| [[SIM-CDR-005]] | `CDR` | `T1105`, `T1486`, `T1071.001` |

### Persistence

**3 scenarios** · **6 techniques**

| Scenario | Plane | Technique(s) |
|---|---|---|
| [[SIM-BROWSER-003]] | `BROWSER` | `T1176` |
| [[SIM-EDR-003]] | `EDR` | `T1053.003`, `T1136.001`, `T1543.002`, `T1098.004` |
| [[SIM-KOI-004]] | `KOI` | `T1176`, `T1195` |

### Privilege Escalation

**1 scenarios** · **2 techniques**

| Scenario | Plane | Technique(s) |
|---|---|---|
| [[SIM-CDR-003]] | `CDR` | `T1611`, `T1610` |

### Defense Evasion

**2 scenarios** · **6 techniques**

| Scenario | Plane | Technique(s) |
|---|---|---|
| [[SIM-AIACC-005]] | `AI_ACCESS` | `T1090`, `T1567` |
| [[SIM-EDR-004]] | `EDR` | `T1070.002`, `T1070.006`, `T1562.001`, `T1036.005` |

### Credential Access

**5 scenarios** · **14 techniques**

| Scenario | Plane | Technique(s) |
|---|---|---|
| [[SIM-AIACC-002]] | `AI_ACCESS` | `T1552`, `T1567` |
| [[SIM-BROWSER-001]] | `BROWSER` | `T1552` |
| [[SIM-EDR-001]] | `EDR` | `T1003.008`, `T1552.001`, `T1003` |
| [[SIM-MP-002]] | `ANALYTICS` | `T1558.003`, `T1550.002`, `T1021.002`, `T1003.006` |
| [[SIM-MP-004]] | `ANALYTICS` | `T1552.001`, `T1059.004`, `T1078.004`, `T1580`, `T1530`, `T1537` |

### Discovery

**3 scenarios** · **5 techniques**

| Scenario | Plane | Technique(s) |
|---|---|---|
| [[SIM-AIRS-003]] | `AIRS` | `T1082` |
| [[SIM-CDR-001]] | `CDR` | `T1613`, `T1082` |
| [[SIM-NDR-004]] | `NDR` | `T1046`, `T1018`, `T1021.002` |

### Lateral Movement

**2 scenarios** · **7 techniques**

| Scenario | Plane | Technique(s) |
|---|---|---|
| [[SIM-CDR-004]] | `CDR` | `T1021.001`, `T1053.005`, `T1552.001` |
| [[SIM-EDR-005]] | `EDR` | `T1021.004`, `T1046`, `T1572`, `T1018` |

### Collection

**1 scenarios** · **1 techniques**

| Scenario | Plane | Technique(s) |
|---|---|---|
| [[SIM-BROWSER-005]] | `BROWSER` | `T1113` |

### Command and Control

**3 scenarios** · **5 techniques**

| Scenario | Plane | Technique(s) |
|---|---|---|
| [[SIM-EDR-002]] | `EDR` | `T1059.004`, `T1071.001`, `T1059.006` |
| [[SIM-MP-001]] | `ANALYTICS` | `T1071.001`, `T1059.004`, `T1105` |
| [[SIM-NDR-001]] | `NDR` | `T1071.001`, `T1568` |

### Exfiltration

**6 scenarios** · **7 techniques**

| Scenario | Plane | Technique(s) |
|---|---|---|
| [[SIM-AIACC-001]] | `AI_ACCESS` | `T1567`, `T1041` |
| [[SIM-AIACC-003]] | `AI_ACCESS` | `T1567` |
| [[SIM-BROWSER-004]] | `BROWSER` | `T1567` |
| [[SIM-MP-003]] | `ANALYTICS` | `T1048.003`, `T1074.001`, `T1572`, `T1005` |
| [[SIM-NDR-002]] | `NDR` | `T1048.003`, `T1572` |
| [[SIM-NDR-005]] | `NDR` | `T1041`, `T1567` |

### Impact

**3 scenarios** · **3 techniques**

| Scenario | Plane | Technique(s) |
|---|---|---|
| [[SIM-AIRS-005]] | `AIRS` | `T1499` |
| [[SIM-CDR-002]] | `CDR` | `T1496`, `T1105` |
| [[SIM-NDR-003]] | `NDR` | `T1496` |

## Export for ATT&CK Navigator

CortexSim's Phase 8 report generator produces a Navigator-compatible JSON layer per run:

```bash
curl -s "http://localhost:8888/api/runs/{run_id}/report?format=navigator" \
  > cortexsim-coverage.json
# Drop into https://mitre-attack.github.io/attack-navigator/
```

The exported layer encodes:
- `score = 100` for every technique with at least one observed detection,
- `score = 50` for every technique with an expected-but-unobserved detection,
- `score = 0` for un-exercised techniques in the host matrix.

See [[ATT-CK-Navigator-Export]] for the full export schema.
