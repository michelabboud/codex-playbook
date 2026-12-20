# Progress

## 0.1.25 · 2026-12-20

The shared dashboard is archived for all projects and sessions. Startup messages,
automatic opening and task publishing are disabled. Progress stays in the
conversation and project records. Existing history is preserved.

**0.1.24, 2026-11-03 — all-project Now view and declared plans.**
Complete: 246 rulebook, 217 local-layer and 813 installer checks, 43 dashboard tests and 10 UI tests passed on 078b93a. Desktop/mobile browser checks and both independent source reviews accepted. Explicit current-plan publishing preserves v1 history compatibility. Installed policy remains separate.

**0.1.23, 2026-11-03 — project console and packaged opener.**
Implemented and independently reviewed. Verification: 246 rulebook, 217 local-layer and 813 installer assertions; 38 dashboard tests; seven UI tests after two review repairs. Taskless context and mobile refresh regressions are fixed and re-reviewed. Live WSL board rendered/opened; native macOS/Windows remain mock-qualified. Installed rules remain 0.1.21 pending local-override reconciliation and protected replacement.

**0.1.22, 2026-11-03 — bounded execution and task-level visibility.**
Policy and dashboard implementation complete: aggregate verification passed 244/217/789 assertions and25 dashboard tests; focused accessibility repair passed26 dashboard tests and independent re-review. Mechanical/deep gates accepted. Source publication and installed replacement remain distinct. The local review/subagent Overrides match installed 0.1.21 but are stale against this candidate; no local layer or installed rules changed.

**0.1.21, 2026-11-02 — efficient validation and explicit retention.**
Policy source and supporting guide/ADR are implemented; 244 rulebook checks, 217 local-layer assertions, 789 installer assertions and 24 dashboard tests passed across the initial run and focused version-label correction. Independent mechanical/deep reviews accepted successor 8c15e29. Checkpoint 0.1.21 is published; local installation now matches source and all three overrides pass. See docs/reports/2026-11-02-validation-local-install.md. Focused task checks feed one broad integrated batch run, reviewers share verified receipts while retaining independent judgment, and retained artifact bytes/reasons become visible without relaxing deletion safeguards.

**0.1.20, 2026-10-25 — live measurements admit builds without a compile lease.**
Michel requested removal of the workspace compile-lease requirement from the
repository and local installation. Rule 9.7, its site summary and regression
checks now express one admission policy for single-crate and workspace commands.
Full verification passed (244 rulebook, 217 local-layer, 789 installer assertions, 24 dashboard tests); both independent source reviews accepted. Checkpoint 0.1.20 is published at e15f1c9 and the local router plus all 20 skills match source. The machine notes no longer impose a mandatory compile lease.


**0.1.19, 2026-10-16 — rule 9.7: the number that decides is the one you read now.** Ported from Claude Code Playbook 0.1.30 as completed; corrects the 0.1.18 note — the lane had decided from a reading taken before the owner's pause, not from the heading.

**0.1.18, 2026-10-16 — rule 9.7 reworded: a green host starts at once.** Ported from Claude Code Playbook 0.1.30 after a Codex lane refused `cargo xtask gate` at load 2.5 under the first wording.

**0.1.17, 2026-10-16 — build output never lives in memory; heavy work waits for a quiet host.**
Ported from Claude Code Playbook 0.1.29. Rules 13.1, 13.4 and 13.5 keep build
output off memory-backed filesystems, make a lane remove the private target it
created, and run hygiene on a memory floor; new rule 9.7 reads load as a factor
of the cores in three bands and makes a running lane re-measure before each
heavy step. Every platform skill gains the memory-backed check. ADR 0015.

**0.1.16, 2026-10-10 — a qualified Fast configuration may run mechanical review.**
Ported from Claude Code Playbook 0.1.28. The roster states the test (owner's
admission and a recorded comparison) and records Claude Haiku 5.5. ADR 0014.
219 rulebook checks pass; the 7 new ones were mutation-verified.

