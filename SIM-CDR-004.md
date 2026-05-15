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

## SIM-CDR-004 — Kubernetes Lateral Movement and Persistence

> **Plane:** `CDR` · **Status:** `active` · **Version:** 1.0 · **Source:** [`scenarios/cdr/cdr-004-k8s-lateral.yml`](https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/cdr/cdr-004-k8s-lateral.yml)

### Identity & alignment

| | |
|---|---|
| **Use case** | `UCS-CDR-04` — Kubernetes Lateral Movement Detection |
| **Test case** | `TC-CDR-04` — kubectl Abuse and CronJob Persistence |
| **MITRE tactic** | `TA0008` — Lateral Movement |
| **MITRE technique** | `T1021.001` — Remote Services: SSH |
| **Additional techniques** | `T1053.005` Scheduled Task/Job: Cron, `T1552.001` Unsecured Credentials: Credentials In Files |
| **Detection types** | BIOC, Analytics |
| **Threat report** | Unit42 - Attackers Are Increasingly Targeting Kubernetes · [link](https://unit42.paloaltonetworks.com/attackers-are-increasingly-targeting-kubernetes/) |
| **Execution identities** | `container-runtime`, `node` |
| **Push supported** | ✅ |
| **Pull supported** | ✅ |
| **External tools** | [`kubectl`](https://kubernetes.io/docs/tasks/tools/) |
| **Tags** | `kubernetes`, `lateral-movement`, `kubectl-abuse`, `service-account-theft`, `cronjob-persistence`, `k8s-rbac`, `cloud-native` |

### Expected detections (10)

| Step | Plane | Type | Description |
|---|---|---|---|
| `step-01` | `CDR` | `BIOC` | Kubernetes API server enumeration from within pod using mounted service account token |
| `step-01` | `CDR` | `Analytics` | Service account token used for API server discovery — anomalous cluster enumeration behavior |
| `step-02` | `CDR` | `BIOC` | Service account token read and copied — Kubernetes credential theft from mounted secret volume |
| `step-02` | `CDR` | `Analytics` | Sensitive Kubernetes credential file access pattern — token exfiltration to /tmp staging directory |
| `step-03` | `CDR` | `BIOC` | kubectl --all-namespaces enumeration from within pod — cross-namespace discovery using stolen token |
| `step-03` | `CDR` | `Analytics` | Cluster-wide pod discovery via kubectl in container — lateral movement reconnaissance pattern |
| `step-04` | `CDR` | `BIOC` | kubectl exec into pod in different namespace — lateral movement via Kubernetes API (high fidelity CDR BIOC) |
| `step-04` | `CDR` | `Analytics` | Cross-namespace pod exec from compromised container — Kubernetes lateral movement chain detected |
| `step-05` | `CDR` | `BIOC` | Kubernetes CronJob creation via kubectl — scheduled task persistence mechanism in cluster |
| `step-05` | `CDR` | `Analytics` | CronJob creation anomaly — new batch workload created from compromised pod context, cross-namespace pattern |

### Run it

```bash
# Pull mode — Go beacon agent polls SimCore for this scenario
./bin/cortexsim-agent --server http://localhost:8888 --scenario SIM-CDR-004

# Push mode — generate a self-contained bundle
curl -X POST http://localhost:8888/api/runs \
  -H "Content-Type: application/json" \
  -d '{"scenario_id":"SIM-CDR-004","mode":"push"}'
# then download the generated bundle and execute on the target
```

### Related

- Plane overview: [[Plane-CDR]]
- ATT&CK coverage: [[ATT-CK-Coverage]]
- Validation workflow: [[Validation-Workflow]]

---

<sub>Author: scenario YAML <code>last_updated</code> field. To modify this page, edit <a href="https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/cdr/cdr-004-k8s-lateral.yml"><code>scenarios/cdr/cdr-004-k8s-lateral.yml</code></a> and resync the wiki.</sub>
