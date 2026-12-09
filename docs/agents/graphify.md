---
paths:
  - "graphify-out/**"
  - "scripts/graphify_reexports.py"
  - ".opencode/plugins/graphify.js"
---

# graphify

> Moved out of the root `AGENTS.md` so it loads only when relevant. Claude Code loads it through `.claude/rules/graphify.md`; other agents read it when `AGENTS.md` points here.

Read this before you use graphify for blast radius, callers or boundary checks.

Full-repo knowledge graph lives at `graphify-out/` (`graph.json`, `GRAPH_REPORT.md`,
`graph.html`). Keep the corpus at repo root — do not rebuild on a subfolder unless
explicitly asked. AST extraction is free; semantic extraction only covers docs/specs.

**What it is:** an import/call graph with community detection — not a reasoning layer.
It will not invent DI wiring, shared SQL tables, or “why this design exists.” Prefer
specs/`AGENTS.md` and `docs/agents/` for architecture intent.

**When to use it (prefer in this order):**
1. `graphify affected "<ExactSymbol>" --depth 2` — reverse traversal: everything that
   imports/calls/uses the symbol (blast radius of a change)
2. `graphify explain "<ExactSymbol>"` — who imports/calls a known type or function
3. `graphify path "<A>" "<B>"` — shortest structural path between two exact symbols
4. `graphify-out/GRAPH_REPORT.md` / `graphify god-nodes` — hubs, import cycles (broad scan)
5. `graphify query "<question>" --budget 800` — only with concrete symbol/file names;
   raise `--budget` if truncated. Broad NL queries on this monorepo are noisy.

**When not to lead with graphify:** open-ended “how does X work?”, “why?”, or
behavior that isn’t an import/call edge (SQL predicates, YAML config, WS frame
shapes). Use Grep / Read / specs instead, then optionally confirm with `explain`.

**In the multi-agent workflow (Maestri floors):**
- *Spec Architect* — run `affected` on every symbol a phase changes and put the
  blast radius (callers by package) in the scope write-up and plan.
- *Engineers* — run `affected` before changing a signature, Protocol, or shared type,
  and update every caller in the same change.
- *Reviewers* — run `affected` on each changed public symbol to find callers the diff
  did not touch, and `path "<plugin module>" "ze_core"` (or any forbidden pair from the
  dependency graph) to catch boundary violations an import grep misses.
- *Docs Steward* — use `god-nodes` and `GRAPH_REPORT.md` to check architecture docs
  name the real hubs and package edges.
- After a query that helped or misled, record it, always with `--memory-dir` pointing
  at the ground checkout (a floor's own `graphify-out/memory/` is deleted when the floor
  lands, so outcomes saved there are lost):
  `graphify save-result --question "…" --answer "…" --type query --outcome useful|dead_end|corrected --memory-dir /Users/joaoamatos/coding/ze/graphify-out/memory`.
  The weekly docs sweep runs `graphify reflect --memory-dir /Users/joaoamatos/coding/ze/graphify-out/memory`
  to turn these into lessons.

**Keep it fresh:** `graphify update .` is AST-only, free, and takes about a minute. Run
`python scripts/graphify_reexports.py` right after it. graphify does not follow `ze_sdk`
re-exports or aliased imports, so it leaves about 900 sourceless "phantom" nodes and
`affected` and `explain` under-report. The script resolves each import to the defining
symbol, repoints the phantom edges, adds the missing `imports` and `calls` edges (including
module-level `log = get_logger(__name__)`), and renames spec-doc nodes that share a name with a
unique code symbol to `<name> (spec)` so `affected GoalStore` finds one node. It is idempotent,
takes about 10 seconds, and `--dry-run` prints counts without writing. Third-party phantoms
(`Any`, `UUID`, `FastAPI`, …) stay. Run it after `graphify update .` on a floor too: inside a
floor (a git worktree) `update` writes node ids prefixed with the ground path and leaves edgeless
phantoms that make `affected` answer "No unique node match". The Maestro runs both commands on
the ground checkout after every landed floor, so new floors start from a current graph. On a floor, run it in your checkout before structural
queries once your own changes matter. Do not run it on every commit. Full rebuild only
when the graph is missing or badly stale. `graphify-out/` is gitignored — local/cache only.
OpenCode agents get a one-line reminder from `.opencode/plugins/graphify.js`.

When the user types `/graphify`, follow the graphify skill before other exploration.
