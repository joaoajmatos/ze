---
paths:
  - "**/pyproject.toml"
---

# Architecture: stack, layout, package graph

> Moved out of the root `AGENTS.md` so it loads only when relevant. Claude Code loads it through `.claude/rules/architecture.md`; other agents read it when `AGENTS.md` points here.

Read this when you add or move a package, change a `pyproject.toml` dependency, or need to find where code lives.

## Stack decisions (do not relitigate without reading specs/)

| Layer | Choice | Reason |
|---|---|---|
| LLM gateway | OpenRouter only | Single billing, easy model swap |
| Web search | OpenRouter `openrouter:web_search` server tool | No separate search API key; LLM decides when to search; billed via OpenRouter credits |
| Embeddings | intfloat/multilingual-e5-base local (`query:` / `passage:`) | No API cost, multilingual, 768-dim. Text matched against stored content as a question uses `encode_query`. Stored content, and both sides of a symmetric comparison (dedup, title matching), use `encode_passage`. There is no unprefixed `encode` |
| Orchestration | LangGraph + AsyncPostgresSaver | Graph persistence survives restarts |
| DB driver | asyncpg (runtime), psycopg2 (Alembic CLI) | asyncpg has no sync mode |
| Config | Pydantic BaseSettings + YAML files | Secrets in .env, structure in YAML |
| Migrations | Alembic raw SQL, no ORM | Explicit schema control |
| Client interface | React + WebSocket | Browser-first SPA; Tauri desktop wrapper deferred |
| Push notifications | ntfy | Self-hostable, no vendor lock-in, deep-link support |
| Compatibility | None until v1 | Hard-cut rather than shim. See constitution Principle VIII and `specs/arch/pre-v1-hard-cuts.md` |

## Repository layout

