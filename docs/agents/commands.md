---
paths:
  - "Makefile"
  - "eval/**"
  - "apps/ze-api/config/**"
  - "apps/ze-api/.env.example"
  - "docker-compose.yml"
---

# Commands and configuration

> Moved out of the root `AGENTS.md` so it loads only when relevant. Claude Code loads it through `.claude/rules/commands.md`; other agents read it when `AGENTS.md` points here.

Read this for the full `make` target list, evals and calibration runs, and the config files.

## Essential commands

```bash
make help            # full target list

# Setup
make install         # Python workspace deps (uv sync)
make web-install     # JS workspace deps — ze-web, @myguyze/ze-ui, @myguyze/ze-client (bun install at repo root)

# Database
make db-up           # start Postgres via Docker
make migrate         # apply migrations from all packages (requires db-up first)
make migrate-stamp   # one-time stamp for existing DBs after migration restructure
make db-reset        # drop and recreate the database named in DB_SYNC_URL, then migrate
# migrate, migrate-stamp and db-reset read DATABASE_URL_SYNC (or DB_SYNC_URL=) from the shell and
# default to the shared dev database `ze`. A floor exports a throwaway DATABASE_URL_SYNC first.

# Development
make dev             # backend (uvicorn --reload on :8000) + workspace sidecar; auto-migrates and seeds dev data; ZE_PROFILE=quiet
make web             # React web app — bun dev on :5173
make dev-full        # backend + web app together; Ctrl-C stops both
make logs            # tail the server log file

# Testing
make test            # ze-api tests (skips slow embedding tests)
make test-<name>     # any package — see docs/testing.md
make test-py         # every Python package suite; reports all failures (CI gate)
make test-pg         # real-Postgres tests (needs Docker or ZE_TEST_PG_URL); not part of test-py
make test-all        # test-py with slow tests, then test-web
make test-web        # @myguyze/ze-ui + React web app (vitest)
make typecheck-web   # tsc --noEmit for ze-web and @myguyze/ze-ui

# Code quality
make lint            # ruff lint across the repo (ruff.toml excludes .claude/)
make format          # ruff format + fix across all Python packages
make deadcode               # vulture dead-code report (report only, not a gate); needs uvx + network on first run
make deadcode-tests-only    # definitions only tests reference
make test-scripts           # tests for scripts/ (graphify_reexports)

# Evals
make dev-eval        # backend for evals — no dev seed data, PUBLIC_URL cleared (background jobs still start)
make eval-server     # start MCP eval server (requires dev-eval running; see docs/eval.md)
make calibrate-commitment-intake  # LIVE System One + old-pipeline baseline over eval/calibration/commitment_intake.jsonl; costs credits (--set holdout3 gave the one verdict on 2026-10-16 and is spent; --check-sets offline)
make calibrate-routing     # LIVE System One run over eval/calibration/routing.jsonl; costs credits (--check-sets is offline)
make calibrate-skills      # LIVE System One run over eval/calibration/skills.jsonl; costs credits (--recall: offline shortlist recall)
make calibrate-open-query # Local, free: open-query detector sweep over eval/calibration/open_query*.jsonl (--check-sets offline; one held-out verdict)
make calibrate-loop-gate  # LIVE System One + Haiku baseline over eval/calibration/loop_gate.jsonl; costs credits (--set holdout = the one verdict run; --check-sets offline)
make calibrate-corroboration  # LIVE System One + E5 baseline over eval/calibration/corroboration.jsonl; costs credits (--set holdout = the one verdict run; --check-sets offline)
make calibrate-complexity  # LIVE System One over eval/calibration/complexity.jsonl; costs credits (--check-sets offline; --set holdout = the one verdict run)
```

## Configuration files

### `apps/ze-api/.env` (create from `apps/ze-api/.env.example`, never commit)
```
OPENROUTER_API_KEY=sk-or-...
ZE_API_KEY=your-secret-key
DATABASE_URL=postgresql://ze:ze@localhost:5432/ze
DATABASE_URL_SYNC=postgresql+psycopg2://ze:ze@localhost:5432/ze
NTFY_BASE_URL=https://ntfy.sh
NTFY_TOPIC=ze-your-topic
NTFY_TOKEN=your-ntfy-token
PUBLIC_URL=https://ze.fly.dev
LOG_LEVEL=INFO
CONFIRM_TIMEOUT_SECONDS=900
```

### `apps/ze-api/config/config.yaml`
Structural config: model assignments, contacts consolidation settings, proactive
schedules. Agent config (description, model) lives on
`@agent` class attributes in Python — not in YAML.

Hot-reloaded on SIGHUP without restart.

### `apps/ze-api/config/profiles/<name>.yaml`
Optional overlay deep-merged over `config.yaml` when `ZE_PROFILE=<name>` is set. `make dev`,
`dev-full` and `dev-eval` set `quiet` (no unattended LLM jobs, no boot-time catch-up);
production never sets it. Every key in an overlay must exist in `config.yaml` (a test pins this).

- Dev runs under `ZE_PROFILE=quiet` (`make dev ZE_PROFILE=` for the full config). The profile also turns off memory consolidation and session summaries, because one flag gates both, so dev and dev-eval memory has no consolidated or summarised episodes.
