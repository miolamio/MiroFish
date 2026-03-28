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
npm run backend          # Flask on :5001
npm run frontend         # Vite on :3000

# Build frontend for production
npm run build

# Backend only (with uv)
cd backend && uv run python run.py

# Run backend tests
cd backend && uv run pytest
```

## Architecture

**Monorepo with two apps:**

- `frontend/` — Vue 3 + Vite (port 3000), proxies `/api` to backend
- `backend/` — Flask (port 5001), Python 3.11+, managed with `uv`

### Backend Structure

Flask app factory in `backend/app/__init__.py`. Three blueprint modules under `backend/app/api/`:

| Blueprint | Prefix | Responsibility |
|-----------|--------|----------------|
| `graph` | `/api/graph` | Project CRUD, file upload (pdf/md/txt), ontology generation, Zep graph building |
| `simulation` | `/api/simulation` | OASIS agent config generation, simulation lifecycle (start/pause/stop/status) |
| `report` | `/api/report` | ReportAgent with LLM tool-calling, report generation, interactive chat |

Core services in `backend/app/services/`:
- `simulation_manager.py` / `simulation_runner.py` — Run dual-platform (Twitter+Reddit) OASIS simulations in subprocesses
- `zep_tools.py` — Zep Cloud integration, report tool definitions for LLM function-calling
- `report_agent.py` — ReflectiveToolAgent: LLM agent loop with tool calls and reflection
- `graph_builder.py` — Builds knowledge graphs in Zep from uploaded documents
- `ontology_generator.py` — LLM-generated entity/relationship schemas from text
- `oasis_profile_generator.py` — Generates agent personas for simulation
- `simulation_ipc.py` — Inter-process communication for simulation control

State managers in `backend/app/models/`:
- `ProjectManager` — JSON-persisted project state in `backend/uploads/`
- `TaskManager` — Tracks async tasks (ontology gen, graph building)

### Frontend Structure

Vue 3 Composition API (`<script setup>`). Router in `frontend/src/router/index.js`.

The main workflow is a 5-step process accessed via `/process/:projectId`:
1. **Step1GraphBuild** — Upload documents, generate ontology, build knowledge graph
2. **Step2EnvSetup** — Extract entities, generate agent profiles, configure OASIS
3. **Step3Simulation** — Run parallel Twitter/Reddit simulations, monitor rounds
4. **Step4Report** — Generate analysis report via ReportAgent with tool-calling
5. **Step5Interaction** — Chat with individual agents or the ReportAgent

API client layer in `frontend/src/api/`. Visualization uses D3.js (`GraphPanel.vue`).

### Data Flow

Upload → LLM ontology extraction → Zep knowledge graph → OASIS agent generation → Parallel social simulation → ReportAgent analysis (queries Zep + simulation data) → Interactive chat

## Environment

Copy `.env.example` to `.env` at project root. Required keys:
- `LLM_API_KEY` / `LLM_BASE_URL` / `LLM_MODEL_NAME` — Any OpenAI-compatible API (default recommends Alibaba qwen-plus)
- `ZEP_API_KEY` — Zep Cloud for knowledge graph/memory

Optional `LLM_BOOST_*` keys for a faster secondary LLM. Config loaded in `backend/app/config.py` via python-dotenv from project root `.env`.

## Key Dependencies

- **camel-oasis** (0.2.5) + **camel-ai** (0.2.78) — Multi-agent social simulation engine
- **zep-cloud** (3.13.0) — Knowledge graph storage with GraphRAG
- **openai** — LLM client (OpenAI SDK format, works with any compatible provider)
- **PyMuPDF** — PDF parsing

## Notes

- English is the primary language for documentation; Chinese may still appear in code comments, logs, and UI text
- `JSON_AS_ASCII = False` is set so Chinese renders properly in API responses
- Simulation is resource-intensive; start with < 40 rounds for testing
- Backend uploads persist in `backend/uploads/` (mounted as Docker volume in production)
- No linting or formatting tools are configured
- Docker build uses multi-stage: Python 3.11 base + Node 18, served via `npm run dev`
