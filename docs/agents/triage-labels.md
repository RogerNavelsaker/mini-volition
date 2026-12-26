# Triage Labels

The skills speak in terms of five canonical triage roles. This file maps those roles to the actual label strings used in Seeds (`sd label add <id> <label>` / `sd label remove <id> <label>`).

| Label in mattpocock/skills | Label in our tracker | Meaning                                  |
| -------------------------- | -------------------- | ---------------------------------------- |
| `needs-triage`             | `needs-triage`       | Maintainer needs to evaluate this issue  |
| `needs-info`               | `needs-info`         | Waiting on reporter for more information |
| `ready-for-agent`          | `ready-for-agent`    | Fully specified, ready for an AFK agent  |
| `ready-for-human`          | `ready-for-human`    | Requires human implementation            |
| `wontfix`                  | `wontfix`            | Will not be actioned                     |

Category roles use the label strings `bug` (paired with `--type bug`) and `enhancement` (paired with `--type feature`).

When a skill mentions a role (e.g. "apply the AFK-ready triage label"), apply the corresponding label string from this table via `sd label`. Seeds accepts labels directly on issues without separate label pre-creation.

During `/triage`, combine label filters (`sd list --unlabeled --json`, `sd list --label needs-triage --json`, `sd ready --label ready-for-agent --json`) with Terrarium (`tr triage --json`, `tr priority --json`, `tr graph --bottlenecks`) to rank ready tickets and align issue priority (`P0`–`P4`) with dependency-graph bottlenecks.
