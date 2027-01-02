# Issue tracker: Seeds + Terrarium + Mulch

Issues, specs, and plans for this repo live git-natively in **Seeds** (`seeds`, `.seeds/`), with **Terrarium** (`terrarium`) providing dependency-graph analysis, topological triage ranking, and parallel track planning over `.seeds/`, and **Mulch** (`mulch`, `.mulch/`) recording structured expertise, decisions, failure resolutions, and session outcomes.

Never hand-edit `.seeds/*.jsonl` or `.mulch/expertise/*.jsonl`; always use the `seeds` and `mulch` CLIs (which handle file locking, schema validation, and deduplication).

> **PATH note for `tr`**: In the devenv toolchain, `tr` resolves to `terrarium` (`~/.devenv/profile/bin/tr`), shadowing POSIX `/usr/bin/tr`. Use `terrarium` explicitly in minimal non-devenv shells, and call `/usr/bin/tr` explicitly whenever POSIX character translation is needed in shell pipelines.

## Session lifecycle

- **Start of session**: run `seeds prime` and `mulch prime` (or `mulch prime --files <paths...>`) to load tracker workflow rules and relevant expertise records; run `terrarium triage --json` (or `terrarium graph --open-only`) when selecting or ordering ready work.
- **Before finishing**: close or file follow-up seeds (`seeds close`, `seeds create --from <id>`), record durable learnings or decisions in Mulch (`mulch learn`, `mulch record <domain> ... --evidence-seeds <id>`), and commit state changes when appropriate (`seeds sync`, `mulch sync`).

## Conventions (Seeds `seeds`)

- **Create an issue**: `seeds create --title "..." --type <task|bug|feature|epic> --priority <0-4> --description "..." --labels "l1,l2"`. Add `--from <id>` for non-blocking provenance when discovered while working on `<id>`.
  - For `/triage` category roles, use label `bug` (with `--type bug`) or `enhancement` (with `--type feature`).
- **Read an issue**: `seeds show <id> --json` (or `seeds show <id> --format markdown`).
- **List / filter issues**:
  - Open / active: `seeds list --status open --json`, `seeds list --status in_progress --json`
  - Ready (open with no unresolved blockers): `seeds ready --json`
  - Unlabeled: `seeds list --unlabeled --json`
  - By label: `seeds list --label <label> --json` (all labels) or `seeds list --label-any <l1>,<l2> --json` (any label)
  - Search: `seeds search "<query>" --json`
- **Claim work**: `seeds update <id> --claim --as <agent>` (atomically transitions `open` -> `in_progress` and sets `assignee`; fails if already claimed).
- **Apply / remove labels**: `seeds label add <id> <labels...>` and `seeds label remove <id> <labels...>` (or `seeds update <id> --add-label ... --remove-label ...`).
- **Comment / append triage notes or agent briefs**: Seeds stores issue text in `description` rather than a separate comments collection. Read the existing `description` via `seeds show <id> --json`, append a dated section (`## Triage Notes`, `## Agent Brief`, or `## Comments`) preserving prior content, and write back with `seeds update <id> --description "..."`.
- **Parent-child (specs & plans)**: create the parent spec/epic with `seeds create --type epic ...`. Manage ordered child tickets with `seeds plan create <epic-id>` + `seeds plan adopt <plan-id> <child-ids...>` (or spawn children directly via `seeds plan submit <epic-id>`), and pass `--from <epic-id>` when creating children manually.
- **Blocking / dependencies**: `seeds dep add <child-id> <blocker-id>` (or `seeds block <child-id> --by <blocker-id>`); remove with `seeds dep remove <child-id> <blocker-id>` (or `seeds unblock <child-id>`). Inspect via `seeds dep list <id>` and `seeds blocked --json`. `seeds ready` automatically excludes blocked issues.
- **Close**: append any final summary to `description` if needed, then `seeds close <id> --reason "..."`.
- **Commit tracker changes**: `seeds sync` stages and commits `.seeds/`.

## Graph analysis & prioritization (Terrarium `terrarium`)

