# Full English Translation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Translate the entire MiroFish codebase from Chinese to English — all prompts, UI text, logs, comments, docstrings, error messages, config comments, and documentation.

**Architecture:** Systematic file-by-file translation, grouped by impact category. LLM prompts are the highest-risk area (affect simulation quality). UI strings are the most visible. Comments/docstrings are low-risk cosmetic changes. Each task is a self-contained commit.

**Tech Stack:** Vue 3 (frontend), Python/Flask (backend), Markdown (docs)

---

## Scope Summary

| Category | Files | Estimated strings |
|----------|-------|-------------------|
| LLM Prompts (backend) | 5 | ~15,000 chars of prompt engineering |
| Backend logs & error messages | 12 | ~100 messages |
| Backend docstrings & comments | 15 | ~150 items |
| Frontend UI text | 13 Vue components | ~460 strings |
| Config & build files | 6 | ~30 comments |
| Documentation (README, etc.) | 3 | Full documents |

---

## Task 1: LLM Prompts — Ontology Generator

**Why first:** LLM prompts directly control simulation quality. Ontology generation is the first step in the pipeline, so we start here.

**Files:**
- Modify: `backend/app/services/ontology_generator.py`

**Steps:**

1. Read the full file and identify all Chinese prompt strings (ONTOLOGY_SYSTEM_PROMPT, user prompt templates, JSON schema descriptions)
2. Translate all prompt constants and inline prompt strings to English, preserving the exact instruction structure and JSON format requirements
3. Translate all Chinese comments and docstrings in the same file
4. Commit: `refactor: translate ontology generator prompts and comments to English`

**Translation notes:**
- Preserve `{variable}` placeholders exactly
- Keep JSON keys in English (they likely already are)
- Maintain the same level of specificity in instructions — LLM prompts must be precise

---

## Task 2: LLM Prompts — Report Agent

**The largest prompt file (~2571 lines, ~6000+ chars of prompts).**

**Files:**
- Modify: `backend/app/services/report_agent.py`

**Steps:**

1. Read the full file and catalog all prompt constants: PLAN_SYSTEM_PROMPT, PLAN_USER_PROMPT_TEMPLATE, SECTION_SYSTEM_PROMPT_TEMPLATE, SECTION_USER_PROMPT_TEMPLATE, CHAT_SYSTEM_PROMPT_TEMPLATE, and all TOOL_DESC_* strings
2. Translate all prompt constants to English
3. Translate ReportLogger messages and all inline Chinese strings
4. Translate all comments and docstrings
5. Commit: `refactor: translate report agent prompts and comments to English`

**Translation notes:**
- Tool descriptions (TOOL_DESC_INSIGHT_FORGE, TOOL_DESC_PANORAMA_SEARCH, etc.) are user-facing via the report UI — keep them clear and descriptive
- ReportLogger stage names appear in frontend — ensure consistency with UI translation later

---

## Task 3: LLM Prompts — OASIS Profile Generator

**Files:**
- Modify: `backend/app/services/oasis_profile_generator.py`

**Steps:**

1. Read the full file and identify all prompt-building methods: `_build_individual_persona_prompt`, `_build_group_persona_prompt`, system prompts
2. Translate all prompt strings to English
3. Translate all Chinese comments, docstrings, and log messages
4. Commit: `refactor: translate OASIS profile generator prompts and comments to English`

---

## Task 4: LLM Prompts — Simulation Config Generator

**Files:**
- Modify: `backend/app/services/simulation_config_generator.py`

**Steps:**

1. Read the full file — identify time config prompts, event config prompts, agent config prompts, and CHINA_TIMEZONE_CONFIG labels
2. Translate all prompt strings to English
3. Translate CHINA_TIMEZONE_CONFIG period descriptions (e.g., "深夜时段" → "Late night period")
4. Translate all comments, docstrings, and log messages
5. Commit: `refactor: translate simulation config generator prompts and comments to English`

**Note:** The timezone config references Beijing time / Chinese daily patterns. The prompts may need adaptation to be timezone-agnostic or parameterized, but for this task we only translate — behavioral changes are out of scope.

---

## Task 5: LLM Prompts — Zep Tools & Memory Updater

**Files:**
- Modify: `backend/app/services/zep_tools.py`
- Modify: `backend/app/services/zep_graph_memory_updater.py`

**Steps:**

1. Read both files fully
2. In `zep_tools.py`: translate all tool description strings, search query templates, and response formatting prompts
3. In `zep_graph_memory_updater.py`: translate activity description templates (e.g., "发布了一条帖子" → "Published a post", "点赞了" → "Liked", etc.)
4. Translate all comments, docstrings, and log messages in both files
5. Commit: `refactor: translate Zep tools and memory updater to English`