**0.1.15, 2026-10-09 — reviews batch more.** Ported from Claude Code Playbook
0.1.27. Each task is gated by its automated checks; the mechanical review runs
per batch, side by side with the deep review; a batch is 5–15 tasks or about
2,000 changed lines; task-grain deep review only for the security floor and
unsafe code. ADR 0013. 212 rulebook checks pass; the 11 new ones were
mutation-verified.

**0.1.14, 2026-10-09 — a refused cleanup no longer loops.** Ported from
Claude Code Playbook 0.1.26. A Codex coordinator re-ran an identical
`rm -rf` on idle compiler cache after Codex had already rejected it, and its
notes had turned the refusal into "must keep". The router now says an
identical retry is never a route (the built-in rejection answers the same way
every time, and under `never` there is no one to ask), names `cargo clean` and
`rm -r` as the build-output routes, and says a refusal is not a
classification; the destructive and hygiene skills carry the same law. 201
rulebook checks pass; each of the ten new or changed assertions was
mutation-verified to fail when its clause is removed.

**0.1.13, 2026-10-05 — shared build task dashboard.** Implemented a
reusable, refreshing local browser view across projects and sessions, with
locked updates, retained failures, timestamps and separate acceptance gates.
The packaged candidate passed 193 rulebook checks, 217 local-layer assertions,
789 installer assertions and 19 initial dashboard tests. Independent reviews
found template substitution, Unicode capacity and an HTML ownership-guard
regression; baseline-failing tests and narrow repairs are preserved. The final
helper has 24 passing tests and is pinned at `1378f4f`; independent mechanical
and deep focused reviews accept it. Final combined-tree verification passed on f70ca00 with 193 rulebook, 217 local-
layer, 789 installer and 24 helper checks. Annotated `checkpoint/0.1.13` and main
were pushed atomically and directly verified at that SHA. The tag stays fixed
while this main-line publication receipt is committed. Actual Windows Chrome opening
and automatic refresh passed. No whole live Playbook upgrade was performed.
See [the close-out record](docs/reports/2026-10-05-shared-build-dashboard.md).

**0.1.12, 2026-10-05 — cleanup never stalls on a spelling;** the disk floor triggers cleanup and never stops work by itself. Ported from source 0.1.25.

**0.1.11, 2026-10-04 — commit and push is a standing request**, stated in the always-loaded router; the workflow skill now loads when a task's work is done. Ported from source 0.1.24.

**0.1.10, 2026-10-02 — dev modes, ported from source 0.1.23:** `codex-playbook-dev-modes` (rules 14.1–14.8) and the owner command `$codex-playbook-dev-mode`; review edits to 3.1–3.5, 7.1 and 7.4. ADR 0011.

**0.1.9, 2026-09-30 — approval interruption repair:** remaining plan and
workflow approval contradictions corrected; local full-access defaults and
Superpowers disablement verified through fresh prompt rendering. Existing
worker permissions explain the reported edit prompt. See
[the diagnosis and validation record](docs/reports/2026-09-30-approval-interruption-repair.md).

**0.1.8, 2026-09-30 — approvals are destructive-only:** the plan gate, the publication ask, the datastore ban and the system/security/performance-configuration asks are gone from the router and the skills; the destructive-action gate stays whole. ADR 0010.

**0.1.7, 2026-09-28 — hygiene and the refusal rule, ported from source 0.1.21:** a seventeenth skill, rules 13.1–13.6; two destructive laws in the router; economy mode. ADR 0009.

**Source publication verified, 2026-09-23:** remote `main` and peeled
`checkpoint/0.1.6` resolve to `a5d41bc`, after Claude's `checkpoint/0.1.16`
was verified at `97938d0`. The tagged tree passed 56 rulebook, 217
local-layer, and 673 installer lifecycle checks with direct exit 0. See
`docs/reports/2026-09-23-local-layer-publication-receipt.md`. A live owner
installation and native macOS acceptance remain unverified and were outside
this two-playbook publication scope. Older gate notes below are historical.

**Current version:** 0.1.25

## Historical 0.1.6 publication and repair notes

**Last updated:** 2026-09-23