```
ze/                           # monorepo root
├── core/                     # Shared infrastructure — no domain knowledge, grouped by role
│   ├── kernel/                # Pure infra leaves — ze-logging and ze-data have no Ze deps; ze-components depends on ze-agents
│   │   ├── ze-logging/         # structlog setup, get_logger, context binding
│   │   ├── ze-data/            # DataDomain, DataPortabilityService (no Ze deps)
│   │   └── ze-components/      # Server-driven UI component descriptors (depends on ze-agents)
│   ├── contracts/              # Developer-facing ABCs/protocols the engine implements against
│   │   ├── ze-agents/           # Developer API — BaseAgent, @agent, @tool, shared types
│   │   │   └── ze_agents/
│   │   │       ├── interface/   # AppInterface ABC, InputPreprocessor, validation, types
│   │   │       ├── progress/    # ProgressReporter, translations
│   │   │       ├── base_agent.py # BaseAgent ABC with agentic_loop; optional routing_criteria (Choice text, falls back to description)
│   │   │       ├── claims.py    # Shared ClaimKind / Provenance / Confidence / decay() vocabulary
│   │   │       ├── client.py    # LLMClient Protocol
│   │   │       ├── db.py        # DBPool Protocol
│   │   │       ├── delegate.py  # delegate_to_agent — conductor fan-out to specialists
│   │   │       ├── derive.py    # for_subtask/for_delegate/for_unattended/for_action — the one owner of child AgentContext derivation (DERIVATION table)
│   │   │       ├── lifetime.py  # Turn/Input/Thread/Run markers — the per-turn reset is generated from them
│   │   │       ├── errors.py    # Full ZeError hierarchy
│   │   │       ├── rollback.py  # RollbackScope ContextVar, is_error_result — undo plumbing for Retry
│   │   │       ├── hooks.py     # HarnessHook Protocol + BaseHarnessHook no-op base (agentic loop — not a plugin concern)
│   │   │       ├── llm_json.py  # parse_llm_json — tolerant JSON parse of LLM replies (fences, prose), raises LLMJsonParseError
│   │   │       ├── registry.py  # @agent decorator + module-level agent registry
│   │   │       ├── settings.py  # Settings dataclass
│   │   │       ├── screen.py    # ScreenContext/ScreenRef wire types (from_wire never raises), ScreenResolver protocol, sanitize_text
│   │   │       ├── system_one.py # SystemOneClient Protocol — typed judgments (noul / choice / score)
│   │   │       ├── judgment.py  # SurfaceConfig, gate, judge, Judgment record — one orchestration for every System One surface
│   │   │       ├── park.py      # Parked writes, loops and subtasks; WriteConfirmation
│   │   │       ├── effects.py   # effect_imperative, ensure_declined_lines
│   │   │       ├── honesty.py   # reply-honesty gate: hold_token_sink, publish_honest_reply, enforce_memory_confirmations; a successful render that waits for the user (choice group, form, consent, confirm, review, connect account) lets "I'll remember your pick" stand, while data renders (table, chart, metric, timeline) and past-tense save claims still strip
│   │   │       ├── scripts.py   # run_tool_script contract: ScriptLimits, ScriptRunner Protocol, budget ContextVars
│   │   │       ├── script_stub.py # ze_tools stub builder, normalize_source, tool_signature (pure)
│   │   │       ├── script_step.py # run_script_step — dispatcher, result shaping, proposed writes
│   │   │       └── tool.py      # @tool decorator, ToolAccess, asks_first, produces_ui, egress
│   │   ├── ze-communication/    # Channel contract — types, outbound/inbound ABCs, registry
│   │   │   └── ze_communication/
│   │   │       ├── types.py     # ChannelType, ChannelHandle, Message, SentMessage, Thread, InboundMessage
│   │   │       ├── channel.py   # Channel ABC (outbound), InboundChannel ABC
│   │   │       └── registry.py  # ChannelRegistry
│   │   ├── ze-plugin/           # Plugin extension framework — ZePlugin ABC, signals
│   │   │   └── ze_plugin/
│   │   │       ├── integration.py# ZeIntegration protocol
│   │   │       ├── plugin.py    # ZePlugin ABC + DataDomain
│   │   │       ├── registry.py  # plugin registry (_registry, get_plugin_registry)
│   │   │       └── signals.py   # SignalSource protocol
│   │   └── ze-proactive/        # Job scheduling + interruption governor (classes, quiet hours, catch-up)
│   │       └── ze_proactive/    # ProactiveJob, ProactiveScheduler, ProactiveNotifier (notify/governor), PushKind, OncePer; candidates.py (PushCandidate, BarThresholds), push_log_store.py (private claim store), testing.py (InMemoryPushLog)
│   ├── engine/                 # The orchestration engine itself
│   │   └── ze-core/             # Engine — routing, orchestration, telemetry, DI container
│   │       └── ze_core/
│   │           ├── conversation/# invoke_raw_turn (turn.py) — streamed graph turn entry point; retry.py (Retry eligibility), rewind.py, rollback.py (run_rollback — undo a reply's actions before a retry)
│   │           ├── openrouter/  # OpenRouterClient, System One client (engine internal — plugins use the Protocols)
│   │           ├── orchestration/# graph_builder, graph nodes, AgentState, edges, judgment_state (shared System One state), timing.py (timed() wraps every node), child_runs.py (child-run inputs and the one merge of their outcomes into state)
│   │           ├── screen/      # Screen resolver registry + build_screen_note (the 1,200-character screen note built before routing)
│   │           ├── routing/     # EmbeddingRouter, tier.py (System One model tier), fallback, store
│   │           ├── telemetry/   # CostTracker, CostReconciler, PostgresCostStore, ContextVar, turn.py (TurnTelemetry per-turn recorder)
│   │           ├── container.py # Base Container with DI wiring and invoke/resume entry points
│   │           ├── voice.py     # transcribe_audio — measure, limit and transcribe one voice recording (route)
│   │           ├── embeddings.py # Shared intfloat/multilingual-e5-base singleton; encode_query / encode_passage only, no unprefixed encode
│   │           └── nli.py       # NLI cross-encoder (NLIClient implementation)
│   ├── seam/                   # Cross-cutting substrate consumed by every domain layer below
│   │   └── ze-collision/        # Contribution collision detection — cross-function conflict logging
│   │       └── ze_collision/
│   │           ├── types.py     # CollisionCandidate, CollisionLogEntry
│   │           ├── store.py     # CollisionLogStore Protocol + PostgresCollisionLogStore
│   │           ├── detect.py    # submit_and_detect_collisions() wrapper over validate_and_submit
│   │           ├── rest.py      # list_collisions() query surface
│   │           └── migrations/  # zcol001 (contribution_collisions)
│   ├── cognition/               # Memory, correlation, world-state — the "mind" substrate
│   │   ├── ze-memory/            # Memory — facts, episodes, graph, retrieval, fact_judge.py (System One fact questions), feedback_records/ (reply feedback evidence), vectors.py (to_vector_literal)
│   │   ├── ze-correlation/       # Cross-domain hypothesis formation
│   │   └── ze-worldstate/        # Open-loop substrate — active concerns, honest provenance, evidence-linked confidence
│   │       └── ze_worldstate/
│   │           ├── types.py     # OpenLoop, LoopState, LoopClaimKind, LoopProvenance
│   │           ├── store.py     # LoopStore Protocol + PostgresLoopStore — reads only
│   │           ├── matching.py  # entity-overlap + embedding-similarity dedup
│   │           ├── lifecycle/   # LoopLifecycle — the one write surface: one method per domain event, one transaction each; rules.py holds the state table and stamps
│   │           ├── extraction.py # 109 Haiku loop gate (fallback), Haiku title writer, resolve_entities
│   │           ├── commitment_judge.py # System One commitment intake — Choice + fact/loop Nouls, six bars, pure decide()
│   │           ├── intake.py    # CommitmentIntake — one request per conversation turn: facts, loop commit, reminder/goal links
│   │           ├── loop_judge.py # System One loop gate for email/calendar/ingestion — two Nouls, bars, pure decide()
│   │           ├── admission.py  # LoopInflow — gate + Haiku title writer; commit dispatches a CommitDecision to the lifecycle
│   │           ├── corroboration.py # Corroborator — independence rule + confidence arithmetic; corroborate/promote through the lifecycle
│   │           ├── corroboration_judge.py # System One same_concern Noul — state, bars, pure decide()
│   │           ├── tracking.py   # LoopTracker — user-asked loop (track_loop tool): normalize, match, create/confirm/reinforce/revive
│   │           ├── decision.py  # CommitDecision / CommitResult — resolve, create_declared, create_suspected, hold, fallback
│   │           ├── inflow.py    # inflow wiring helpers (messenger/calendar/ingestion extractors)
│   │           ├── jobs/        # stale-suspicion expiry job
│   │           └── migrations/  # zw001 (open_loops), zw002 (drift columns), zw003 (open_loop_sources), zw004 (reminder_id), zw005 (confidence_prior)
│   ├── automation/              # Goals, workflows, skills — built on cognition
│   │   ├── ze-automation/        # Core automation engine — goals, workflows, accountability, planners, executors, agents
│   │   │   └── ze_automation/
│   │   │       ├── goals/       # GoalStore, GoalPlanner, GoalExecutor, PostgresGoalStore, GoalSuggestionStore, proposal.py (plan_for_goal, propose_goal — shared by create_goal and goal_suggest:accept), types
│   │   │       ├── workflow/    # WorkflowStore, WorkflowPlanner, WorkflowScheduler, PostgresWorkflowStore, types
│   │   │       ├── accountability/ # AccountabilityStore, ActivitySummary, AnomalyRecord, build_narrative
│   │   │       ├── agents/      # GoalAgent, WorkflowManagerAgent
│   │   │       ├── holds/       # plan-time approved writes for unattended runs (phase 181)
│   │   │       ├── jobs/        # goal/workflow/accountability proactive jobs
│   │   │       ├── runtime/     # AutomationPlanner, AutomationStore contracts
│   │   │       └── migrations/  # zc006–zc009 (goal traces/suggestions/stuck/reuse), zc011 (workflows), zc014 (accountability),
│   │   │                        # zc021/zc025 (workflow execution summary/snapshot), zc026 (workflow revisions), zc030 (goal learning claims), zc031 (message supersession), zc032 (messages.rollback), zc038 (learning evidence checks)
│   │   └── ze-skills/            # Agent Skills — import, review, matching, tool-narrowing
│   │       └── ze_skills/
│   │           ├── types.py     # Skill, SkillReview, ReferenceFile, SkillStatus/Source/Trigger
│   │           ├── store.py     # SkillStore Protocol + PostgresSkillStore
│   │           ├── parser.py    # parse_skill_md — YAML frontmatter + Markdown body
│   │           ├── importer.py  # fetch_skill_source — URL/zip fetch
│   │           ├── matching.py  # SkillMatcher — embedding similarity + /skill-name
│   │           ├── judge.py     # System One skill gating — shortlist, Choice/Noul questions, surface config, decide()
│   │           ├── review.py    # approve/reject/disable/enable/remove/refresh
│   │           ├── jobs/        # SkillRecheckJob (daily source-content recheck)
│   │           └── migrations/  # zsk001 (skills), zsk002 (skill_scripts + executable approval)
│   ├── arbitration/             # Consumes cognition + automation to rank/order attention
│   │   └── ze-priority/          # PriorityView + shared push budget + user-directed priority override
│   │       ├── push_bar.py      # PushBar — the one bar every discretionary push passes; arbitration.py (AttentionArbitrationJob); surfacing_memory.py (surfacing_memory, zpri002)
│   │       └── ze_priority/compose/ # WorldComposer — composed answers (slipping, decisions, topic) + show_* companion tools
│   └── ops/                     # Environment, onboarding, ingestion, seed data, eval
│       ├── ze-workspace/         # Isolated computer — files, shell, skill scripts
│       │   └── ze_workspace/
│       │       ├── client.py    # WorkspaceClient HTTP to sidecar
│       │       ├── scripts.py   # WorkspaceScriptRunner — WS /scripts relay for run_tool_script
│       │       ├── script_learning.py # tool_script procedure candidates from script action records
│       │       ├── gate.py      # WorkspaceGate (action × origin; no execution modes since phase 161)
│       │       ├── tools.py     # workspace_* @tools (not imported by ze-core/ze-agents)
│       │       ├── store.py     # workspace_state + workspace_runs
│       │       └── migrations/  # zws001 (workspace_state, workspace_runs) … zws005 (drop workspace mode)
│       ├── ze-onboarding/        # Onboarding sessions/steps/seeds
│       ├── ze-ingestion/         # Ingestion pipeline — fetchers, classifier, memory sink; registers ze-yt's fetcher when installed
│       ├── ze-seed/              # Dev data seeding
│       └── ze-eval/              # Eval infrastructure — runner, judge, verifier, MCP server
├── packages/                 # Shared packages (Python SDK + frontend npm)
│   ├── ze-sdk/               # Public SDK surface — flat re-export layer for plugin authors
│   │   └── ze_sdk/           # ze_sdk, ze_sdk.types, ze_sdk.proactive, ze_sdk.channels,
│   │                         # ze_sdk.memory, ze_sdk.errors, ze_sdk.automation, ze_sdk.contribution,
│   │                         # ze_sdk.correlation, ze_sdk.onboarding, ze_sdk.ui
│   ├── ze-client/            # @myguyze/ze-client — typed REST SDK + WS types for ze-web
│   └── ze-ui/                # @myguyze/ze-ui — server-driven UI contract + React renderer
├── plugins/                  # ZePlugin domain extensions
│   ├── ze-personal/          # Personal-assistant domain layer (ZePlugin) — persona, contacts, onboarding
│   │   └── ze_personal/
│   │       ├── contacts/     # PersonStore, ContactChannelStore, consolidator, extractors, tools
│   │       ├── persona/      # PostgresPersonaStore, identity builder, types
│   │       ├── agents/       # research, companion agents (goal/workflow agents live in ze-automation); the companion takes an OutreachLog Protocol (companion/outreach_log.py) that ze-prospecting supplies through agent_deps
│   │       ├── jobs/         # briefing, insights, contacts jobs
│   │       └── plugin.py     # PersonalPlugin(ZePlugin) — wires persona + contacts into graphs
│   ├── ze-messenger/         # Cross-channel messenger agent (ZePlugin)
│   │   └── ze_messenger/
│   │       ├── agents/messenger/ # MessengerAgent + Gmail tools
│   │       └── plugin.py     # MessengerPlugin(ZePlugin)
│   ├── ze-calendar/          # Calendar, reminders, and timezone domain (ZePlugin)
│   │   └── ze_calendar/
│   │       ├── agents/       # CalendarAgent, RemindersAgent + tools
│   │       ├── reminders/    # ReminderStore, CalendarReminderService, CalendarReminderStore
│   │       ├── jobs/         # CalendarReminderJob
│   │       ├── timezone/     # TimezoneService, world_time @tool
│   │       └── plugin.py     # CalendarPlugin(ZePlugin) — registers agents
│   ├── ze-prospecting/       # Prospecting agent, campaign store, recovery job (ZePlugin)
│   │   └── ze_prospecting/
│   │       ├── agents/       # ProspectingAgent + tools
│   │       ├── jobs/         # recover_stale_campaigns
│   │       ├── store.py      # ProspectCampaignStore
│   │       └── plugin.py     # ProspectingPlugin(ZePlugin)
│   ├── ze-news/              # News fetching, RSS sources, NewsAgent, NewsPlugin
│   └── ze-finance/           # Finance domain (ZePlugin) — Trading212 + CSV sources, FinanceAgent, recurring detection
├── integrations/             # External service wrappers — no Ze domain knowledge
│   ├── ze-google/            # Google OAuth2 credentials, service client factories, GmailChannel
│   ├── ze-browser/           # Browser sidecar client (BrowserClient + tool)
│   ├── ze-notifications/     # Push notification abstraction (ntfy)
│   ├── ze-trading212/        # Trading212 REST API v0 client (Trading212Client) — used by ze-finance
│   └── ze-yt/                # yt-dlp audio fetcher (YtDlpFetcher) for video URLs — used by ze-ingestion
├── apps/                     # Deployment units
│   ├── ze-api/               # HTTP/WebSocket API, wires all plugins
│   │   ├── ze_api/
│   │   │   ├── main.py       # create_app() and app (uvicorn ze_api.main:app)
│   │   │   ├── lifespan.py   # Startup: migrate, check schema, build the container, dev seed, mount plugin routers
│   │   │   ├── api/          # v0/<domain>/ REST routers + schemas.py, ws/ WebSocket endpoint (/ws), eval/ (EVAL_MODE only), shared_schemas.py
│   │   │   ├── interface/    # NativeAppInterface (WebSocket + ntfy delivery)
│   │   │   ├── migrations/   # Alembic env.py + meta-runner entry (no owned tables)
│   │   │   ├── voice/        # TranscriptionRegistry — recent transcripts a voice turn can cite
│   │   │   ├── wiring/       # container.py (ZeContainer, build_container()), stores.py, agents.py (build_dep_map), hooks.py, jobs.py (proactive job registration), db.py, plugin_routes.py, push_kinds.py, screen.py, webhooks.py, workflow_graph.py
│   │   │   ├── cli/          # migrate.py (meta-runner: discovers all package migration paths), seed.py, openapi_export.py, gmail_push.py
│   │   │   ├── errors.py     # ze-api errors
│   │   │   └── settings.py   # ZeApiSettings (shell env + YAML)
│   │   ├── config/
│   │   │   ├── config.yaml   # Models, contacts, proactive schedules (secrets in .env)
│   │   │   ├── profiles/     # Optional overlays merged over config.yaml (ZE_PROFILE=<name>); quiet.yaml for dev
│   │   │   └── persona.yaml  # Persona profiles and dials
│   │   └── tests/
│   └── ze-web/               # React web client (Vite + TypeScript + Tailwind + shadcn/ui)
├── sidecar/                  # Docker sidecars: browser/ (Playwright), workspace/ (isolated computer)
├── eval/                     # Eval test data and entrypoints (uses core/ops/ze-eval)
│   ├── scenarios/            # YAML scenario definitions — edit these to add tests
│   ├── calibration/          # System One calibration sets + runners on the shared harness.py (make calibrate-commitment-intake)
│   ├── results/              # JSON run outputs (gitignored)
│   ├── run.py                # CLI: python eval/run.py [--judge] [--tag X] [report]
│   └── server.py             # MCP server: python eval/server.py
├── scripts/                  # Dev tooling: codegen.ts, graphify_reexports.py, vulture_whitelist.py, git-hooks/
├── specs/                    # Design specs — spec-kit feature dirs in phases/, plus core/ and arch/
├── docs/                     # architecture.md, configuration.md, …
└── Makefile                  # make test, make test-core, make dev, …
```

