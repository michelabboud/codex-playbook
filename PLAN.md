# Plan

## Shared dashboard retirement · authorized 2026-12-20 · done 2026-12-20

The shared dashboard is archived for all projects and sessions. Startup messages,
automatic opening and task publishing are disabled. Progress stays in the
conversation and project records. Existing history is preserved.

## Task — All-project activity and declared plans (authorized 2026-11-03)

**Status:** done 2026-11-03; integrated verification and both independent source reviews accepted. Production local dashboard; one task/checkpoint, no phase release.
User requested all proposed visual improvements, all-project active work, small
graphs and an explicitly declared current project plan. Root holds VERSION for
0.1.24 and owns docs, integration and publication. UI lane owns dashboard.html
and test_dashboard_ui.py; backend lane owns dashboard.py and test_dashboard.py.
No overlapping writers, new dependencies, worktrees, daemon or transcript bridge.

Default Now view spans every project. Project tabs remain; active tasks, stale
reported work and blockers are distinct. Small charts count recorded task events
and current task statuses; no estimated duration, fabricated heartbeat or token
metrics. Quiet visual hierarchy, responsive bounded panes, keyboard navigation,
search/filter controls and preserved navigation remain acceptance requirements.

Plans are explicit complete declarations in session history under project_plan,
with no v1 schema changes or implicit file discovery. Each session owns its
declaration; competing declarations remain visible rather than silently choosing
a project owner. Plan phase, steps, source, next action and declaration age are
visible; missing plans say Not declared. Root documents the exact data contract
in ADR0019 before workers start. Existing state/history is preserved. Test changed
behavior, run one aggregate integration check, then independent scoped reviews
and checkpoint publication. Retain under 10 MiB evidence; installed replacement
remains separate and no cross-project data is read or deleted.

## Task — Project dashboard redesign and opener (authorized 2026-11-03)

**Status:** done 2026-11-03; composed verification and both focused review repairs accepted. Tasks run back to back through checkpoint publication.
**Mode/threat sketch:** production local dashboard, reported task data and safe
links only; preserve state/history, avoid script injection, incorrect worker
identity, unexpected launches and false live-monitoring claims. ADR0018 is the
design contract. User selected details plus native navigation where supported.

Root owns opener skill/router/package inventories/docs and integration. A scoped
UI worker owns dashboard HTML and its new UI behavioral tests. A backend worker
owns dashboard.py and existing test_dashboard.py, with a shared agent_context
contract. Two independent lanes, no shared-file writers, no worktrees or new
dependencies. Native agent messages deliver evidence and blockers; ten-minute
checkpoints and bounded attempts apply. Root integrates, runs the aggregate suite,
dispatches independent reviews and publishes the checkpoint before proposing any
protected installed replacement. Retained data budget: under 10 MiB plus existing
test fixture teardown; no transcript server or cross-project cleanup.

## Task — Bounded execution and visible progress (authorized 2026-11-03)

**Status:** done 2026-11-03; source verification and independent reviews accepted. Tasks run back to back through checkpoint publication.
**Mode/threat sketch:** production instruction package. Preserve secret handling,
deletion safeguards, independent review and truthful acceptance. Risks are stalled
work hidden by fresh heartbeats, duplicate writers, misleading progress, and loss
of retained data. No cleanup of other projects or automatic process termination.

One task, no phase release. Astra xhigh supplied a read-only policy design. Root
owns rule edits, ADR0017, guides, public summaries, versioning and verification.
Sol high owns only the dashboard helper, HTML and its tests; no shared-file edits.
Native completion messages return results; no new worktrees or background services.
After integration, independent mechanical and deep reviews assess one pinned
candidate and shared check receipts. Root resolves findings, records measured
limitations, and commits/tags/pushes. Installed replacement is a separate protected
operation; report local override compatibility before proposing it.

Acceptance: existing repository verification, behavioral dashboard staleness/count
tests, source review of policy consistency, and a guide to native inspection and
safe abandoned-worktree classification. Broad cross-project cleanup and empirical
model benchmarking are not claimed. Estimated new retained data: under 10 MiB;
test fixtures use existing run-owned temporary paths and their existing teardown.

## Task — Efficient validation and bounded retention (authorized 2026-11-02)

**Status:** done 2026-11-02; composed verification and independent mechanical/deep review accepted. Tasks run back to back through close-out.
**Mode/threat sketch:** production policy used by real users; data loss from overly broad cleanup and false acceptance from stale/shared evidence are the risks. Existing deletion authority, secret safeguards, isolation and risk/dependency gates remain.

