---
paths:
  - "specs/**"
  - ".specify/**"
  - "docs/agents/phase-status.md"
---

# Spec and phase workflow

> Moved out of the root `AGENTS.md` so it loads only when relevant. Claude Code loads it through `.claude/rules/workflow.md`; other agents read it when `AGENTS.md` points here.

Read this before you write or implement a spec, plan or task list. The always-on rules (spec first, pre-v1 hard cuts, commit only when asked) stay in `AGENTS.md`.

- The phase status table lives in [phase-status.md](phase-status.md). `scripts/process/check_phase_status.py` and `land_preflight.py` read it: when a phase's tasks are all ticked, its row there, its `spec.md` Status and its `specs/README.md` row must all say Implemented.
- Discuss and pin spec scope before creating speckit files unless explicitly asked to write them.
- When implementing from an attached Cursor plan or a speckit phase: do not edit `plan.md`; use the pre-created todos. Tick a speckit `tasks.md` checkbox in the same commit that finishes the task.
- Implement multi-phase roadmaps in order: finish tests and mark the current spec Implemented before starting the next.
- After a multi-spec batch is Ready to implement, leave a copy-paste handoff/goal prompt for the next session.
- Multi-floor Maestri status and rolling roadmaps: prefer portable HTML (or Maestro-hosted) openable in Maestro or outside Cursor — not Cursor Canvas or Cursor-native-only artifacts.
- Arch roadmaps: experiential learning 135–139 (`action_records`, procedures); memory honesty 140–150 (`specs/arch/memory-honesty-roadmap.md`); companion-conductor 151–161 (`specs/arch/companion-conductor-roadmap.md` — companion sole speaker, fat `delegate_to_agent`, no `plan_sequential`/swarm; phase dir 151 is conductor ACI).
