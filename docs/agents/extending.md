---
paths:
  - "plugins/**"
  - "**/agents/**"
  - "**/tools.py"
  - "**/plugin.py"
  - "packages/ze-sdk/**"
  - "core/contracts/**"
---

# Adding agents, tools and plugins

> Moved out of the root `AGENTS.md` so it loads only when relevant. Claude Code loads it through `.claude/rules/extending.md`; other agents read it when `AGENTS.md` points here.

Read this before you add or change an agent, a `@tool`, or a `ZePlugin`. Plugin UI contributions (`ui_contributions()`) are described in [web.md](web.md#web-facts-and-preferences).

## Adding a new agent

1. Write a spec first via spec-kit: `/speckit-specify` creates `specs/phases/NNN-<name>/spec.md` (see `specs/README.md` for the pipeline and index).
2. Create the agent in the appropriate package — `ze_personal/agents/`, `ze_messenger/agents/`,
   `ze_prospecting/agents/`, or `ze_calendar/agents/` — decorate with `@agent` from
   `ze_sdk`, subclass `BaseAgent` from `ze_sdk`.
   Put `description`, `model`, `tools`, and `timeout` as class
   attributes. Define `_AGENT_INSTRUCTIONS` at the top.
3. Add a `tools.py` alongside the agent if it needs Python tools. Use `@tool` from
   `ze_sdk`. Use `"openrouter:web_search"` in `tools` for web search —
   no Python tool needed.
4. Add the module paths to the package's `ZePlugin.agent_module_paths()` — tools module
   first, then the agent module. The bootstrapper imports these at startup to fire `@agent`
   and `@tool` registration. No other wiring needed.
5. Write tests in `tests/agents/<name>/`.

See `docs/adding-an-agent.md` for the full authoring guide.

## Adding a new plugin

1. Create a `ZePlugin` subclass in `<package>/plugin.py`.
2. Declare the plugin via an entry point in the package's `pyproject.toml`:
   ```toml
   [project.entry-points."ze.plugins"]
   ze_myplugin = "ze_myplugin.plugin:MyPlugin"
   ```
3. Add the package to `apps/ze-api/pyproject.toml` dependencies.
4. Override `startup(container)` and `shutdown()` for async lifecycle needs.
5. Implement `memory_policies()` and `checkpoint_serde_modules()` when the plugin
   adds agents or checkpointed domain types.
6. If the plugin owns database tables, add a `migrations/` directory and override
   `migrations_path()` — see [migrations.md](migrations.md).

Plugin discovery, topological ordering, and graph hook merging are automatic.
Add types to the dep map built by `build_dep_map()` in `ze_api/wiring/agents.py` only when
the plugin constructor needs a shared service not already in it (phase 47b).

## Tool rules

- Every `WRITE` `@tool` declares `reversibility` (plus `undo_tool`/`undo_note` when reversible, and `effect_phrase`); an undeclared WRITE tool fails registration. Retry eligibility reads it. IRREVERSIBLE tools ask first unless they declare `asks_first=False` with a reason. A `REVERSIBLE` tool returns `undo_payload(...)` per call, only in the clean case, so Retry can undo that exact call. Perception holds two licences: `FACT` and `FEEDBACK_RECORD`.
- Tool params are model-visible unless typed `Injected[...]` or a dependency type; optional and `list[X]` params are typed in the schema, and registration fails for a visible param typed `set`, `tuple`, `Literal`, an `Enum` or `str | int`.