**Current publication gate:** the candidate is reviewed and remains unpublished
until its exact final tree passes verification and its remote refs are checked.
Claude's `checkpoint/0.1.16` is now published at `97938d0`, satisfying the
source-first dependency. Earlier independent reviews found path-resolution and
rollback compatibility gaps; those were repaired with red-to-green lifecycle
tests. The candidate carries
approved task-continuity, communication/Herdr, hygiene, and GPT-6 guidance.
The final GPT-6 Sol focused deep and mechanical reviews passed.

The pinned `01c6e9a` re-review found a source-checkout path ambiguity. A
newline-bearing checkout could be mistaken for its sibling by shell command
substitution. Install and restore now validate their own invocation path before
resolving the checkout root. The repair had red-to-green tests, a full passing
verification run, and a passing GPT-6 Sol focused re-review.

GPT-6 Sol's deep review of `fd2443f` found a further blocker: an external
local-file target reached through a symlink inside a replaced skill leaves the
local layer dangling. A focused repair now checks every path hop, including
directory symlinks, and has lifecycle regressions; the mechanical pass found
no blocker. Source publication remained held pending the re-review below.

The fresh GPT-6 Sol deep re-review of `267dfb5` passed with no blocker. The
Claude source edition has now cleared review and published first; this
candidate remains local pending its own final verification and source push.

The canonical repository is now `michelabboud/codex-playbook`.
`nice-michel/codex-playbook` is its fork for branches and pull requests, while
the former standalone repository is preserved at
`nice-michel/codex-playbook-archive`.

**0.1.6 (2026-09-21, held until published):** customizations now live in one local
file the playbook never ships and no script writes to —
`${CODEX_HOME:-$HOME/.codex}/playbook-local.md`; install and restore read it
only to check compatibility with the incoming managed text.
`AGENTS.md` gives it its force in a paragraph headed "The local layer" and every
skill's body opens with one pointer line at it, because a skill loads long after
the session began. `scripts/check-local.sh` reads every `**Dead words:**` entry
and searches the named file for each quoted phrase as a fixed string; the
installer runs it in source preflight — before `umask`, before any directory is
created, before any backup — against the text that run would install, and a
stale, unparsable, or escaping entry refuses the installation with no flag to
pass it. Restore also checks the preserved local file against its checkpoint
before changing managed destinations, and refuses a checkpoint whose router
would not load it. Neither script writes the local file. `templates/playbook-local.md`
carries the grammar and a worked example of each kind and is documentation, never
installed — and it ships with **no entry in force**, its examples inert inside a
fenced code block.

**The batch's mechanical review failed it**, with one blocking finding: a
`**Dead words:**` marker that was not at the start of its line was skipped in
silence, so a stale override installed while the check reported that every
override still matched. All five findings were confirmed and all five are
repaired: the parser now scans each line left to right over its code spans and
**fails closed** — the bare marker anywhere but the start of a line is an error,
a fenced code block is ignored, a fence left open is an error, a line is bounded
at 4,096 bytes, and a run that checked nothing says so rather than claiming that
every override matches. The 47 conformance vectors both editions carry,
byte-identical, are now run by the suite and the fixture's SHA-256 is pinned.

**Then the sibling edition's own mechanical review found five more things that
applied here too**, and they were ruled for both editions and fixed before
publication rather than after. An **Override with no Dead-words line** used to
exit 0 having checked nothing, so every way of mistyping the marker was a silent
pass; it is now an error reported at the Override's line, and the ruling caught
three live entry lines in this repository's own template. A **local layer that
could not be read** used to be reported as no local layer at all, because POSIX
`test` cannot tell "not there" from "cannot look"; absence is now proved by
walking the directories above the file. A **glob character in a file name** is now
refused as a rule rather than by the accident of no such file existing, and the
script runs under `set -f`. The claim that the playbook `never opens` the local
file is **replaced everywhere** by what is true — never shipped, never written,
read once to be checked — and a sweep in the suite fails on the old phrasing.
And **five ways the check could fail open each gained an assertion**, every one
written against the mutation that exposed it and proven to die on it. The suites
now run 56 rulebook checks, 217 local-layer assertions, and
403 installer lifecycle assertions. **Unverified:** no fresh Codex session has yet
been observed reading the local file at session start on this client — the
mechanism is a sentence in `AGENTS.md` plus a pointer per skill, not anything the
client enforces; and the scripts were executed under GNU coreutils and `dash`
only, with BusyBox and BSD userlands assessed rather than run.

