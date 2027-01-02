---
name: executing-plans
description: Drive a plan step-by-step to completion with validation.
---

# Executing plans

Turn approved plans into commits. Combines trellis (state), seeds (issues), mulch (prior art), and the build/test loop.

## Workflow

- **Verify**: Confirm state with `tl plan show <slug>` and `seeds show <issue-id>`.
- **Isolate**: Ensure you are in the plan's feature worktree.
- **Run**:
    1. Mark active: `tl plan start <slug>`
    2. Start workflow tracking: `ctx_workflow(action: "start", name: "<slug>")`
    3. Iterate:
        - Edit
        - Build: `bun run scripts/build.ts`
        - Test: `bun test`
        - Evidence: `ctx_workflow(action: "evidence_add", key: "step-<id>", value: "passed build/test")`
        - Commit: `git commit -m "<msg>"`
        - Record: `tl plan update <slug> --step-note "<step-id>: done"`
    4. Complete: `tl plan complete <slug> --summary "<outcome>"`
    5. Finalize workflow: `ctx_workflow(action: "complete")`
    6. Close: `seeds close <issue-id>`
    7. Unblock dependents: `seeds unblock --all <issue-id>` (or per-dep: `seeds unblock <dep-id> --from <issue-id>`)

## Rules
- One commit per plan step. No squashing.
- Never advance past failing build/test.
- Use CLIs for state (`seeds`, `tl`). Never modify or read storage directories directly.
- Record surprises in `mulch` immediately.
