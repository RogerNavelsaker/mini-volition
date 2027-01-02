# Issue tracker: Seeds + Terrarium + Mulch

Issues, specs, and plans for this repo live git-natively in **Seeds** (`sd`, `.seeds/`), with **Terrarium** (`tr` / `terrarium`) providing dependency-graph analysis, topological triage ranking, and parallel track planning over `.seeds/`, and **Mulch** (`ml`, `.mulch/`) recording structured expertise, decisions, failure resolutions, and session outcomes.

Never hand-edit `.seeds/*.jsonl` or `.mulch/expertise/*.jsonl`; always use the `sd` and `ml` CLIs (which handle file locking, schema validation, and deduplication).

> **PATH note for `tr`**: In the devenv toolchain, `tr` resolves to `terrarium` (`~/.devenv/profile/bin/tr`), shadowing POSIX `/usr/bin/tr`. Use `terrarium` explicitly in minimal non-devenv shells, and call `/usr/bin/tr` explicitly whenever POSIX character translation is needed in shell pipelines.

## Session lifecycle

- **Start of session**: run `sd prime` and `ml prime` (or `ml prime --files <paths...>`) to load tracker workflow rules and relevant expertise records; run `tr triage --json` (or `tr graph --open-only`) when selecting or ordering ready work.
- **Before finishing**: close or file follow-up seeds (`sd close`, `sd create --from <id>`), record durable learnings or decisions in Mulch (`ml learn`, `ml record <domain> ... --evidence-seeds <id>`), and commit state changes when appropriate (`sd sync`, `ml sync`).

## Conventions (Seeds `sd`)

- **Create an issue**: `sd create --title "..." --type <task|bug|feature|epic> --priority <0-4> --description "..." --labels "l1,l2"`. Add `--from <id>` for non-blocking provenance when discovered while working on `<id>`.
  - For `/triage` category roles, use label `bug` (with `--type bug`) or `enhancement` (with `--type feature`).
- **Read an issue**: `sd show <id> --json` (or `sd show <id> --format markdown`).
- **List / filter issues**:
  - Open / active: `sd list --status open --json`, `sd list --status in_progress --json`
  - Ready (open with no unresolved blockers): `sd ready --json`
  - Unlabeled: `sd list --unlabeled --json`
  - By label: `sd list --label <label> --json` (all labels) or `sd list --label-any <l1>,<l2> --json` (any label)
  - Search: `sd search "<query>" --json`
- **Claim work**: `sd update <id> --claim --as <agent>` (atomically transitions `open` -> `in_progress` and sets `assignee`; fails if already claimed).
- **Apply / remove labels**: `sd label add <id> <label>` and `sd label rm <id> <label>` (or `sd update <id> --add-label ... --remove-label ...`).
- **Comment / append triage notes or agent briefs**: Seeds stores issue text in `description` rather than a separate comments collection. Read the existing `description` via `sd show <id> --json`, append a dated section (`## Triage Notes`, `## Agent Brief`, or `## Comments`) preserving prior content, and write back with `sd update <id> --description "..."`.
- **Parent-child (specs & plans)**: create the parent spec/epic with `sd create --type epic ...`. Manage ordered child tickets with `sd plan create <epic-id>` + `sd plan adopt <plan-id> <child-ids...>` (or submit a JSON plan file for an existing parent issue with `sd plan submit <seed-id> --plan <plan.json>`), and pass `--from <epic-id>` when creating children manually.
- **Blocking / dependencies**: `sd dep add <child-id> <blocker-id>` (or `sd block <child-id> --by <blocker-id>`); remove with `sd dep remove <child-id> <blocker-id>` (or `sd unblock <child-id>`). Inspect via `sd dep list <id>` and `sd blocked --json`. `sd ready` automatically excludes blocked issues.
- **Close**: append any final summary to `description` if needed, then `sd close <id> --reason "..."`.
- **Commit tracker changes**: `sd sync` stages and commits `.seeds/`.

## Graph analysis & prioritization (Terrarium `tr` / `terrarium`)