### Package dependency graph

Declared `ze-*` dependencies from each package's `pyproject.toml`:

```
ze-logging        (no ze deps)             core/kernel/
ze-data           (no ze deps)             core/kernel/
ze-components   → ze-agents, ze-logging  core/kernel/
ze-agents       → ze-logging  core/contracts/
ze-communication→ ze-agents                core/contracts/  ← channel types, ABCs, registry
ze-plugin       → ze-agents, ze-communication, ze-data, ze-logging  core/contracts/
ze-proactive    → ze-agents, ze-data, ze-logging  core/contracts/
ze-core         → ze-agents, ze-communication, ze-components, ze-data, ze-logging, ze-memory, ze-plugin  core/engine/  ← engine; never a plugin dep
ze-collision    → ze-agents, ze-logging, ze-plugin  core/seam/  ← contribution collision detection; wired by ze-api directly
ze-memory       → ze-agents, ze-collision, ze-data, ze-logging, ze-plugin, ze-proactive  core/cognition/  ← ze-plugin: Contribution seam (Signal write path)
ze-correlation  → ze-agents, ze-collision, ze-logging, ze-memory, ze-plugin, ze-proactive  core/cognition/  ← cross-domain hypothesis formation; ze-plugin: Contribution seam
ze-worldstate   → ze-agents, ze-collision, ze-data, ze-logging, ze-memory, ze-plugin, ze-proactive  core/cognition/  ← open loops; wired by ze-api directly; ze-plugin: Contribution seam (loop write path)
ze-automation   → ze-agents, ze-components, ze-data, ze-logging, ze-memory, ze-plugin, ze-proactive  core/automation/  ← goals + workflows; wired by ze-api directly
ze-skills       → ze-agents, ze-logging, ze-memory, ze-plugin, ze-proactive  core/automation/  ← agent skills; wired by ze-api directly
ze-priority     → ze-agents, ze-automation, ze-collision, ze-components, ze-correlation, ze-logging, ze-plugin, ze-proactive, ze-worldstate  core/arbitration/  ← attention arbitration (PriorityView + shared push budget) + user-directed priority override; wired by ze-api directly; ze-plugin: Contribution seam (reprioritization write path)
ze-workspace    → ze-agents, ze-logging, ze-memory, ze-plugin, ze-proactive  core/ops/  ← isolated computer; wired by ze-api; ze-core/ze-agents must not import it
ze-onboarding   → ze-agents, ze-memory, ze-plugin  core/ops/
ze-ingestion    → ze-agents, ze-browser, ze-logging, ze-memory, ze-plugin  core/ops/  ← imports ze_yt optionally (try/except ImportError)
ze-seed         → ze-core, ze-logging  core/ops/
ze-eval           (no ze deps — HTTP only) core/ops/  ← eval infrastructure
ze-sdk          → ze-agents, ze-automation, ze-collision, ze-communication, ze-correlation, ze-data, ze-logging, ze-memory, ze-onboarding, ze-plugin, ze-proactive  packages/  ← plugin entry point
ze-browser      → ze-agents  integrations/
ze-notifications  (no ze deps)             integrations/
ze-trading212     (no ze deps)             integrations/
ze-google       → ze-agents, ze-communication  integrations/  ← GmailChannel lives here
ze-yt           → ze-ingestion, ze-logging  integrations/
ze-personal     → ze-automation, ze-components, ze-news, ze-priority, ze-sdk, ze-seed  plugins/
ze-messenger    → ze-google, ze-personal, ze-sdk  plugins/
ze-prospecting  → ze-browser, ze-personal, ze-sdk  plugins/
ze-calendar     → ze-components, ze-google, ze-personal, ze-sdk, ze-seed  plugins/
ze-news         → ze-components, ze-sdk  plugins/
ze-finance      → ze-ingestion, ze-sdk, ze-trading212  plugins/
ze-api          → ze-agents, ze-automation, ze-browser, ze-calendar, ze-collision, ze-communication, ze-components, ze-core,
                    ze-correlation, ze-data, ze-finance, ze-google, ze-ingestion, ze-logging, ze-memory, ze-messenger, ze-news,
                    ze-notifications, ze-onboarding, ze-personal, ze-plugin, ze-priority, ze-proactive, ze-prospecting, ze-seed,
                    ze-skills, ze-workspace, ze-worldstate, ze-yt   apps/
ze-web            (React — connects to ze-api over WebSocket, no Python deps)         apps/
```

