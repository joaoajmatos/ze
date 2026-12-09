---
paths:
  - "core/**"
  - "apps/ze-api/**"
  - "sidecar/**"
---

# Runtime: graph flow, interface, memory, workspace

> Moved out of the root `AGENTS.md` so it loads only when relevant. Claude Code loads it through `.claude/rules/runtime.md`; other agents read it when `AGENTS.md` points here.

Read this before you change the engine, the API wiring, memory or world-state code, the workspace, or the dev seed.

## LangGraph graph flow

```
preprocess (image → caption) → [inject_routing_context, when a plugin adds a pre_route_node]
  → resolve_screen (screen context → screen note, before routing) → embed_route → (compound?) → decompose → fetch_context → match_skills → choose_tier → preflight
                ↘ fetch_context ↗

preflight → blocked (disabled agent) → END
          → budget pause (113, before the turn) → execute_tool
          → execute_tool ⇄ await_write_confirmation  (one pause per turn for all parked writes; max 3 rounds)
            execute_tool → correlate → surface_loops → (compound?) → synthesize → record_trace → write_memory → END
                                                                   ↘ record_trace ↗
```

- Graph builder: `ze_core/orchestration/graph.py`; conditional edges in `edges.py`.
- Graph state: `AgentState` in `ze_core/orchestration/state.py`.
- Dependencies injected via `config["configurable"]` at invocation time (not build time).
- Turns run through `invoke_raw_turn` (`ze_core/conversation/turn.py`), which uses
  `graph.astream_events()`: partial `trace_update` frames go out as nodes finish, and
  agent tokens reach the client as `{"type": "token"}` frames via `config["configurable"]["token_sink"]`.
- Confirmation resume: `graph.ainvoke(Command(resume=...), config)` when the graph holds an
  interrupt payload, else `graph.ainvoke(None, config)`, with the same `thread_id`.

## Native app interface

- The `NativeAppInterface` in `ze_api/interface/native.py` handles all outbound delivery:
  WebSocket frames when the client is connected, ntfy push notifications otherwise.
- The WebSocket endpoint lives at `/ws`. One connection at a time — a new connection
  displaces the previous one with close code `4000`.
- On connect, unread messages are replayed from `MessageStore` before new frames flow.
- Confirmation requests are sent as `{"type": "confirm_request", ...}` frames with `kind`
  (`write`, `budget`, `held`) and `items`; the client replies with
  `{"type": "confirm", "id": "...", "choice": "approve"|"deny", "edits": {...}}`.
- `ConnectionManager` is on `app.state.connection_manager`; never instantiate it outside the lifespan.

## Runtime facts

- `core/ops/ze-seed` (Phase 96) seeds dev data when `AUTO_SEED_DEV_DATA=true` (default on `make dev` / `make dev-full`); each run wipes the `seed-dev-*` namespace and re-applies narrative fixtures; plugins extend via `ZePlugin.seed_domains()`.
- Eval and debug routes (`/eval/chat`, `/eval/confirm`, `/api/v0/routing/log`) mount only when the server runs with `EVAL_MODE=true` (`make dev-eval`); elsewhere they return 404. They authenticate with `Authorization: Bearer <ZE_API_KEY>` like the rest of the API.
- Perception/memory fact writes go through the contribution seam (`specs/arch/contribution-seam.md`): Phase 133 wraps writers; Phase 134 hard-cuts `memory_facts` onto shared claim vocabulary and removes public `propose_facts`.
- The open-query detector (`ze_priority/open_query.py`) is calibrated passage-vs-passage (threshold 0.88, PT offset 0.05); `fetch_context` encodes the prompt twice, once as a query for retrieval and once as a passage for the detector.
- The contacts consolidator reads `memory_episodes` past `contacts_episode_watermark`; the legacy `episodes`, `user_facts` and `user_profile` tables are gone.

## Workspace

- Workspace is chat-first: interact via chat; the file map lives in Governance › Files (tree/info only), not a run console; do not bring back execution modes; unattended always has the computer.
- Keep the phase 115 workspace sidecar (`core/ops/ze-workspace` + `sidecar/workspace`); chat-first map at `/workspace`; do not replace with Cloudflare Computer — borrow run-handle / exec-journal ideas instead.
- Tool scripts (phase 197): `run_tool_script` is a harness capability with no opt-in; the stub is the agent's data read tools minus writes, `produces_ui` and `egress` tools. The script runs in the workspace sidecar (`zescript` user, no network; the sidecar fails closed and refuses unless isolated, and `ZE_SCRIPTS_ALLOW_UNISOLATED=1` is test-only) and needs `cap_add: [NET_ADMIN]` locally; without it `scripts_isolated` is false and scripts report `sandbox_unavailable`. Scripts are not verified on Fly: `fly.toml` sets no `NET_ADMIN`, and Ze runs locally. Unattended goal and workflow runs have no script runner.