**Critical:** Activity descriptions get stored in the Zep knowledge graph and are later retrieved by the report agent. They must be in English for consistency with the now-English prompts.

---

## Task 6: Backend Simulation Scripts

**Files:**
- Modify: `backend/scripts/run_parallel_simulation.py`
- Modify: `backend/scripts/run_twitter_simulation.py`
- Modify: `backend/scripts/run_reddit_simulation.py`
- Modify: `backend/scripts/action_logger.py`
- Modify: `backend/scripts/test_profile_format.py`

**Steps:**

1. Read all 5 files
2. Translate all Chinese docstrings, comments, log messages, and print statements
3. Commit: `refactor: translate simulation scripts to English`

---

## Task 7: Backend Services — Remaining Files

**All non-prompt Chinese in service layer: logs, errors, docstrings, comments.**

**Files:**
- Modify: `backend/app/services/simulation_manager.py`
- Modify: `backend/app/services/simulation_runner.py`
- Modify: `backend/app/services/simulation_ipc.py`
- Modify: `backend/app/services/graph_builder.py`
- Modify: `backend/app/services/text_processor.py`
- Modify: `backend/app/services/zep_entity_reader.py`

**Steps:**

1. Read all files
2. Translate all docstrings, comments, log messages (`logger.info/warning/error/debug`), and status strings
3. Commit: `refactor: translate backend services to English`

---

## Task 8: Backend API Layer & Config

**Files:**
- Modify: `backend/app/api/graph.py`
- Modify: `backend/app/api/simulation.py`
- Modify: `backend/app/api/report.py`
- Modify: `backend/app/config.py`
- Modify: `backend/app/models/project.py`
- Modify: `backend/app/models/task.py` (if exists)
- Modify: `backend/app/utils/llm_client.py`
- Modify: `backend/app/utils/logger.py`
- Modify: `backend/app/utils/retry.py`
- Modify: `backend/app/__init__.py`

**Steps:**

1. Read all files
2. Translate all API error/status response messages (these are returned to frontend as JSON)
3. Translate config validation messages, docstrings, comments
4. Commit: `refactor: translate backend API layer and utilities to English`

**Note:** Frontend may parse some error message strings — after translating, verify frontend doesn't do string matching on Chinese error text.

---

## Task 9: Frontend — Home & Navigation

**Files:**
- Modify: `frontend/src/views/Home.vue`
- Modify: `frontend/src/views/MainView.vue`
- Modify: `frontend/src/App.vue`

**Steps:**

1. Read all files
2. Translate all UI text: hero section, workflow step names, system status labels, upload area text, placeholder text, button labels
3. Translate step name arrays (e.g., "图谱构建" → "Graph Building", "环境搭建" → "Environment Setup", "开始模拟" → "Start Simulation", "报告生成" → "Report Generation", "深度互动" → "Deep Interaction")
4. Translate console.log messages and comments
5. Commit: `refactor: translate Home and navigation views to English`

---

## Task 10: Frontend — Step1 Graph Build

**Files:**
- Modify: `frontend/src/components/Step1GraphBuild.vue`

**Steps:**

1. Read the full file
2. Translate all template text: status labels, progress messages, completion messages
3. Translate JS error messages and console.log
4. Translate comments
5. Commit: `refactor: translate Step1 GraphBuild component to English`

---

## Task 11: Frontend — Step2 Environment Setup

**The most string-heavy frontend file (~100 Chinese strings).**

**Files:**
- Modify: `frontend/src/components/Step2EnvSetup.vue`

**Steps:**

1. Read the full file
2. Translate all UI labels: agent configuration parameters, platform settings, algorithm weights, LLM config, narrative direction, activation events
3. Translate JS status/error messages and console.log
4. Translate comments
5. Commit: `refactor: translate Step2 EnvSetup component to English`

---

## Task 12: Frontend — Step3 Simulation

**Files:**
- Modify: `frontend/src/components/Step3Simulation.vue`

**Steps:**

1. Read the full file
2. Translate all template text: start/stop buttons, status messages, round tracking, report generation messages
3. Translate JS log and error messages
4. Translate comments
5. Commit: `refactor: translate Step3 Simulation component to English`

---

## Task 13: Frontend — Step4 Report

**Second-heaviest frontend file (~80 Chinese strings). Tool descriptions are long.**

**Files:**
- Modify: `frontend/src/components/Step4Report.vue`

**Steps:**