Terrarium reads `.seeds/issues.jsonl` directly (pass `-d <dir>` when inspecting another checkout's `.seeds/`):

- **Rank ready work**: `tr triage --json [--limit <n>]` — ranks unblocked issues using PageRank, betweenness centrality, and critical-path length. Use this when answering "what's ready for agents to pick up?" or choosing the highest-leverage next ticket.
- **Inspect dependency trees & bottlenecks**:
  - `tr graph --open-only` (or `--json` / `--dot`) — dependency tree of open issues
  - `tr graph --critical-path` — longest dependency chain
  - `tr graph --bottlenecks` — high-betweenness blockers holding up downstream work
- **Plan parallel execution tracks**: `tr plan --json` — partitions work into independent parallel tracks (ideal before dispatching disjoint Orca workers).
- **Audit priority vs. topology**: `tr priority --json` — flags issues whose `P0`–`P4` priority under-weights their blocking impact in the graph.
- **Validate graph health & metrics**: `tr insights --json` — checks cycles, density, articulation points, slack, and centrality metrics after decomposing specs into tickets.
- **Board & history views**: `tr kanban [--json]` for status columns; `tr diff [--json]` to compare graph state against a prior git ref.

## Expertise & outcome tracking (Mulch `ml`)

- **Query prior context**: `ml prime`, `ml query --domain <domain> --format markdown`, or `ml search "<query>"`.
- **Record insights / decisions / failures**:
  `ml record <domain> --type <convention|pattern|failure|decision|reference|guide> --description "..." --evidence-seeds <id>`
  (for `decision`, prefer `--title "..." --rationale "..."`; for `failure`, provide `--description "..." --resolution "..."`).
- **Commit expertise changes**: `ml sync` validates, stages, and commits `.mulch/`.

## Pull requests as a triage surface

**PRs as a request surface: no.** _(Pull requests are managed through `gh-ops` and repository PR workflows rather than Seeds triage.)_

## When a skill says "publish to the issue tracker"

Create the issue(s) in Seeds via `sd create` (wiring any parent plan or blockers via `sd plan` / `sd dep add`). When publishing a multi-ticket dependency graph (e.g. `/to-tickets`), run `tr insights --json` and `tr priority --json` to verify there are no dependency cycles and priorities align with critical-path blockers. Record accompanying domain or tactical decisions in Mulch with `--evidence-seeds <id>`, and sync `.seeds/` / `.mulch/` per repository commit rules.

## When a skill says "fetch the relevant ticket"

Read it with `sd show <id> --json` (and check linked Mulch records with `ml search <id>` and dependency context with `sd dep list <id>` / `tr graph --open-only`).

## Wayfinding operations

Used by `/wayfinder`. The **map** is an epic seed + plan with **child** seeds as tickets.

- **Map**: `sd create --type epic --labels wayfinder:map --title "..." --description "..."`, paired with `sd plan create <map-id>` to track child ordering.
- **Child ticket**: `sd create --type task --labels wayfinder:<type> --from <map-id> --title "..." --description "..."` (`wayfinder:research` / `wayfinder:prototype` / `wayfinder:grilling` / `wayfinder:task`), adopted into the map plan via `sd plan adopt <plan-id> <child-id>`.
- **Blocking**: `sd dep add <child-id> <blocker-id>` (verify acyclic structure and critical path with `tr graph --open-only --critical-path` / `tr insights --json`).
- **Frontier query**: inspect `sd plan show <map-id> --json` alongside `sd ready --label-any wayfinder:research,wayfinder:prototype,wayfinder:grilling,wayfinder:task --json` and `tr triage --json` (or `tr plan --json` when fanning out parallel tracks); pick the first open, unblocked, unassigned (`status == "open"` and no `assignee`) child by plan order (breaking ties by `tr triage` score).
- **Claim**: `sd update <id> --claim --as <agent>`, the session's first write.
- **Resolve**: append the answer under `## Answer` in the child's description (`sd update <id> --description "..."`), close with `sd close <id> --reason "<gist>"`, append a context pointer under `## Decisions so far` on `<map-id>`, and record durable learnings in Mulch (`ml record <domain> ... --evidence-seeds <id>`).
