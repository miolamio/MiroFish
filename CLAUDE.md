# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

MiroFish is a multi-agent swarm intelligence prediction engine. It simulates thousands of AI agents on social platforms (Twitter/Reddit via OASIS) to predict outcomes from seed data (news, policy docs, financial signals, novels). The system uses Zep Cloud for knowledge graph storage (GraphRAG) and any OpenAI-compatible LLM for agent reasoning.

## Commands

```bash
# Full setup (Node + Python dependencies)
npm run setup:all

# Start both frontend and backend in parallel
npm run dev

# Start individually
npm run backend          # Flask on :5001 (cd backend && uv run python run.py)
npm run frontend         # Vite on :3000

# Build frontend for production
npm run build
```

There is no test suite and no lint/format tooling. The only pytest-collectable file is a manual check script:

```bash
cd backend && uv run pytest scripts/test_profile_format.py
```

## Architecture

**Monorepo with two apps:**

- `frontend/` — Vue 3 + Vite (port 3000). Vite proxies `/api` to :5001, but the axios client (`frontend/src/api/index.js`) calls `VITE_API_BASE_URL` or `http://localhost:5001` directly, with a 5-minute timeout.
- `backend/` — Flask (port 5001), Python 3.11+, managed with `uv`

### Backend Structure

Flask app factory in `backend/app/__init__.py`. Three blueprint modules under `backend/app/api/`:

| Blueprint | Prefix | Responsibility |
|-----------|--------|----------------|
| `graph` | `/api/graph` | Project CRUD, file upload (pdf/md/txt), ontology generation, Zep graph building |
| `simulation` | `/api/simulation` | OASIS agent config generation, simulation lifecycle (start/pause/stop/status) |
| `report` | `/api/report` | ReportAgent with LLM tool-calling, report generation, interactive chat |

Core services in `backend/app/services/`:
- `simulation_manager.py` / `simulation_runner.py` — Prepare simulations and launch them as subprocesses (see below)
- `simulation_config_generator.py` / `oasis_profile_generator.py` — LLM-generated simulation config and agent personas
- `zep_tools.py` — Zep Cloud queries exposed as tools for the ReportAgent's function-calling
- `zep_entity_reader.py` / `zep_graph_memory_updater.py` — Read entities from the graph; write simulation activity back into Zep
- `report_agent.py` — `ReportAgent` (outline → sections, tool calls + reflection) and `ReportManager` (persistence)
- `graph_builder.py` / `ontology_generator.py` — Zep graph construction from documents, LLM ontology schemas

State managers in `backend/app/models/`: `ProjectManager` (JSON-persisted projects) and `TaskManager` (async task tracking for ontology/graph building).

### Simulation process model

Simulations do not run inside Flask. `SimulationRunner` spawns `backend/scripts/run_parallel_simulation.py` (or `run_twitter_simulation.py` / `run_reddit_simulation.py`) via `subprocess.Popen`. Flask controls the running process through file-based IPC (`simulation_ipc.py`): it writes JSON commands to `<sim_dir>/ipc_commands/`, the script polls them and writes results to `<sim_dir>/ipc_responses/`. Changes to the simulation protocol must be made on both sides (service + script).

### Persisted data

Everything lives under `backend/uploads/` (Docker volume): `projects/`, `reports/`, `simulations/sim_<id>/`. A simulation dir holds `simulation_config.json`, `state.json`, `run_state.json`, `env_status.json`, profiles (`twitter_profiles.csv`, `reddit_profiles.json`), per-platform SQLite DBs (`twitter_simulation.db`, `reddit_simulation.db`), action logs and `simulation.log`.

### Frontend Structure

Vue 3 Composition API (`<script setup>`). Routes (`frontend/src/router/index.js`): `/`, `/process/:projectId`, `/simulation/:simulationId`, `/simulation/:simulationId/start`, `/report/:reportId`, `/interaction/:reportId`.

The workflow is five step components in `frontend/src/components/`, spread across those views:
1. **Step1GraphBuild** — Upload documents, generate ontology, build knowledge graph
2. **Step2EnvSetup** — Extract entities, generate agent profiles, configure OASIS
3. **Step3Simulation** — Run parallel Twitter/Reddit simulations, monitor rounds
4. **Step4Report** — Generate analysis report via ReportAgent
5. **Step5Interaction** — Chat with individual agents or the ReportAgent

API client layer in `frontend/src/api/`. Graph visualization uses D3.js (`GraphPanel.vue`).

### Data Flow

Upload → LLM ontology extraction → Zep knowledge graph → OASIS agent generation → Parallel social simulation (activity written back to Zep) → ReportAgent analysis (queries Zep + simulation data) → Interactive chat

## Environment

Copy `.env.example` to `.env` at project root; `backend/app/config.py` loads it with python-dotenv (`override=True`). Required keys:
- `LLM_API_KEY` / `LLM_BASE_URL` / `LLM_MODEL_NAME` — Any OpenAI-compatible API (`.env.example` suggests Alibaba qwen-plus; code default is `gpt-4o-mini`)
- `ZEP_API_KEY` — Zep Cloud for knowledge graph/memory

Optional tuning: `OASIS_DEFAULT_MAX_ROUNDS`, `REPORT_AGENT_MAX_TOOL_CALLS`, `REPORT_AGENT_MAX_REFLECTION_ROUNDS`, `REPORT_AGENT_TEMPERATURE`. Optional `LLM_BOOST_*` keys are read only by `scripts/run_parallel_simulation.py` (secondary LLM for the simulation); omit them entirely when unused.

## Key Dependencies

- **camel-oasis** (0.2.5) + **camel-ai** (0.2.78) — Multi-agent social simulation engine (pinned)
- **zep-cloud** (3.13.0) — Knowledge graph storage with GraphRAG (pinned)
- **openai** — LLM client (OpenAI SDK format, works with any compatible provider)
- **PyMuPDF** — PDF parsing

## Notes

- All code, comments, logs and UI text are in English (translated from the Chinese upstream `666ghj/MiroFish`). `JSON_AS_ASCII = False` remains so non-ASCII content renders in API responses.
- Simulation is token- and resource-intensive; start with < 40 rounds for testing
- Docker: single-stage `python:3.11` image with Node from apt, runs `npm run dev`; `docker-compose.yml` pulls `ghcr.io/666ghj/mirofish:latest`; `.github/workflows/docker-image.yml` builds the image
