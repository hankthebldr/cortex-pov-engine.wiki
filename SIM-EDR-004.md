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

## SIM-EDR-004 — Defense Evasion — Log Tampering, Timestomping, and Process Hiding

> **Plane:** `EDR` · **Status:** `active` · **Version:** 1.0 · **Source:** [`scenarios/edr/edr-004-defense-evasion.yml`](https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/edr/edr-004-defense-evasion.yml)

### Identity & alignment

| | |
|---|---|
| **Use case** | `UCS-EDR-04` — Defense Evasion Detection |
| **Test case** | `TC-EDR-04` — Anti-Forensics and Log Tampering |
| **MITRE tactic** | `TA0005` — Defense Evasion |
| **MITRE technique** | `T1070.002` — Indicator Removal: Clear Linux or Mac System Logs |
| **Additional techniques** | `T1070.006` Indicator Removal: Timestomp, `T1562.001` Impair Defenses: Disable or Modify Tools, `T1036.005` Masquerading: Match Legitimate Name or Location |
| **Detection types** | BIOC, Analytics |
| **Threat report** | Unit42 - xHunt Campaign: Attacks on Kuwait Shipping and Transportation · [link](https://unit42.paloaltonetworks.com/xhunt-campaign-attacks-on-kuwait-shipping/) |
| **Execution identities** | `root`, `www-data`, `svc-backup` |
| **Push supported** | ✅ |
| **Pull supported** | ✅ |
| **External tools** | — |
| **Tags** | `defense-evasion`, `log-tampering`, `timestomping`, `masquerading`, `anti-forensics`, `endpoint-security` |

### Expected detections (10)

| Step | Plane | Type | Description |
|---|---|---|---|
| `step-01` | `EDR` | `BIOC` | Bash history clearing — HISTFILE manipulation and history -c execution detected |
| `step-01` | `EDR` | `Analytics` | Multiple history evasion commands in sequence — anti-forensics behavior pattern |
| `step-02` | `EDR` | `BIOC` | System log file access and truncation attempt — log tampering to hide intrusion evidence |
| `step-02` | `EDR` | `Analytics` | Auth.log and syslog access from non-syslog process — unauthorized log manipulation |
| `step-03` | `EDR` | `BIOC` | File timestamp modification via touch -t — timestomping to evade forensic analysis |
| `step-03` | `EDR` | `Analytics` | Timestamp manipulation using reference file (-r flag) — anti-forensics file metadata spoofing |
| `step-04` | `EDR` | `BIOC` | Binary copied and renamed to match kernel thread name — process masquerading as kworker |
| `step-04` | `EDR` | `Analytics` | Shell binary copied to /tmp with system process name — masquerading to evade process listing |
| `step-05` | `EDR` | `BIOC` | Security product enumeration — process search for EDR/AV agent names indicates evasion preparation |
| `step-05` | `EDR` | `Analytics` | Systematic security tool discovery via process listing — pre-evasion reconnaissance behavior |

### Run it

```bash
# Pull mode — Go beacon agent polls SimCore for this scenario
./bin/cortexsim-agent --server http://localhost:8888 --scenario SIM-EDR-004

# Push mode — generate a self-contained bundle
curl -X POST http://localhost:8888/api/runs \
  -H "Content-Type: application/json" \
  -d '{"scenario_id":"SIM-EDR-004","mode":"push"}'
# then download the generated bundle and execute on the target
```

### Related

- Plane overview: [[Plane-EDR]]
- ATT&CK coverage: [[ATT-CK-Coverage]]
- Validation workflow: [[Validation-Workflow]]

---

<sub>Author: scenario YAML <code>last_updated</code> field. To modify this page, edit <a href="https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/edr/edr-004-defense-evasion.yml"><code>scenarios/edr/edr-004-defense-evasion.yml</code></a> and resync the wiki.</sub>
