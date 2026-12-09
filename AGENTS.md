# Ze — Agent Guide

## What this is

Ze is a single-user personal AI assistant. A Python/FastAPI backend with a LangGraph
orchestration layer routes user messages to specialised agents (research, companion,
calendar, email, workflow). Users interact via a React web app over WebSocket.
Push notifications are delivered via ntfy. All LLM calls go through OpenRouter.

## Rules that always apply

- Pre-v1: break APIs and schemas when the design is wrong. No compatibility shims, dual-write, or wrap-then-replace across phases (`specs/arch/pre-v1-hard-cuts.md`, constitution Principle VIII).
- Stack decisions are settled; do not relitigate without reading `specs/` ([table](docs/agents/architecture.md#stack-decisions-do-not-relitigate-without-reading-specs)).
- Plugins import `ze_sdk.*` only, never `ze_core`, `ze_api`, `ze_plugin` or `ze_memory`; core and integration packages never import `ze_sdk`. Tests enforce it.
- Never commit `.env` or secrets. `.cursor/rules/` is gitignored; do not commit Cursor rules.
- `journal/` and `brag-output/` are gitignored local writing: authoring notes, not product source.

## Essential commands

```bash
make help         # full target list; all of them are in docs/agents/commands.md
make install && make web-install
make db-up && make migrate   # reads DATABASE_URL_SYNC; a floor exports a throwaway one first
make dev          # backend :8000 (ZE_PROFILE=quiet); make web → :5173; make dev-full → both
make test         # ze-api; make test-<name> per package; make test-py = CI gate
make test-web     # vitest; make typecheck-web; make lint; make format
```

## Read these when you need them

All files are under `docs/agents/`. Claude Code loads the ones marked with a glob automatically
(`.claude/rules/`) when it reads or edits a matching file; other agents should open them by hand.

| Doing this | Read | Auto-loads on |
|---|---|---|
| Writing Python or tests | [python.md](docs/agents/python.md) | `**/*.py` |
| Packages, deps, layout, stack table | [architecture.md](docs/agents/architecture.md) | `**/pyproject.toml` |
| Agents, `@tool`s, plugins | [extending.md](docs/agents/extending.md) | plugins, `agents/`, `tools.py`, ze-sdk, contracts |
| Engine, API, memory, workspace | [runtime.md](docs/agents/runtime.md) | `core/**`, `apps/ze-api/**`, `sidecar/**` |
| Migrations and tables | [migrations.md](docs/agents/migrations.md) | `**/migrations/**` |
| ze-web, ze-ui, ze-client | [web.md](docs/agents/web.md) | web packages |
| Make targets, evals, config files | [commands.md](docs/agents/commands.md) | `Makefile`, `eval/**`, config |
| Specs, plans, tasks | [workflow.md](docs/agents/workflow.md) | `specs/**`, `.specify/**` |
| Phase status table (update the row) | [phase-status.md](docs/agents/phase-status.md) | never; grep it |
| graphify (blast radius, callers) | [graphify.md](docs/agents/graphify.md) | `graphify-out/**` |
| Public docs (READMEs, `docs/*.md`) | [docs-style.md](docs/agents/docs-style.md) | those files |

When the user types `/graphify`, follow the graphify skill before other exploration.

## Learned User Preferences

- Write a spec before significant new features: `/speckit-specify` for `specs/phases/` features, or an ADR in `specs/arch/` (follow the existing ones) for cross-cutting decisions.
- Only create git commits when explicitly asked. When asked to commit a large batch, split by logical phase or spec user story rather than one dump.
- Ze's user-facing interface is the React web app (`ze-web`), not Telegram — do not describe Telegram-style UI capabilities to users.
- More: [workflow.md](docs/agents/workflow.md), [web.md](docs/agents/web.md), [runtime.md](docs/agents/runtime.md#workspace).

## Learned Workspace Facts

- Scoped facts live with their topic in `docs/agents/` (runtime, web, extending, commands, architecture).
