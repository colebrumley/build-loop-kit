# Handoff

Every adoption must define where an assignment is recovered, who controls ownership and what permits work to resume. Use the project's existing issue, task, stage record or other durable source accessible to the next owner. Link supporting evidence. Keep one authoritative account of who's responsible.

## Transfer responsibility

1. **Current owner** — keep the assignment recoverable as work changes. Before a pause, change of owner or delivery, preserve the result and update the record. Identify the next action and owner, give them the record location and stop writing when yielding. Requesting review alone does not transfer responsibility for follow-up.
2. **Caller** — confirm the prior writer has stopped and cannot resume independently. Assign one successor, possibly yourself. Silence, an old timestamp and a failed connection never grant ownership.
3. **Successor** — take ownership explicitly in the same record. Reconcile the brief, permissions, workspace, pending edits, evidence and actual effects before acting. After interruption, recover missing facts with the caller. If ownership, authority or effects remain unclear, hold affected work. Never replay an uncertain action blindly.

A completed assignment can use its ordinary delivery record. A pause or transfer keeps the same assignment, limits and failure history.

## What must survive

- **Assignment** — original request, approved changes, current permissions, acceptance and agreed stop.
- **Position** — owner, status, workspace, exact result, unfinished edits and live resources.
- **Evidence** — checks and reviews tied to the result, failed approaches, consequential actions and outcomes. Record intent before actions that would be unsafe to repeat.
- **Next** — outstanding work, uncertainty, who acts and what decision or event permits progress.

Existing records can supply all four. No duplicate form is needed.

## File fallback for linked Git worktrees

For cooperative workers sharing one machine, use a unique task ID matching `[a-z0-9]+(-[a-z0-9]+)*` and a distinct owner per attempt. Ensure `build-loop/` exists under the directory returned by `git rev-parse --path-format=absolute --git-common-dir`. Separate clones need shared storage.

Create `build-loop/<id>/` exclusively with plain `mkdir` for new work. On failure stop without writing. Reuse it only on authorized resumption or transfer. Only the owner updates `state.md` there by atomic replacement via a sibling temporary file. Record the workspace, branch, base and current revisions. Retain it through recovery and never recycle IDs.

Isolate concurrent writers and mutable resources. Avoid shared stash. Exclude nested worktrees from staging, checks and cleanup. Secure pending edits, reachable commits and evidence before removing a workspace.
