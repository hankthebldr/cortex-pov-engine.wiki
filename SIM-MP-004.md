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

## SIM-MP-004 — APT29 Cloud Credential Theft → Lateral → Exfil

> **Plane:** `ANALYTICS` · **Status:** `active` · **Version:** 1.0 · **Source:** [`scenarios/multi_plane/mp-004-apt29-cloud-cred-theft.yml`](https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/multi_plane/mp-004-apt29-cloud-cred-theft.yml)

### Identity & alignment

| | |
|---|---|
| **Use case** | `UCS-MP-04` — Hybrid Cloud Credential Theft Stitching |
| **Test case** | `TC-MP-04` — Endpoint Cred Dump → Cloud API Abuse → S3 Exfil Correlation |
| **MITRE tactic** | `TA0006` — Credential Access |
| **MITRE technique** | `T1552.001` — Unsecured Credentials: Credentials In Files |
| **Additional techniques** | `T1059.004` Command and Scripting Interpreter: Unix Shell, `T1078.004` Valid Accounts: Cloud Accounts, `T1580` Cloud Infrastructure Discovery, `T1530` Data from Cloud Storage, `T1537` Transfer Data to Cloud Account |
| **Detection types** | Analytics, BIOC, IOC |
| **Threat report** | Unit42 - Cloudy With A Chance Of APT29 (Midnight Blizzard Cloud TTPs) · [link](https://unit42.paloaltonetworks.com/russia-apt29-cozy-bear-midnight-blizzard/) |
| **Execution identities** | `www-data`, `root` |
| **Push supported** | ✅ |
| **Pull supported** | ✅ |
| **External tools** | [`awscli`](https://aws.amazon.com/cli/), [`stratus`](https://github.com/datadog/stratus-red-team) |
| **Tags** | `multi-plane`, `stitching`, `apt29`, `cloud-cred-theft`, `aws`, `cdr-edr-correlation`, `hybrid-kill-chain` |

### Expected detections (12)

| Step | Plane | Type | Description |
|---|---|---|---|
| `step-01` | `EDR` | `BIOC` | XDR — recursive credential-pattern grep from non-interactive service account |
| `step-01` | `EDR` | `Analytics` | XDR — www-data traversing /home and /root (unusual access pattern) |
| `step-02` | `EDR` | `BIOC` | XDR — aws cli invoked by www-data with inline access-key env vars |
| `step-02` | `CLOUD_APP` | `Analytics` | CDR — CloudTrail sts:GetCallerIdentity from unenrolled source IP |
| `step-02` | `ANALYTICS` | `Analytics` | XSIAM stitching — endpoint process event + cloud audit event sharing principal within 60s window → single incident |
| `step-03` | `CLOUD_APP` | `BIOC` | CDR — multi-service describe/list burst (EC2+IAM+S3) from single principal in <30s |
| `step-03` | `CLOUD_APP` | `Analytics` | CDR — UEBA deviation: principal performing first-time broad discovery pattern |
| `step-04` | `CLOUD_APP` | `BIOC` | CDR — GetBucketAcl + ListObjects on sensitivity-tagged bucket by unauthorized principal |
| `step-04` | `ANALYTICS` | `IOC` | XSIAM — IOC match on bucket name from watchlist cross-referenced with discovery burst from step-03 |
| `step-05` | `CLOUD_APP` | `BIOC` | CDR — S3 CopyObject to non-owned destination account/bucket |
| `step-05` | `CLOUD_APP` | `Analytics` | CDR — data egress volume anomaly from sensitivity-tagged source |
| `step-05` | `ANALYTICS` | `Analytics` | XSIAM — final stitched incident: cred-dump (EDR) → cloud pivot (CDR) → enumeration → collection → exfil, all under one story |

### Run it

```bash
# Pull mode — Go beacon agent polls SimCore for this scenario
./bin/cortexsim-agent --server http://localhost:8888 --scenario SIM-MP-004

# Push mode — generate a self-contained bundle
curl -X POST http://localhost:8888/api/runs \
  -H "Content-Type: application/json" \
  -d '{"scenario_id":"SIM-MP-004","mode":"push"}'
# then download the generated bundle and execute on the target
```

### Related

- Plane overview: [[Plane-ANALYTICS]]
- ATT&CK coverage: [[ATT-CK-Coverage]]
- Validation workflow: [[Validation-Workflow]]

---

<sub>Author: scenario YAML <code>last_updated</code> field. To modify this page, edit <a href="https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/multi_plane/mp-004-apt29-cloud-cred-theft.yml"><code>scenarios/multi_plane/mp-004-apt29-cloud-cred-theft.yml</code></a> and resync the wiki.</sub>
