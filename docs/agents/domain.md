# Domain Docs

How the engineering skills should consume and record this repo's domain documentation and structured expertise when exploring the codebase.

## Before exploring, read these

- **Mulch (`.mulch/`)**: run `mulch prime` (or `mulch prime --files <paths...>` / `mulch query` / `mulch search`) if `.mulch/` exists to load structured conventions, patterns, failure resolutions, and decisions.
- **`GLOSSARY.md`** at the repo root: canonical domain vocabulary.
- **`docs/adr/`**: architectural decision records that touch the area you're about to work in.

If `GLOSSARY.md` or `docs/adr/` don't exist yet, **proceed silently**. Don't flag their absence; don't suggest creating them upfront. The `/domain-modeling` skill (reached via `/grill-with-docs` and `/improve-codebase-architecture`) creates them lazily when terms or high-ceremony architectural decisions actually get resolved.

## File structure

Single-context repo paired with Mulch, Seeds, and Seeds graph tools:

```
/
├── .mulch/                            ← structured conventions, tactical decisions, patterns, failures (`mulch`)
├── .seeds/                            ← git-native issue and plan tracking (`seeds`), analyzed via Seeds graph tools (`seeds graph`)
├── GLOSSARY.md                        ← pure domain vocabulary (created lazily)
└── docs/
    ├── adr/                           ← high-ceremony, hard-to-reverse architectural trade-offs (created lazily)
    └── agents/
```

## Where each kind of knowledge belongs

- **`GLOSSARY.md`**: pure domain concepts and vocabulary only (zero implementation details).
- **`docs/adr/`**: hard-to-reverse, surprising-without-context architectural trade-offs (per `/domain-modeling`).
- **Mulch (`mulch record <domain> --type ...`)**: operational conventions (`convention`), implementation patterns (`pattern`), tactical or day-to-day technical decisions (`decision`), failure modes (`failure`), and references/guides (`reference`, `guide`), linked with `--evidence-seeds <id>` or `--evidence-commit <sha>` when applicable.

## Use the glossary's vocabulary

When your output names a domain concept (in an issue title, a refactor proposal, a hypothesis, a test name), use the term as defined in `GLOSSARY.md`. Don't drift to synonyms the glossary explicitly avoids.

If the concept you need isn't in the glossary yet, that's a signal: either you're inventing language the project doesn't use (reconsider) or there's a real gap (note it for `/domain-modeling`).

## Flag ADR and Mulch decision conflicts

If your output contradicts an existing ADR in `docs/adr/` or an active `decision`/`convention` record in Mulch, surface it explicitly rather than silently overriding:

> _Contradicts ADR-0007 / Mulch record `mx-...` (...), but worth reopening because…_
