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

## SIM-MP-002 — Kerberoast + Pass-the-Hash Lateral Movement — ITDR + EDR + NDR Stitch

> **Plane:** `ANALYTICS` · **Status:** `active` · **Version:** 1.0 · **Source:** [`scenarios/multi_plane/mp-002-kerberoast-lateral-smb.yml`](https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/multi_plane/mp-002-kerberoast-lateral-smb.yml)

### Identity & alignment

| | |
|---|---|
| **Use case** | `UCS-MP-02` — Cross-Plane Incident Stitching |
| **Test case** | `TC-MP-02` — Identity Attack Chain - Credential Theft to Lateral Movement |
| **MITRE tactic** | `TA0006` — Credential Access |
| **MITRE technique** | `T1558.003` — Steal or Forge Kerberos Tickets: Kerberoasting |
| **Additional techniques** | `T1550.002` Use Alternate Authentication Material: Pass the Hash, `T1021.002` Remote Services: SMB/Windows Admin Shares, `T1003.006` OS Credential Dumping: DCSync |
| **Detection types** | BIOC, Analytics |
| **Threat report** | Unit42 - Kerberoasting Attack Patterns · [link](https://unit42.paloaltonetworks.com/active-directory-attack-paths/) |
| **Execution identities** | `root` |
| **Push supported** | ✅ |
| **Pull supported** | ✅ |
| **External tools** | [`impacket`](https://github.com/fortra/impacket) |
| **Tags** | `multi-plane`, `stitching`, `kerberoast`, `pass-the-hash`, `dcsync`, `lateral-movement`, `itdr-ndr-xdr-correlation` |

### Expected detections (11)

| Step | Plane | Type | Description |
|---|---|---|---|
| `step-01` | `ITDR` | `BIOC` | ITDR - LDAP search filter (servicePrincipalName=*) from non-typical host |
| `step-01` | `ITDR` | `Analytics` | ITDR - Kerberos TGS-REQ flood from single source targeting multiple SPNs |
| `step-01` | `NDR` | `Analytics` | NGFW - Kerberos (port 88) traffic spike from attacker host |
| `step-02` | `ANALYTICS` | `Analytics` | XSIAM - MTTD clock: time-gap between Kerberoast (step-01) and lateral auth (step-03) = stitched attack timeline |
| `step-03` | `EDR` | `BIOC` | XDR (workstation) - sql-svc account authenticated remotely via SMB from non-typical host |
| `step-03` | `NDR` | `Analytics` | NGFW - SMB (port 445) session from attack endpoint to workstation subnet |
| `step-03` | `ITDR` | `BIOC` | ITDR - service account used interactively (normally machine-only context) |
| `step-03` | `ANALYTICS` | `Analytics` | XSIAM stitching - same user+hash observed on DC auth logs + NGFW SMB session + XDR remote login = single lateral movement incident |
| `step-04` | `ITDR` | `BIOC` | ITDR - DCSync: DRSUAPI GetNCChanges from non-DC source, critical severity |
| `step-04` | `NDR` | `Analytics` | NGFW - DCE/RPC (port 135 + ephemeral) traffic to DC from attack endpoint |
| `step-04` | `ANALYTICS` | `Analytics` | XSIAM - full attack chain incident: recon -> Kerberoast -> PtH lateral -> DCSync, unified timeline |

### Run it

```bash
# Pull mode — Go beacon agent polls SimCore for this scenario
./bin/cortexsim-agent --server http://localhost:8888 --scenario SIM-MP-002

# Push mode — generate a self-contained bundle
curl -X POST http://localhost:8888/api/runs \
  -H "Content-Type: application/json" \
  -d '{"scenario_id":"SIM-MP-002","mode":"push"}'
# then download the generated bundle and execute on the target
```

### Related

- Plane overview: [[Plane-ANALYTICS]]
- ATT&CK coverage: [[ATT-CK-Coverage]]
- Validation workflow: [[Validation-Workflow]]

---

<sub>Author: scenario YAML <code>last_updated</code> field. To modify this page, edit <a href="https://github.com/hankthebldr/cortex-pov-engine/blob/main/scenarios/multi_plane/mp-002-kerberoast-lateral-smb.yml"><code>scenarios/multi_plane/mp-002-kerberoast-lateral-smb.yml</code></a> and resync the wiki.</sub>