**Focused diagnostic, 2026-09-23:** the repair at `358ab65` still failed. A
historical checkpoint could leave the local file unread even when its Override
quote and section digest matched; a BOM could hide an entry; CRLF heading
counting and overlapping-quote uniqueness disagreed with ADR 0006. Findings
and evidence are in
`docs/reviews/2026-09-23-local-layer-focused-diagnostic.md`. Local repair and
regressions are built and verified, but a pinned focused deep re-review and the
original review obligations remain owed. No `checkpoint/0.1.6` tag or push has
been made.

**Compatibility repair, 2026-09-23:** the owner approved refusing local-file
symlinks that resolve inside managed destinations, preserving external
dotfile-manager symlinks, and requiring a known complete active router for
restore. Lifecycle regressions were red before repair and pass locally; no
publication follows until focused review and the batch gates pass.

**0.1.5 (2026-09-20):** the rule 3.5 wording contract now requires its positive phrases inside
rule 3.5 itself while retaining the whole-skill sweep for superseded wording. The rulebook suite
now runs 52 checks; rulebook and installer behaviour are unchanged.

**0.1.4 (2026-09-20, published after its review passed):** the non-blocking review pipeline is ported
from source 0.1.15, making rule 3.5 the fiftieth rule. The first candidate of
this change was given a deep review before publication and **failed it** — eight
findings, all confirmed, six blocking — so the source was corrected again and
the port follows it: the ceiling is one invariant (a line carries at most three
unruled batches, the open one included) and rule 3.5 now carries a normative
table of twenty worked cases that wins over its own prose. A re-review
of the repair failed it once more before publication — the admission could be
granted twice on one count, and the installer preflight had three gaps; both are
repaired and recorded in
docs/reviews/2026-09-20-sol-0.1.4-re-review-validation.md. A third review passed
the installer and the tests and failed rule 3.5 on two more omitted states; the
owner chose to restate the ceiling rather than patch it again
(docs/reviews/2026-09-20-sol-0.1.4-third-review-validation.md). A fourth review
failed the restatement on what it had newly created — unplanned work had no
batch, fixes owed no review, an open line could be merged — and the rule now
resolves anything it does not name toward review
(docs/reviews/2026-09-20-sol-0.1.4-fourth-review-validation.md). Rules 3.1,
3.3 and 3.4 moved to the source's wording, rule 8.1's tier selection now has a
single owner in
`.agents/skills/codex-playbook-subagents/references/roster.md` with the
boundary stated — rules own the assignments, the roster owns the selection — and
`config/managed-resources.txt` makes the installer refuse an incomplete source
before any backup or destination write. The installer lifecycle tests cover that
nested file through install, upgrade, rollback, restore, and seven refusals of
an unsafe or incomplete source.
The rulebook contract test covers 50 canonical rule IDs and the installer suite
runs 340 assertions. **Unverified:** whether every Codex client follows a
relative reference from the reviews skill into the subagents skill's directory
(the fresh-session load is still owed); what context isolation real reviewer
launches provide on this client; the Codex behaviour of the "Standard, never
Fast" mechanical-review floor, which was measured on two Claude models; and the
ceiling, which rests on one refactor programme. The repaired candidate's
own review has not yet run and the checkpoint tag is not yet pushed.

Phase 2 rebuilt the first public version as a faithful Codex adaptation of all
49 Claude Code Playbook rules. A lean global router now loads sixteen subject
skills on demand, while manifests keep rule ownership, installation,
restoration, documentation, and the visual playbook synchronized. Pull request
[`#2`](https://github.com/michelabboud/codex-playbook/pull/2) merged that work
into the canonical repository.

**Completed:** a follow-up corrects the visual omission of the five partnership
principles and protects them with a 44th rulebook contract check. The complete
suite still covers 269 isolated installer and restore lifecycle assertions.
Desktop and mobile browser verification covers the mantra layout, navigation,
overflow, reduced motion, and console output.
