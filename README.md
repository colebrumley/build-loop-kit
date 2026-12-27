# Build Loop Kit

A common way to ask for engineering work across projects. Start with the problem. The agent finds the local rules, works out what's already decided and identifies what still needs you.

## Using an adopted project

| Ask in your own words | Expect |
| --- | --- |
| How does work land here? | The local process, where work stops and decisions you own. |
| I'm considering X. Explore it. | Options, tradeoffs and reasons to leave things alone. |
| Scope X. | A proposed outcome, boundaries, acceptance criteria and open decisions. |
| Design X. | A recommended approach and how to verify it. |
| Investigate X. | A bounded finding with evidence and limits. A negative result can finish the assignment. |
| Build X. | Follow-through to the authorized finish, including required reviews. |
| Where are we? | Progress, gaps and next owner. Ask to resume separately. |

“Scope it and stop for approval” and “Scope it and build it if the public API stays unchanged” delegate different decisions.

## Adopt on the next real assignment

1. Keep the current workflow as a baseline. Pin the kit revision. Provide [LOOP.md](LOOP.md) and [HANDOFF.md](HANDOFF.md) through the worker's entry point or incorporate their obligations directly. Projects choose how to satisfy them.
2. Link the local rules that supply the decisions below. Resolve missing defaults with the owner. Preserve existing safeguards and enforcement. Use root `BUILD.md` only if the rules have no home.
3. Adopt [handoff](HANDOFF.md). Name the authoritative record, who transfers responsibility and how a successor safely resumes. Keep existing storage if it meets those obligations.
4. Give the agent the actual request. As the caller, check what reaches the intended destination. Use [field feedback](FEEDBACK.md) if you have to intervene, the result falls short or a step wastes work.

### Example project defaults

| Decision | Example for a team delivering green PRs |
| --- | --- |
| Scope and design | An approved ticket sets scope. Public API changes require design review. |
| Authority | The worker may push the assigned branch and open a PR. Only the maintainer merges. |
| Acceptance | Require current main, mergeability, passing CI and approval on the current revision. |
| Delivery | Answer every human and automated comment. Fix valid findings, explain declines and resolve discussions. Stop at green. |
| Handoff | The issue tracks ownership and links the PR. The lead confirms release and assigns the successor, who verifies the current head and outstanding checks before continuing. |

A tested local change or an investigation report can be the finish elsewhere. The caller schedules work, isolates concurrent writers and checks the combined result before integration.