1. Read the full file
2. Translate all UI text: tool names and descriptions (Deep Attribution, Panorama Tracking, Quick Search, Virtual Interview), persona dimension labels, generation status messages
3. Translate JS strings and comments
4. Commit: `refactor: translate Step4 Report component to English`

---

## Task 14: Frontend — Step5 Interaction

**Files:**
- Modify: `frontend/src/components/Step5Interaction.vue`

**Steps:**

1. Read the full file
2. Translate all UI text: chat labels, survey UI, agent selection, tool descriptions, reply indicators
3. Translate JS strings and comments
4. Commit: `refactor: translate Step5 Interaction component to English`

---

## Task 15: Frontend — Graph Panel & History

**Files:**
- Modify: `frontend/src/components/GraphPanel.vue`
- Modify: `frontend/src/components/HistoryDatabase.vue`

**Steps:**

1. Read both files
2. Translate all UI labels, tooltips, status indicators, loading messages
3. Translate JS strings and comments
4. Commit: `refactor: translate GraphPanel and HistoryDatabase to English`

---

## Task 16: Frontend — Remaining Views

**Files:**
- Modify: `frontend/src/views/SimulationView.vue`
- Modify: `frontend/src/views/SimulationRunView.vue`
- Modify: `frontend/src/views/ReportView.vue`
- Modify: `frontend/src/views/InteractionView.vue`

**Steps:**

1. Read all files
2. Translate all UI text, JS strings, and comments
3. Commit: `refactor: translate remaining view components to English`

---

## Task 17: Config & Build Files

**Files:**
- Modify: `.env.example`
- Modify: `Dockerfile`
- Modify: `docker-compose.yml`
- Modify: `.gitignore`
- Modify: `package.json` (description field)
- Modify: `backend/pyproject.toml` (description and comments)
- Modify: `backend/requirements.txt` (if it has comments)

**Steps:**

1. Read all files
2. Translate all Chinese comments to English
3. Update `description` fields to English
4. Commit: `refactor: translate config and build files to English`

---

## Task 18: Documentation

**Files:**
- Modify: `README.md` — replace with English content (use README-EN.md as base, improve it)
- Modify: `README-EN.md` — fix Chinese remnants (image alt texts, etc.)
- Modify: `CLAUDE.md` — update the "Chinese is the primary language" note

**Steps:**

1. Read README.md and README-EN.md
2. Make README.md the English version (since English is now primary)
3. Optionally keep README-CN.md as the Chinese archive
4. Clean up README-EN.md or remove if redundant
5. Update CLAUDE.md to reflect the language change
6. Commit: `refactor: make English the primary documentation language`

---

## Task 19: Verification Pass

**Final sweep to ensure nothing was missed.**

**Steps:**

1. Run: `grep -rn '[\x{4e00}-\x{9fff}]' backend/app/ --include='*.py'` — find any remaining Chinese in backend
2. Run: `grep -rn '[\x{4e00}-\x{9fff}]' frontend/src/ --include='*.vue' --include='*.js'` — find any remaining Chinese in frontend
3. Run: `grep -rn '[\x{4e00}-\x{9fff}]' . --include='*.md' --include='*.yml' --include='*.json' --include='*.toml' --exclude-dir=node_modules --exclude-dir=.venv` — find any remaining Chinese in config/docs
4. Fix any remaining Chinese strings found
5. Start the app (`npm run dev`) and verify frontend renders in English
6. Commit: `refactor: final Chinese-to-English cleanup`

---

## Execution Order & Dependencies

```
Tasks 1-5 (LLM Prompts)     — CAN RUN IN PARALLEL, independent files
Task 6 (Simulation Scripts)  — CAN RUN IN PARALLEL with above
Task 7 (Backend Services)    — CAN RUN IN PARALLEL with above
Task 8 (API Layer)           — AFTER Task 7 (shares some error message patterns)
Tasks 9-16 (Frontend)        — CAN RUN IN PARALLEL, independent Vue components
Task 17 (Config files)       — independent, anytime
Task 18 (Documentation)      — AFTER all code tasks (references may change)
Task 19 (Verification)       — LAST, after everything else
```

## Risk Notes

- **LLM prompt quality:** Translated prompts must produce the same quality of LLM output. Consider running a test simulation after Tasks 1-5 to verify.
- **Zep memory consistency:** If existing Zep graphs have Chinese activity descriptions, new English descriptions will create a mixed-language graph. This only affects existing data — new simulations will be fully English.
- **No i18n:** This plan hardcodes English. If multi-language support is needed later, that's a separate effort.
