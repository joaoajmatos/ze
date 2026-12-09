---
paths:
  - "apps/ze-web/**"
  - "packages/ze-ui/**"
  - "packages/ze-client/**"
  - "core/kernel/ze-components/**"
---

# ze-web (React) conventions

> Moved out of the root `AGENTS.md` so it loads only when relevant. Claude Code loads it through `.claude/rules/web.md`; other agents read it when `AGENTS.md` points here.

Read this before you change `apps/ze-web`, `packages/ze-ui` or `packages/ze-client`. Workspace UI rules are in [runtime.md](runtime.md#workspace).

## ze-web (React / FSD)

`apps/ze-web/src/` follows **Feature-Sliced Design**. Layer order (higher may import lower, never reverse):

```
pages → widgets → features → entities → shared
```

**Query hooks** — always in `entities/<name>/api/use<Name>Query.ts`, exported from `entities/<name>/index.ts`. Widgets import from the entity index, never call SDK directly.

**Mutations** — entity-bound mutations in `entities/<name>/api/use<Name>Mutation.ts`; side-effect features (delete, export) in `features/<name>/api/use<Name>.ts`.

**Format / util helpers** — in `<slice>/lib/format.ts` within the slice that owns them. Do not add to `shared/lib/` unless used by ≥ 2 unrelated slices.

**SDK types** — import `type { Foo }` directly from `@myguyze/ze-client` in any layer; no re-export wrapper needed.

**Tailwind opacity** — non-standard steps must use arbitrary-value syntax: `bg-white/[0.03]` not `bg-white/3`. Standard steps (5, 10, 15, 20 …) use the shorthand form.

**Routes** — five places (World, Ask, Doing, Mind, Governance) declared in `shared/config/places.ts` (with the old-route redirect table) and built into `app/router/routes.tsx`. Plugin routes injected at runtime via `GET /api/v0/ui/manifest`.

## Web facts and preferences

- `apps/ze-web` follows Feature-Sliced Design: `pages → widgets → features → entities → shared`; query hooks live in `entities/<name>/api/`.
- Web places (phase 183): World, Ask, Doing, Mind, Governance. All five have their own pages, no interim file remains and the prototype route is gone: `/` is the World page (Needs you and Doing now sit in the shell rail under Presence); Ask is the Assemble canvas in `pages/ask/ui/AskPage.tsx` (187); `/doing` holds Needs you, Goals, Workflows, Runs and Skills, `/doing/goals/:id` and `/doing/workflows/:id` the detail pages, and `/doing/goals`, `/doing/workflows`, `/doing/skills` redirect to `/doing#goals|workflows|skills`; `/mind` holds Beliefs, People, entity search and Procedures, and `/mind/:entityId` the entity view. The Ask bar on every place but Ask opens a contextual overlay that sends on the thread selected in Ask.
- Plugins add no pages. `ZePlugin.ui_contributions()` returns modules (bound to a slot: `mind.entity`, `doing.run`, `governance.connections`), Ask presets and settings sections; `ze-web` reads them from `GET /api/v0/ui/manifest` and loads a module's tree from `GET /api/v0/ui/modules/{module_id}`; plugin REST routes mount via `rest_routes()`.
- Chat inline UI uses `ze-components` `render_*` tools (card, chart, choice group, confirm, connect account, connections, consent, form, keyed table, list, metric, progress, review, sparkline, stat row, table, timeline) rendered by `PrimitiveRenderer` below message bubbles. Agents list the ones they need: the companion lists ten (table, chart, metric, timeline, form, choice group, consent, connect account, review, connections), research lists table and chart, finance lists confirm, list, metric and chart, calendar lists timeline and form, goals list progress and card. Each agent's instructions say prose is the default. Button actions are typed (`ask`, `tool`, `navigate`, `compose`); a tool action runs through the write gates via the `ui_action` frame.
- Chat chrome: the trace is a module on the Ask canvas (a rail beside the answer, a dialog on phones), named **trace** (not "Ze's Mind"); sessions live in the Ask rail. Do not duplicate page titles already shown in the top bar.