One bounded task, no phase release: the policy lane owns skill text, ADR0016, guide and parity/visual summaries; root owns version allocation, repository verification, pinned independent review and checkpoint publication. Files are shared, so version/checkpoint edits are serialized. Native agent messages carry handbacks; root verifies source and persisted receipts. No Genie cleanup, harness edits, installed-policy replacement or new retention service is included. Existing automated verification covers packaging; do not add prose-matching tests.

## Task — Remove mandatory compile leases (authorized 2026-10-25)

**Status:** done 2026-10-25. Michel requested the source change and local installation.
This bounded rule correction changes build admission only: keep live load,
memory and disk checks and protect foreign processes. Root owns the source,
verification, checkpoint publication and backup-first installation. Independent
review reads the committed change. Tasks run back to back through local verification.


## Task — Shared browser build dashboard (authorized 2026-10-05)

**Status:** done, source published as `checkpoint/0.1.13`. Michel requested a reusable skill so all build work has
an automatically refreshing local browser task view, then extended it to
multiple Codex sessions posting to one shared board and distribution through
this repository. This is a Codex-native addition; the 64 numbered rule bodies
remain unchanged. It grants no new access or execution permissions.

- A scoped Sol implementation lane owns the self-contained dashboard skill,
  file-only shared state, session isolation, browser opening and behavioral
  checks. Producers post truthful snapshots; there is no autonomous scheduler.
- A second scoped Sol lane owns package inventory, router integration and
  isolated install/rollback/restore coverage. It copies validated skill files
  into `.agents/skills/codex-playbook-build-dashboard`.
- The coordinator owns version allocation, public records, live local board,
  independent forward validation, pinned-source review and checkpoint push.

Preserve concurrent session entries, original failure evidence and the
operator's local layer. Use standard-library Python and static HTML; no web
server or extra datastore is required. Browser refresh cannot prove that a
session is alive: show snapshot time and staleness explicitly. Root local skill
is already authorized; copying it here does not authorize a whole playbook
upgrade on the owner's machine. Installer tests use run-owned fake homes.

Review ledger (one task/batch): initial 264c source review returned two blocking
functional defects; both were repaired in bb2271. Independent successor review
found the removed post-registry HTML recognition check; 1378f4f restores it.
All original cold notes and failed fixtures remain retained. The final helper
suite has 24 passing tests; independent mechanical and deep focused reviews
accept 1378f4f. Final combined-tree verification passed 193 rulebook, 217 local-layer, 789 installer
checks and 24 helper tests. Remote main and peeled `checkpoint/0.1.13` both
resolved to f70ca00 immediately after the atomic push. This main-line receipt
follow-up retains the tag unchanged. See the close-out record for evidence paths.


## Task — Approval interruption repair (0.1.9)

**Status:** done 2026-09-30 — authorized by the owner's request to fix the
playbook and local Codex settings. Tasks run back to back without another go.

1. Coordinator: inspect effective settings, plugin instructions and active rules;
   preserve a private backup before targeted local configuration edits.
2. Scoped implementation agent: reconcile repository, workflow, collaboration
   skills and public rule summaries with the destructive-only approval table.
3. Coordinator: validate source and local-layer compatibility, apply identical
   targeted corrections to installed files, verify fresh Codex configuration.
4. Independent reviewer: review the pinned candidate; coordinator resolves
   findings, records limitations and publishes the task checkpoint.

File ownership is split between source skills/visual summaries (implementation)
and config, installation, records, version and Git (coordinator). Reviews and
tests remain required; genuine destructive actions and explicit user holds remain
gated. Native agent messages signal completion; the coordinator checks evidence.

Verification: 140 rulebook, 217 local-layer and 689 installer assertions passed.
Independent focused Sol xhigh review passed; its README wording correction is
included. Installed rules match source and fresh Codex prompt rendering confirms
the saved defaults. Existing worker permissions require session-side refresh;
their state was preserved, as recorded in the diagnosis report.

## Task — Port source 0.1.19–0.1.21 (0.1.7)

**Status:** done 2026-09-28 — the owner asked 2026-09-28 ("please update codex rules as well"). Decision: `docs/adr/0009-hygiene-and-router-laws.md`.

## Batch — The local layer (0.1.6)