Terrarium reads `.seeds/issues.jsonl` directly (pass `-d <dir>` when inspecting another checkout's `.seeds/`):

- **Rank ready work**: `terrarium triage --json [--limit <n>]` — ranks unblocked issues using PageRank, betweenness centrality, and critical-path length. Use this when answering "what's ready for agents to pick up?" or choosing the highest-leverage next ticket.
- **Inspect dependency trees & bottlenecks**:
  - `terrarium graph --open-only` (or `--json` / `--dot`) — dependency tree of open issues
  - `terrarium graph --critical-path` — longest dependency chain
  - `terrarium graph --bottlenecks` — high-betweenness blockers holding up downstream work
- **Plan parallel execution tracks**: `terrarium plan --json` — partitions work into independent parallel tracks (ideal before dispatching disjoint Orca workers).
- **Audit priority vs. topology**: `terrarium priority --json` — flags issues whose `P0`–`P4` priority under-weights their blocking impact in the graph.
- **Validate graph health & metrics**: `terrarium insights --json` — checks cycles, density, articulation points, slack, and centrality metrics after decomposing specs into tickets.
- **Board & history views**: `terrarium kanban [--json]` for status columns; `terrarium diff [--json]` to compare graph state against a prior git ref.

## Expertise & outcome tracking (Mulch `mulch`)

- **Query prior context**: `mulch prime`, `mulch query [domain] --format markdown`, or `mulch search "<query>"`.
- **Record insights / decisions / failures**:
  `mulch record <domain> --type <convention|pattern|failure|decision|reference|guide> --description "..." --evidence-seeds <id>`
  (for `decision`, prefer `--title "..." --rationale "..."`; for `failure`, provide `--description "..." --resolution "..."`).
- **Commit expertise changes**: `mulch sync` validates, stages, and commits `.mulch/`.

## Pull requests as a triage surface

**PRs as a request surface: no.** _(Pull requests are managed through `gh-ops` and repository PR workflows rather than Seeds triage.)_

## When a skill says "publish to the issue tracker"

Create the issue(s) in Seeds via `seeds create` (wiring any parent plan or blockers via `seeds plan` / `seeds dep add`). When publishing a multi-ticket dependency graph (e.g. `/to-tickets`), run `terrarium insights --json` and `terrarium priority --json` to verify there are no dependency cycles and priorities align with critical-path blockers. Record accompanying domain or tactical decisions in Mulch with `--evidence-seeds <id>`, and sync `.seeds/` / `.mulch/` per repository commit rules.

## When a skill says "fetch the relevant ticket"

Read it with `seeds show <id> --json` (and check linked Mulch records with `mulch search <id>` and dependency context with `seeds dep list <id>` / `terrarium graph --open-only`).

## Wayfinding operations

Used by `/wayfinder`. The **map** is an epic seed + plan with **child** seeds as tickets.

- **Map**: `seeds create --type epic --labels wayfinder:map --title "..." --description "..."`, paired with `seeds plan create <map-id>` to track child ordering.
- **Child ticket**: `seeds create --type task --labels wayfinder:<type> --from <map-id> --title "..." --description "..."` (`wayfinder:research` / `wayfinder:prototype` / `wayfinder:grilling` / `wayfinder:task`), adopted into the map plan via `seeds plan adopt <plan-id> <child-id>`.
- **Blocking**: `seeds dep add <child-id> <blocker-id>` (verify acyclic structure and critical path with `terrarium graph --open-only --critical-path` / `terrarium insights --json`).
- **Frontier query**: inspect `seeds plan show <map-id> --json` alongside `seeds ready --label-any wayfinder:research,wayfinder:prototype,wayfinder:grilling,wayfinder:task --json` and `terrarium triage --json` (or `terrarium plan --json` when fanning out parallel tracks); pick the first open, unblocked, unassigned (`status == "open"` and no `assignee`) child by plan order (breaking ties by `terrarium triage` score).
- **Claim**: `seeds update <id> --claim --as <agent>`, the session's first write.
- **Resolve**: append the answer under `## Answer` in the child's description (`seeds update <id> --description "..."`), close with `seeds close <id> --reason "<gist>"`, append a context pointer under `## Decisions so far` on `<map-id>`, and record durable learnings in Mulch (`mulch record <domain> ... --evidence-seeds <id>`).