The declared graph has no cycles. Two test files in `packages/ze-sdk/tests/` hold the line:

- `test_core_boundaries.py` fails when a core or integration module imports `ze_sdk`, when a
  core or integration module other than `ze-core` and `ze-seed` imports `ze_core`, and when the
  declared `ze-*` dependencies form a cycle.
- `test_plugin_boundaries.py` fails when plugin code imports `ze_core`, `ze_api`, `ze_plugin` or
  `ze_memory` directly, or when `ze-seed` imports `ze_api`.

Known gaps between imports and declarations:

- Plugins import `ze_agents`, `ze_logging`, `ze_proactive`, `ze_communication`, `ze_data`,
  `ze_automation` and `ze_correlation` directly and do not declare them. `ze-messenger` and
  `ze-finance` import `ze_proactive` this way. The boundary test does not forbid these roots.
  Moving the imports behind `ze_sdk` is open work.
- `ze-plugin` imports `ze_onboarding.OnboardingProvider` under `TYPE_CHECKING` only and does not
  declare it. Declaring it would create the cycle `ze-plugin → ze-onboarding → ze-memory → ze-plugin`.
- `ze-ingestion` imports `ze_yt` in a `try/except ImportError` and does not declare it.

## Renames

- `ze-email` was renamed to `ze-messenger` (`plugins/ze-messenger/`); Gmail inbound channel lives in `integrations/ze-google`.
