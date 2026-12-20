# Architecture decision records

| ADR | Decision | Status |
|---|---|---|
| [0001](0001-separate-codex-native-repository.md) | Publish a separate Codex-native repository | Partially superseded by ADR 0002 |
| [0002](0002-progressive-disclosure-rulebook.md) | Preserve all 49 source rules through a lean router and sixteen skills | Accepted |
| [0003](0003-non-blocking-review-pipeline.md) | Port the non-blocking review pipeline (source 0.1.14): rule 3.5 as the fiftieth rule, a capability-based roster with one owner and a Strong tier | Accepted; amended by ADR 0004 |
| [0004](0004-port-repaired-after-deep-review.md) | Repair the port after its deep review failed it: the ceiling as an admission rule with normative worked cases (source 0.1.15), an installer preflight for nested files, rules own assignments and the roster owns selection | Accepted |
| [0005](0005-the-local-layer.md) | Customizations live in one local file the installer never touches: `playbook-local.md`, three kinds of entry, and a mechanical staleness check that refuses the install | Accepted |
| [0006](0006-verifiable-local-overrides.md) | Bind every local Override to a unique Markdown section, digest, and minimum-length quote | Accepted; supersedes ADR 0005's staleness-check portion |
| [0007](0007-local-layer-restore-compatibility.md) | Preserve external local symlinks but refuse links into replaced destinations; restore only a checkpoint with the complete known active router | Accepted |
| [0008](0008-local-layer-chain-and-transaction-rollback.md) | Guard every local-file path hop through managed destinations and use exact originals for install rollback | Accepted |
| [0009](0009-hygiene-and-router-laws.md) | Port source 0.1.20–0.1.21: hygiene as a seventeenth skill, the refusal and worktree laws in the always-loaded router, economy mode defined by capability | Accepted |
| [0010](0010-approvals-are-destructive-only.md) | Only destructive actions need approval: plan gate, publication, datastore and configuration asks removed from the router and skills | Accepted |
| [0011](0011-dev-modes.md) | Port source 0.1.23: dev modes as rules 14.1–14.8 in their own skill, and an owner-only `$codex-playbook-dev-mode` command whose `agents/openai.yaml` disables implicit invocation | Accepted |

- [0012 — Shared file task dashboard](0012-shared-file-task-dashboard.md): concurrent Codex task snapshots in one refreshing local browser view.
- [0013 — Batch the mechanical review](0013-batch-the-mechanical-review.md): automated checks per task; mechanical and deep review side by side per batch of 5–15 tasks or about 2,000 lines.
- [0014 — Qualified Fast configuration for mechanical review](0014-qualified-fast-configuration-for-mechanical-review.md): the owner's admission plus a recorded comparison qualifies a Fast configuration for the mechanical review seat; Claude Haiku 5.5 recorded.
- [0015 — No build output in memory; heavy work waits](0015-no-build-output-in-memory-and-heavy-work-waits.md): build output never lives on a memory-backed filesystem, a lane removes the private target it created, hygiene runs on a memory floor, and new rule 9.7 reads load as a factor of the cores in three bands.

- [0016 — Batch validation and separate retained evidence](0016-validation-batching-and-retention.md): focused task checks, one broad batch run, independent receipt review and explicit artifact retention.

- [0017 — Bounded execution and visible progress](0017-bounded-execution-and-visible-progress.md): scoped checks, bounded retries, accountable coordination, task staleness and recorded storage placement.

- [0018 — Project dashboard and explicit agent context](0018-project-dashboard-and-agent-context.md): compact project navigation, backward-compatible agent details and a packaged opener.

- [0019 — All-project activity and declared plans](0019-all-project-activity-and-declared-plans.md): modern Now view, honest small charts and explicit session-owned project plan declarations.

- [0020 · Archive the shared board](0020-dashboard-archive.md)
