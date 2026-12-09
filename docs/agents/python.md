---
paths:
  - "**/*.py"
---

# Python conventions and tests

> Moved out of the root `AGENTS.md` so it loads only when relevant. Claude Code loads it through `.claude/rules/python.md`; other agents read it when `AGENTS.md` points here.

Read this before you write or change Python code or tests.

## Coding conventions

### Python

- **Types**: dataclasses for domain types, Pydantic only in the `schemas.py` files under `ze_api/api/`.
  Never use Pydantic models inside domain modules — use `types.py` dataclasses.
- **File naming**: `types.py` everywhere (never `models.py` — avoids ORM confusion).
- **DI**: Constructor injection in all classes; FastAPI `Depends()` only in `ze_api/api/`.
  No module-level globals that hold mutable state (except the `lru_cache` singletons
  in `settings.py` and `embeddings.py`).
- **OpenAPI**: Every REST route must declare `response_model`, `summary`, and
  `description`; request/query params use Pydantic or annotated `Query`. See
  `specs/phases/007-api/spec.md`.
- **Logging**: Always use `get_logger(__name__)`. Never use `print()` or stdlib
  `logging` directly.
- **LLM JSON**: Parse every JSON reply from a model with `parse_llm_json(raw, expect=dict|list)`
  (`ze_agents.llm_json`, re-exported as `ze_sdk.parse_llm_json`). Models wrap JSON in markdown
  fences or prose even when `response_format` asks for bare JSON, so never call `json.loads` on
  a model reply. It raises `LLMJsonParseError` (a `ZeError`); catch that at the call site.
  `ze-eval` has no Ze deps by design and keeps its own `parse_judge_reply`.
- **Errors**: Raise from `ze_api/errors.py` or `ze_sdk/errors.py`. Never raise bare
  `Exception` or `ValueError` in domain code — always use a typed subclass of `ZeError`.
- **Async**: All I/O is async. Fire-and-forget tasks use `asyncio.create_task()`.
  Never `asyncio.run()` inside a running event loop.
- **Comments**: Default to none. Only add a comment when the *why* is non-obvious.
- **Pre-v1**: Until a versioned v1, break APIs and schemas when the design is wrong.
  Do not add compatibility shims, dual-write, or wrap-then-replace across phases.
  See constitution Principle VIII and `specs/arch/pre-v1-hard-cuts.md`.
- **Imports**: Plugin code imports from `ze_sdk.*` (agent API, types, proactive, memory,
  channels, errors, automation). Automation types (goals, workflows) from `ze_automation.*`
  or `ze_sdk.automation`. Contact/persona domain from `ze_personal.*`. Calendar/reminder
  domain from `ze_calendar.*`. Google credentials from `ze_google.*`. Engine internals
  (`ze_core.*`) are for `ze_api/` and `ze_core/` only — never import `ze_core` from a
  plugin package. Never import from `ze_plugin.*` directly in plugin code — always go
  through `ze_sdk.*`; `ze_plugin` is for engine and SDK use only. The reply-honesty helpers
  (`hold_token_sink`, `publish_honest_reply`) come from `ze_sdk`, not from `ze_personal`.
  Core and integration packages import the owning package (`ze_agents`, `ze_proactive`,
  `ze_memory`, …), never `ze_sdk`.

### Testing

- Tests live in `<package>/tests/` (Python) or `src/**/*.test.ts(x)` (ze-web).
- Run from the **repo root** via `make test-<short-name>`. See [docs/testing.md](../testing.md).
- `asyncio_mode = "auto"` — all async tests just work, no `@pytest.mark.asyncio`.
- No real DB in unit tests. Mock asyncpg pools with `AsyncMock`.
- No real OpenRouter calls. Mock `client.complete` and `client.stream`.
- Settings fixtures: copy real YAML files to `tmp_path`, construct `Settings` with
  `config_dir=tmp_path/config`. Never monkey-patch Pydantic internals.
- Embedder in tests: use `make_embedder(agent_vecs, prompt_vec)` pattern (dict-keyed,
  sorted alphabetically) to match production load order.
- Slow tests (embedding model): mark with `@pytest.mark.slow`, skipped by default.
  Pass `SLOW=1` (e.g. `make test-core SLOW=1`) or run `make test-all`.
- Real-Postgres tests: mark with `@pytest.mark.pg`, skipped unless `ZE_TEST_PG=1`. Run
  `make test-pg` (needs Docker or `ZE_TEST_PG_URL`); `test-py` never starts Docker.