**Status:** Source published as `checkpoint/0.1.6` — approved 2026-09-21 (the owner's word in conversation).
One batch of five tasks; tasks 2 and 3 touch `scripts/`, the risk-class files,
and take a deep review at task grain. The batch closes with a deep review on the
Strong tier from the second model family; nothing is pushed before it is ruled.

**Plan:** `docs/plans/2026-09-21-local-layer-plan.md`
**Decision:** `docs/adr/0005-the-local-layer.md`
**Review:** `docs/reviews/2026-09-21-local-layer-mechanical-review.md` ·
`…-validation.md` — mechanical, target `5c90bb6`: **FAIL**, one blocking
finding, five of five confirmed by the coordinator.

- [x] 1 · Rules text — the `AGENTS.md` local-layer paragraph, the self-update
  sentence corrected, one pointer line in all sixteen managed skills, asserted
  from the inventory — 2026-09-21.
- [x] 2 · `scripts/check-local.sh` and `tests/check_local_test.sh` — 2026-09-21.
- [x] 3 · The installer's source preflight, its refusal tests, and the local
  file's survival through install, `--replace-agents` and restore — 2026-09-21.
- [x] 4 · `templates/playbook-local.md`, `INSTALL.md`, and the
  `codex-playbook-self-update` skill — 2026-09-21.
- [x] 5 · Propagation and close-out at 0.1.6 — 2026-09-21.
- [x] 6 · The mechanical review's five findings repaired, with informational
  I1 and I2 — the parser scans code spans and fails closed, all 44 shared
  vectors run, the template ships no live entry, and finding 3's three
  guarantees are asserted — 2026-09-21. The repair was subsequently committed
  locally; its lane report is `LANE-B2-REPORT.md`.
- [x] Focused mechanical re-check of the repair, at the depth of the review
  that found the defect — final mechanical PASS at `fd2443f`, recorded in
  `docs/reviews/2026-09-23-gpt6-sol-symlink-chain-reviews.md`.
- [x] Deep review of the risk-class installer/checker repair and batch; findings
  ruled — the `fd2443f` deep FAIL was repaired, then focused deep PASS at
  `267dfb5`, recorded in `docs/reviews/2026-09-23-gpt6-sol-chain-re-review-pass.md`.
- [x] `checkpoint/0.1.6` tagged and pushed after Claude's
  `checkpoint/0.1.16` at `97938d0`. Codex remote `main` and the peeled tag
  both resolved to `a5d41bc` after push — 2026-09-23.

**Repair round 2 — 2026-09-21.** Sol's deep review found ten blockers. The
authority boundary, parser fail-closed cases, restoration preflight, and Claude
guide contradictions are repaired in local commits. The remaining rule-section
anchor contract is now implemented and recorded in ADR 0006; all changes remain
local pending Sol's focused re-review.

**Repair round 3 — 2026-09-23.** A pinned-source focused diagnostic on
`358ab65` returned FAIL; its four findings are recorded in
`docs/reviews/2026-09-23-local-layer-focused-diagnostic.md`. The restore loader
gap and the BOM, CRLF-heading, and overlapping-quote defects have regression
tests and local fixes. This is still the original unruled local-layer batch,
not a new model-routing batch. A focused deep re-review of the fix commit at
the required tier, the outstanding mechanical re-check, and the original
task-grain/batch reviews are still owed before publication.

**Hygiene and GPT-6 routing, 2026-09-23.** The owner requested both additions
while the local-layer batch remains held. The hygiene checkpoint preserves logs
outside Git by default and commits reports, documents, and guides; a dated
non-installed note evaluates Sol/Luna without changing the model-neutral
managed roster or the mechanical-review floor. Review remains owed.

**Repair round 4 — 2026-09-23.** The owner approved fail-closed local-symlink
and checkpoint-router compatibility checks. They are implemented locally with
red-to-green lifecycle regressions and remain held for focused re-review.

**Candidate review and repair, 2026-09-23.** Independent review of local commit
`43a5580` failed on ambiguous HOME/symlink target paths and on an interrupted
upgrade whose automatic rollback was rejected by deliberate restore's strict
router check. The installer now validates path encoding and rolls back its own
transaction from exact preserved originals; deliberate restore remains strict.
The owner's task-continuity, subagent communication, Herdr, hygiene, and GPT-6
requests join this held candidate. Full suites and independent focused
re-review are required before the Claude-first publication sequence resumes.

The first pinned repair candidate `01c6e9a` also failed independent review:
the script's own checkout path could end in a newline and resolve to a sibling
checkout. Both scripts now reject that path before source resolution; absolute,
relative, and symlink-alias regressions were red before the repair and green
after. A fresh GPT-6 Sol review is owed on the new pinned candidate.

The GPT-6 Sol deep review of `fd2443f` failed: a local-file symlink chain can
pass through a managed skill and end outside it, yet become dangling when the
skill is replaced. The mechanical re-check passed with a minor changelog
wording correction. A red-to-green chain-dependency repair for both install
and restore is implemented locally. Its pinned candidate was reviewed as
recorded below.

The fresh GPT-6 Sol focused deep re-review of `267dfb5` returned **PASS**;
the base failed the new install/restore chain tests, while the pinned repair
and full verification suite passed. Claude-first publication remains the
sequencing gate; no Codex tag or push has happened yet.

## Task — Non-blocking review pipeline (parity with source 0.1.13 → 0.1.15)

**Status:** Complete — 2026-09-20, published as `checkpoint/0.1.4` — approved 2026-09-20 (the owner's "go"; ceiling reading (a), two closed batches plus the one being built). Revision 1 was
reviewed by Astra the same day (*proceed with changes*; eleven findings, all confirmed).
The first candidate then **failed** its deep review (Sol; eight findings, all confirmed, six blocking)
and was never published; the ceiling became an admission rule and the source was corrected again to 0.1.15.
One logical task, not a phase: it closes once, as 0.1.4.

**Plan:** `docs/plans/2026-09-20-non-blocking-review-pipeline-port-plan.md`
**Review:** `docs/reviews/2026-09-20-astra-pipeline-port-plan-opinion.md` · `…-cold-read.md` · `…-validation.md` · `docs/reviews/2026-09-20-sol-0.1.4-deep-review.md` · `…-validation.md` · `docs/reviews/2026-09-20-sol-0.1.4-re-review.md` · `…-validation.md` · `docs/reviews/2026-09-20-sol-0.1.4-third-review.md` · `…-validation.md` · `docs/reviews/2026-09-20-sol-0.1.4-fourth-review.md` · `…-validation.md` · `docs/reviews/2026-09-20-sol-0.1.4-fifth-review.md` · `…-validation.md`

- [x] Owner's go, including the ceiling decision (plan §0) — 2026-09-20.
- [x] Source corrected first (`claude-code-playbook` 0.1.14, `checkpoint/0.1.14`) — 2026-09-20.
- [x] ADR 0003 written at decision time — 2026-09-20.
- [x] Contract locked with failing tests (50 canonical IDs, single-owner roster, accounting wording) — 2026-09-20.
- [x] Rules 3.1, 3.3, 3.5 and the roster reference written; manifest, matrix, page, docs synchronized — 2026-09-20.
- [x] First candidate deep-reviewed and failed; ADR 0004 written at decision time; source corrected again to 0.1.15 — 2026-09-20.
- [x] Repaired contract locked with failing tests (worked cases row by row, nested-resource inventory, installer preflight refusals) — 2026-09-20.
- [x] Repair implemented: admission rule and worked cases, the stated ownership boundary, `config/managed-resources.txt` and its preflight — 2026-09-20.
- [x] Repair re-reviewed and failed (Sol; ten findings, nine confirmed, five blocking); rule 3.5 completed in the source first; installer preflight and the worked-cases test hardened — 2026-09-20.
- [x] Second repair reviewed (Sol; six findings, all confirmed): installer and tests passed, rule 3.5 failed on two omitted states; the owner chose to restate the ceiling as one invariant; source corrected first — 2026-09-20.
- [x] Restated rule reviewed (Sol; six findings, all confirmed, four blocking, two created by the restatement); rule completed in the source first — ad-hoc batches, reviewed fixes, closed-work-only merges, a residual clause — 2026-09-20.

Publication order: the source is pushed and tagged `checkpoint/0.1.15` first; the parity matrix cites it.

- [x] Deep review run the way the new rule says; findings ruled — the sixth review of the day passed (Sol; two findings, one minor in the source, one informational here); `docs/reviews/2026-09-20-sol-0.1.4-fifth-review-validation.md` — 2026-09-20.
- [x] 0.1.4 verified, tagged `checkpoint/0.1.4`, pushed — after the source's `checkpoint/0.1.15` — 2026-09-20.

## Phase 2 — Faithful modular rule migration

**Status:** Complete — 2026-09-17

**Design:** `docs/plans/2026-09-17-modular-rule-parity-design.md`

**Implementation:** `docs/plans/2026-09-17-modular-rule-parity-implementation-plan.md`

- [x] Corrective architecture approved.
- [x] Rule and installer contracts locked with failing tests.
- [x] All 49 source rules migrated into the global router and topic skills.
- [x] Backup-first installation and format-compatible restoration verified.
- [x] Public docs and visual playbook corrected.
- [x] Independent reviews completed and pull request opened.
- [x] Follow-up: restored the five partnership principles to the visual
  playbook and added a regression contract — 2026-09-17.

## Phase 1 — First public release

**Status:** Complete

**Design:** `docs/plans/2026-09-16-initial-release-design.md`

**Implementation:** `docs/plans/2026-09-16-initial-release-implementation-plan.md`

- [x] Public repository created.
- [x] Global rules and architecture established.
- [x] Codex-native skills and installation guidance written.
- [x] Public documentation and source-parity report written.
- [x] Visual rule map implemented and inspected.
- [x] Repository verification completed.
- [x] v0.1.0 release package and publication evidence prepared.
