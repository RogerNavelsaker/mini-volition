---
name: triage-work
description: Selects the highest-leverage task from the project graph. Replaces graph-theory triage tools (BV) by analyzing Seeds dependencies, priorities, and labels to identify the "ready" work that unblocks the most downstream tasks.
---

# Triage work

Operate "one layer up" by analyzing the work frontier. Don't just pick the first task; use the graph-based ranking to identify the highest-leverage task that spins the flywheel fastest.

## Flow

1. **Analyze the frontier**:
   ```
   terrarium triage --limit 5
   ```
   This ranks "ready" tasks by PageRank + betweenness + critical path score.

2. **Select and Claim**:
   - Pick the top-ranked task.
   - Transition to `in_progress`:
     ```
     seeds update <issue-id> --status in_progress --assignee <agent>
     ```

3. **Announce intent** (multi-agent only — skip in solo sessions):
   - Use `ctx_agent` to signal to other agents:
     ```typescript
     ctx_agent({
       action: "post",
       category: "status",
       message: "Starting work on high-leverage foundation (ranked top by terrarium triage)."
     })
     ```

4. **After closing a task**, unblock its dependents:
   ```
   seeds close <issue-id>
   seeds unblock <dependent-id> --from <issue-id>   # repeat for each downstream issue
   ```
   Then re-triage — scores shift when blockers clear.

## Rules

- Always check `seeds blocked` if top triage results are blocked.
- If no tasks are ready, move to **Plan Space** (`scoping-changes`) to create new work.
- Re-triage after every 3–5 closed tasks; closing a blocker can move previously low-ranked tasks to the top.
- `seeds unblock --all` removes all closed blockers in one call if you don't need per-blocker control.
