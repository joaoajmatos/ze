---
paths:
  - "**/migrations/**"
  - "apps/ze-api/ze_api/cli/migrate.py"
---

# Migration ownership

> Moved out of the root `AGENTS.md` so it loads only when relevant. Claude Code loads it through `.claude/rules/migrations.md`; other agents read it when `AGENTS.md` points here.

Read this before you add or change a database migration or a table.

Every package that owns database tables owns its own Alembic migration chain.
`ze_api/cli/migrate.py` is a meta-runner: it discovers all chains via `version_locations`
and runs them against a single `alembic_version` table.

| Package | Branch prefix | Tables |
|---|---|---|
| ze-core | `zc` | routing_log, llm_cost_log, goals, goal_milestones, goal_gates, persona_state, LangGraph checkpoints, messages, sessions, pending_confirmations, messages.rollback (`zc032`), messages.screen_context (`zc039`); capability_overrides dropped (`zc034`); routing_log.complexity and routing_log.model_selected dropped (`zc035`, phase 182); user_facts, episodes, user_profile dropped (`zc037`) |
| ze-automation | `zc` (continues ze-core chain) | held_writes (`zc033`), goal_execution_traces, goal_suggestions (stuck goals col, reuse hint col), workflows, workflow_executions, workflow_revisions, accountability_anomalies, goal_learning_* (`zc030`; drops the old goal_learnings), goal_learning_evidence CHECKs narrowed (`zc038`) |
| ze-personal | `zc` (continues ze-automation chain) | contacts, contact_channels, contact_sources, insights, contacts_episode_watermark (`zc036`; drops episodes.contacts_extracted), user_channels, user_channel_watermarks (`last_outcome`, `last_outcome_at` in `zc040`), thread_channel_map (contact_relationships dropped in `zc029`), contacts/contact_sources provenance re-stamp (`zc041`) |
| ze-memory | `zm` | memory_entities, memory_facts, memory_episodes, memory_events, memory_task_state, memory_profile_facets, memory_relationships, memory_signals, memory_session_summaries, memory_retrieval_cache, memory_dream_*, memory_episode_metadata, action_records, procedure_* (`zm022`–`zm023`; replace memory_procedures), feedback_records (`zm024`), action_records JSON repair + subject-key indexes (`zm025`), perception fact provenance re-stamp (`zm026`) |
| ze-onboarding | `zo` | onboarding_sessions, onboarding_steps, onboarding_seeds |
| ze-correlation | `zcor` | correlation_hypothesis |
| ze-worldstate | `zw` | open_loops, open_loop_sources (`zw003`), open_loops.reminder_id (`zw004`), open_loops.confidence_prior / confidence_changed_at (`zw005`), open_loops.claim_kind dropped (`zw006`) |
| ze-proactive | `zpro` | push_log (the `OncePer` claims and budget; claim columns `claim_key`, `discretionary` in `zpro006`), notifications, notifications.target_parent_id (`zpro005`), interruption_settings, proactive_job_runs |
| ze-ingestion | `zi` | ingested_content |
| ze-calendar | `zcal` | calendar_reminders, user_reminders |
| ze-prospecting | `zpros` | prospect_campaigns, prospect_outreach |
| ze-messenger | `zmsg` | messenger_outbound_sends |
| ze-news | `zn` | news_articles |
| ze-finance | `zfin` | finance_accounts, finance_positions, finance_transactions, finance_csv_mappings, finance_recurring, finance_recurring_staleness |
| ze-skills | `zsk` | skills, skill_reference_files, skill_reviews, skill_scripts (`zsk002`) |
| ze-workspace | `zws` | workspace_state, workspace_runs |
| ze-collision | `zcol` | contribution_collisions |
| ze-priority | `zpri` | priority_overrides, surfacing_memory (`zpri002`) |

**Naming conventions:**
- One prefix per package (`zc`, `zm`, `zcal`, …). Exception: ze-core, ze-automation, and ze-personal share the `zc` prefix. The chain branches at `zc020`: `zc021` onward is the ze-automation and ze-personal line, `zc022`–`zc024` is a ze-core line, and `upgrade heads` applies both. A migration that touches the `zc022`–`zc024` tables needs `depends_on` (as `zc037` does).
- Filename: `{revision}_{feature}.py` — never phase names.
- Revision ID matches the filename prefix. Exception: five early ze-core files
  (`001`–`004`, `010`) predate the rule; their revision IDs are `zc001`–`zc004`, `zc010`.
- Migrations live in the package that owns the Postgres store.

**Rules:**
- ze-api runs migrations but owns no tables.
- Never add plugin-owned tables to ze-api migrations.
- For `ZePlugin` subclasses: create `<pkg>/migrations/` and override `migrations_path()` — the runner discovers it automatically.
- For non-plugin core packages (ze-core, ze-memory, ze-onboarding, ze-correlation, ze-proactive, ze-ingestion, ze-automation, ze-worldstate, ze-skills, ze-workspace, ze-collision, ze-priority): add an explicit `_ZE_*_VERSIONS` constant in `ze_api/cli/migrate.py`.
- Use `depends_on` in migration files for cross-package ordering (e.g. ze-prospecting depends on `zc005` for the contacts table).
