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

<p align="center"><em>Bring up the full stack: SimCore + agent + UI.</em></p>

---

## Three paths

| Path | When to pick it |
|---|---|
| **`./install.sh` bootstrap** | Linux jumpbox, full provisioning incl. Go + Rust + React builds. |
| **Docker Compose only** | Already have Docker; just want SimCore + UI up. |
| **From source** | Active development on SimCore or scenarios. |

### Docker Compose (recommended)

```bash
docker compose up -d --build           # build + start SimCore on :8888
docker compose logs -f simcore         # tail logs
docker compose down                    # stop (preserves data)
```

UI is served by SimCore's static mount at `http://localhost:8888/`. API docs at `/docs`.

### Local dev (Python 3.11)

```bash
python3.11 -m venv .venv && source .venv/bin/activate
pip install -r core/requirements.txt
cd core
CORTEXSIM_ENV=development CORTEXSIM_BASE_DIR=$(pwd)/.. \
  uvicorn main:app --host 0.0.0.0 --port 8888 --reload
```

### React UI (Vite dev server with hot reload)

```bash
cd ui
npm install
npm run dev          # http://localhost:5173 — proxies /api to :8888
npm run build        # production bundle into ui/dist/
cp -r ui/dist/* core/static/   # serve from SimCore
```

### Go beacon agent

```bash
cd agent
go build -o ../bin/cortexsim-agent .
./bin/cortexsim-agent --server http://localhost:8888 --id my-jumpbox --interval 10
```

Go 1.21+. Stdlib only — no external deps.

### Rust tools (signalbench, ackbarx, xdrtop)

```bash
cd sources/signalbench && cargo build --release
cd sources/ackbarx     && cargo build --release
cd sources/xdrtop      && cargo build --release
```

## Environment variables

| Variable | Default | Purpose |
|---|---|---|
| `CORTEXSIM_PORT` | `8888` | SimCore HTTP port |
| `CORTEXSIM_ENV` | `production` | `production` or `development` (enables reload, verbose logs) |
| `CORTEXSIM_BASE_DIR` | `/opt/cortexsim` | Where scenarios + content live |
| `CORTEXSIM_C2_URL` | unset | KOI artifact-pack staging host. **Required** for live agentic egress |

## Health check

```bash
curl -s http://localhost:8888/api/health | jq
# {"status": "ok", "scenarios_loaded": 39, "tools": [...], "db": "ok"}
```

If `scenarios_loaded` is less than 39, the loader rejected one or more YAMLs — check `docker compose logs simcore | grep ERROR`.
