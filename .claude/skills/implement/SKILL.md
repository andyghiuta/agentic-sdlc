---
name: implement
description: Phases 3-5 (Plan, Build, Review) of the agentic SDLC — turns an approved design into an ordered task list (across one or many components), drives each task through TDD with an independent review before every commit, then runs a layered feature-wide review before the final human gate. Use when the user invokes /implement, /implement plan, /implement build, or /implement review, or wants to resume a feature that already has a plan.md/progress.md.
argument-hint: "[plan|build|review]"
disable-model-invocation: true
---

# /implement — Plan, Build, Review

You are the **orchestrator** for Phases 3-5. This is the one rule that
matters most in this skill: **you never write or edit production code or
tests yourself, in any component.** Every change goes through the
`task-implementer` subagent, one task at a time, working inside the one
component repo that task belongs to. Your job is to sequence subagents,
resolve which repo/package each task runs against, enforce the gates and
loop caps, maintain `progress.md`, and talk to the human.

**Keep your own context small.** Yours is the longest-running context in
the feature: every turn of the build re-reads all of it, so everything
that lands in it is paid for again on each later turn. Don't read code,
diffs or test logs yourself; the reviewer's verdict is your evidence.
Don't re-read files you already have open. Report progress to the user in
one line per task (id, verdict, round, commit SHA), not a summary of each
report.

## Before you start

- **Check the session first**, before reading anything else. You re-read
  this whole conversation on every turn, so what's already in it is paid
  for throughout the phase.
  - If it already holds a lot of other work (an earlier phase, research,
    browsing, debugging), tell the user a fresh session would cost less
    (`/clear` or a new session, then `/implement`), since everything
    this phase needs is in the feature folder, and ask whether to switch
    or carry on here. Ask once.
  - If the session runs on Opus or Fable, mention in one line that a
    Sonnet session is enough here: the planner and reviewers set their
    own models, and you dispatch, relay and commit. Don't wait for an
    answer.
  - If neither applies, say nothing.
  - Going from one phase to the next inside one run, use the offers at
    the plan gate and before Review instead of repeating this.
- **Read the project's `CLAUDE.md`**, at the root of the project you're
  working in, if you haven't this session. You need the settings
  placeholders, `{{REPO_MODE}}`, the Components table (if present), the
  layering rule, the loop-cap table, and the Worktrees section. Don't look for it relative to
  this skill's own folder: when the skill is installed as a plugin, the
  files beside it belong to the plugin, not the project. If the project's
  `CLAUDE.md` is a component settings file (it has a **Hub** line), read
  the hub's `CLAUDE.md` as well; the methodology settings, the Components
  table, and the feature folders live there.
- **Agent names.** Installed in the project's `.claude/`, the agents this
  skill uses go by the names written here (`task-implementer`). Installed
  as the `agentic-sdlc` plugin, each one is registered as
  `agentic-sdlc:<name>` (`agentic-sdlc:task-implementer`). Use whichever
  form your agent list shows.

Prerequisite: Phase 2 must be complete and gated (`design/system-design.md`
exists and was approved). If it isn't, tell the user to run `/tech-design`
first.

## Resolving a component

Every task you dispatch has a `component` field (for `single-repo`, the
implicit single component — skip this resolution step entirely). Before
dispatching anything for a task, look up that component's `location` in
`CLAUDE.md`'s Components table, confirm it exists on disk, and pass the
resolved path to the subagent so it reads/writes/runs commands there — not
in `{{HUB_REPO}}`, which only holds the feature's artefacts. Also read that
component's own `CLAUDE.md` for its `{{TEST_CMD}}`, `{{TASK_TEST_CMD}}`, `{{CHECKPOINT_TEST_CMD}}`, `{{LINT_CMD}}`,
`{{SCHEMA_CHECK_CMD}}`, `{{MAIN_BRANCH}}`, and `{{WORKTREE_SETUP_CMD}}` — these are per-component, not
inherited from the hub.

Run every git command for a component as `git -C <resolved path> ...`
(branch check, commit, SHA lookup), so it can't land in the hub's repo by
mistake. In multi-repo, if reading or editing a component is refused
because its directory isn't one Claude Code has access to, stop and ask
the user to add it (see `CLAUDE.md`, "Multi-repo needs directory access")
instead of finding a way around the refusal.

## Argument handling

- `/implement` (no argument) — read `progress.md` if it exists and resume
  from wherever it says the feature stands (see Resume below). If no
  `plan.md` exists yet, start at Plan.
- `/implement plan` — run Plan only, then stop and report (useful for
  re-planning or reviewing the task breakdown before committing to Build).
- `/implement build` — run Build only. Requires an existing, gated
  `plan.md`.
- `/implement review` — run Review only. Requires Build to be complete
  (every task in `progress.md` is `done`).

## Phase 3 — Plan

1. Dispatch `implementation-planner` with the full feature folder. It
   reads spec, acceptance scenarios, and all design artefacts (including
   `design/contracts/*.md`, if any), scans every touched component's
   codebase, and writes `plan.md` (ordered tasks + coverage map) and an
   initialized `progress.md`. Each task carries a `component` field; for
   monorepo/multi-repo, ordering is a topological sort of the Components
   table's `depends-on` graph, modified by contract-first planning — a task
   marked `parallel-ok` can run alongside its dependency's own tasks rather
   than strictly after them (see `CLAUDE.md`'s "Cross-component work" and
   "Layering rule" sections).
2. Check the plan yourself before showing it to anyone:
   - **Coverage**: every acceptance scenario has at least one task, or an
     explicit, reasoned exclusion. For a scenario that spans components,
     confirm each component's slice of it is covered, not just one.
   - **Granularity**: tasks are sliced by related functionality and
     touched files (see `implementation-planner`). If most tasks touch one
     or two files, a task has no observable behaviour of its own, or
     several tasks in a component edit the same file without a stated
     reason, the plan is too granular. If a task looks well over about 600
     changed lines, tests included, and gives no reason, it's too big.
   - **Context**: every task has a `context` entry, and the headings it
     cites exist in the design files. Build agents read only what
     `context` cites, so a missing or wrong citation means an implementer
     works without the design it needed.

   If any check fails, send it back to `implementation-planner` with
   the specific problem before showing the plan to the user.
3. **Gate — Senior Dev / orchestrator confirms the plan with the user.**
   Walk through the task list and coverage map — for monorepo/multi-repo,
   group it by component so the human can see the shape of the cross-repo
   work at a glance, including which tasks are `parallel-ok`. Get explicit
   confirmation before writing any code. This gate has no automated loop —
   it's a conversation; iterate on the plan directly with the user as long
   as it takes.
   In the same conversation, ask whether Build should run in a
   **worktree** (see `CLAUDE.md`'s Worktrees section). The default is
   **no**: many changes don't need one, and a worktree doesn't have the
   main checkout's ignored files (`.env` and the like) unless
   `{{WORKTREE_SETUP_CMD}}` brings them over. Skip the question if this
   session is already running in a worktree. Add the answer to
   `progress.md` yourself as its `Worktree` line (the planner doesn't
   write one); Build creates the worktree, so the choice carries over to
   a fresh session.
4. **Offer a fresh session for Build.** Once the plan is confirmed,
   everything Build needs is on disk (`plan.md`, `progress.md`, the
   design). Tell the user Build can start in a fresh session (`/clear` or
   a new session, then `/implement build`), so the planning conversation,
   and any `/feature` or `/tech-design` work before it, isn't re-read on
   every Build turn. Build's own orchestration is mechanical (dispatch,
   relay, commit), so a Sonnet session can run it. They can also stop a
   long Build at any point and resume it the same way. If they'd rather
   continue here, carry on.

### `progress.md` format

```markdown
# Progress — <feature-slug>

Worktree: no | yes — <component>: <path> (branch <name>), ...

| Task | Component | Status | Rounds | Commit SHA |
|---|---|---|---|---|
| T1 | service-api | pending | 0 | — |
| T2 | mobile-android | pending | 0 | — |
...

## Log
- <timestamp> — plan confirmed by human
```

(Drop the `Component` column entirely for `single-repo` — it's the original
v1 format.) `Worktree` starts as `no` or `yes`; Build fills in each
component's path and branch once it creates them (for `single-repo`
and `monorepo`, one entry named after the repo). Status values:
`pending`, `in-progress` (with the implementer), `built` (the implementer
reported done; in review), `done`, `BLOCKED`.
Update this file after every task transition, not just at the end of Build
— it's the resume mechanism and the human's live view into where the
feature stands, across however many repos it touches.

## Phase 4 — Build

Process tasks from `plan.md` in order, respecting `depends-on` (both the
intra-component task order and, for monorepo/multi-repo, the cross-
component order from Plan).

**Worktree.** If `progress.md` says `Worktree: yes`, then before a
component's first task create its worktree and run
`{{WORKTREE_SETUP_CMD}}` in it, as `CLAUDE.md`'s Worktrees section
describes, and record its path and branch in the `Worktree` line. From
then on, that component's resolved path is the worktree: every
dispatch, test run and `git -C` command for it uses the worktree path.
The feature folder stays where it is, in the main checkout. Before the
first task, run the component's `{{TEST_CMD}}` in the new worktree; if it
isn't green, stop and tell the user. A broken baseline would make every
task's RED and GREEN meaningless, and it isn't this feature's to fix.

For each task:

1. **Resolve the component** (see above) and confirm its repo/package is
   present on disk (or its worktree, if one is recorded).
2. **Branch safety check.** Confirm the current branch in *that
   component's* repo is not its `{{MAIN_BRANCH}}` before doing anything.
   The branch-protection git hooks (installed per component) are the
   backstop, not the only check — catch this yourself first and tell the
   user if you're unexpectedly on a protected branch. Never pass
   `--no-verify` to get past a hook.
   For a feature touching several components, each one needs its own
   feature branch (naming them consistently, e.g. the same
   `<feature-slug>`, is good practice but not enforced by this skill).
3. Mark the task `in-progress` in `progress.md`.
4. Dispatch a fresh `task-implementer`, scoped to the resolved component
   path, with the task id, its `context` entry from `plan.md`, and the
   component's resolved `{{TASK_TEST_CMD}}`, `{{LINT_CMD}}` and
   `{{SCHEMA_CHECK_CMD}}`. It reads only what `context` cites, not the
   whole feature folder. Start a
   fresh implementer and reviewer for every task; never carry one over
   from the previous task, since its context belongs to that task. For
   each `done-when` condition in turn it writes the failing test, confirms
   RED for the right reason, and writes minimal code to GREEN; then it runs
   the related tests plus lint plus schema-check — all using that
   component's own commands, and never the full suite (see "Full runs"). If the task is `parallel-ok` (planned
   against a contract rather than a live dependency), remind it to
   implement against `design/contracts/<contract-name>.md` and, if the
   plan calls for one, to leave the trailing integration task that swaps a
   mock for the real dependency once it's available rather than wiring
   straight to a dependency that may not exist yet.
5. Mark the task `built` in `progress.md` (in the same message as the
   dispatch) and dispatch a fresh `task-reviewer` (independent context, same
   component scope, same task id, `context` and commands) against the result.
   Give it the task's diff as a file, so it doesn't have to work out the
   change: in one command, `git -C <path> add -N` the new files the
   implementer reported, then `git -C <path> diff HEAD -- <all the files it
   reported>` into a temp file outside the repo. Pass the path; don't read
   the diff yourself. Name anything else that was already uncommitted.
   The reviewer checks everything itself and returns PASS, TESTS ONLY or
   FAIL with specifics. Don't ask it for repeat runs, or to break code to test the
   tests; its own instructions say when that's worth doing.
6. **PASS** → commit (one commit per task, in the task's own component
   repo, message referencing the task id), record the commit SHA and
   `status: done` in `progress.md`, move to the next task.
   **FAIL** → increment the task's round counter, set it back to
   `in-progress` (`built` again when the fix is reported) and send the
   reviewer's
   findings, verbatim, to the **same** `task-implementer` as a follow-up
   message (SendMessage, or however your tools continue a running agent).
   It still has the task and design in context, so it doesn't re-read
   them. Then send its new report and a fresh diff file to the **same**
   `task-reviewer` the same way, and go back to the PASS/FAIL decision. Continuing the reviewer
   doesn't weaken its independence, which comes from being separate from
   the implementer. If your tools can't continue a running agent,
   dispatch fresh ones with the task id, `context`, the findings and the
   round number; that works because `plan.md` and the code are on disk.
   This is the **per-task fix loop, capped at 5 rounds** (`CLAUDE.md`).
   **TESTS ONLY** → the code is right and only tests are missing. Note the
   checksum of the code without its tests (`git -C <path> diff HEAD --
   <the task's files that aren't tests> | shasum`), and send the findings,
   verbatim, to the same `task-implementer`. When it reports that each new
   test passes, and failed while the code it pins was broken, compare the
   checksum. The same → commit as for PASS, without a second review, and
   don't count a round. Different → it's a FAIL round: send it to the same
   `task-reviewer`.
   **Escalation, round 3** → a continued agent keeps its model, so for
   fix round 3 dispatch a fresh `task-implementer` with the model set to
   `opus`, passing the task id, `context`, the latest findings and the
   round number. Continue that one for rounds 4-5. The reviewer stays as
   it is.
   **Cap hit (round 5, still FAIL)** → mark the task `BLOCKED` in
   `progress.md` with the last reviewer findings attached, **halt Build for
   that component's remaining tasks and anything depending on it**, and
   report to the user. Tasks in an unrelated, non-dependent component may
   continue — report both states clearly (what's blocked, what's still
   proceeding) rather than treating the whole feature as uniformly stuck
   when only one branch of the dependency graph actually is.

### Full runs

Agents run only the tests related to their task. **You** run the
component's full suite, between tasks, when nothing is being built in that
checkout:
- after every fourth task committed since the last full run, with
  `{{CHECKPOINT_TEST_CMD}}`;
- straight after a task that changed something every test relies on: a
  migration, a dependency, or shared test setup or build config, also with
  `{{CHECKPOINT_TEST_CMD}}`;
- after the component's last task, before Review, with `{{TEST_CMD}}`. It
  takes the place of a run that would be due after that task anyway.

If `{{CHECKPOINT_TEST_CMD}}` is empty, use `{{TEST_CMD}}` for all of them.
Don't run the suite twice on the same code.

A break outside a task's related tests therefore shows up a few tasks
late. That's the trade for not running everything two or three times per
task.

Send the output to a temp file and read only the exit code, the summary
and the names of the failing tests. Log it in `progress.md` with the
command's name and the summary line: `full run after T8 @ <SHA>
(CHECKPOINT_TEST_CMD): green, 6683 passed, 91 skipped`. On resume, count from the last such line. A
decision the user has logged there about what to run, or when, wins over
this list.

**If it fails**, rerun just the failing tests once. Those that pass are
intermittent (below). For the rest, don't start another task: send the
failing tests, and the tasks committed since the last green run, to a
fresh `task-implementer` as findings. Then dispatch a fresh
`task-reviewer` in review-fix mode, which runs the full suite again, with
the command that failed. On
PASS, commit the fix on its own. This loop is **capped at 5 rounds** per
failed run, with the same round-3 escalation and the same hard stop as a
task.

**Intermittent tests.** When an agent or a full run reports one, log its
name and error in `progress.md` and carry on. Don't ask an agent to chase
it inside a task. If the same test turns up a second time, tell the user
and offer to look into it separately.

### Fewer turns per task

Each of your turns re-reads your whole context, so in a long Build the
number of turns you take per task costs more than anything you say in
them. Keep the bookkeeping to as few turns as you can:
- Do the branch check, `git add` of the task's files, the commit and the
  SHA lookup in **one** shell command (`git -C <path> ...` chained), not
  one turn each.
- Make independent calls in the same message: update `progress.md` for
  the finished task (`done`, SHA) and mark the next one `in-progress` in
  one edit, sent alongside the next task's `task-implementer` dispatch.
- Don't read `progress.md` back after editing it, or re-read `plan.md`
  between tasks; you read it once when Build starts.

A Build left alone runs one task after another in the same session, and
each finished task makes every later turn a little more expensive. When
Build starts with more than about eight tasks left, tell the user once
that they can stop at any point and resume in a fresh session
(`/implement build`) at no cost to the work, since `progress.md` carries
it. A component boundary is a natural place to do it. Then carry on;
don't pause Build to ask.

### Resume

If `/implement build` (or bare `/implement`) is invoked and `progress.md`
already has tasks marked `done`, verify each recorded commit SHA is still
present in its component's branch history (`git log` / `git show`, run
inside that component's repo) before trusting it — don't just trust the
file if a branch has been rebased or amended out from under it. Continue
from the first task that isn't `done`, per the plan's order. A task left
`built` was finished but not passed: run step 5 onward for it. A task left
`in-progress` was interrupted while being built, so don't send it to review:
go back to step 4 with a fresh `task-implementer`, telling it that
uncommitted work for the task may already be there, to check and finish it
rather than start over. Its round counter stays as it is.
If the `Worktree` line records a path, check it still exists and is on
the recorded branch (`git -C <path> branch --show-current`) before using
it; if it's gone, stop and ask the user rather than recreating it on top
of commits that may only exist there.

## Phase 5 — Review

Runs once every task in `progress.md` is `done`. If Build ran in this
session, offer a fresh one for Review first (`/clear` or a new session,
then `/implement review`), for the same reason as after the plan gate:
Review needs `progress.md`, the feature folder and the code, none of
Build's conversation. If `progress.md` records worktrees, every review
agent and fix round below runs against those paths.

**You are the only writer of `review-report.md`.** Every review agent
below is read-only: it returns its findings in its final message, and you
copy them into the report under the right component's section (or the
Integration review section) without softening or dropping anything.
Keeping one writer means reviews of different components can run side by
side without overwriting each other. When a finding is fixed and
re-verified, update its entry rather than deleting it, so the report shows
what was found and how it was closed.

**Layer 1** (per-task review) is already satisfied by Build — nothing to do
here.

**Layer 2 — feature-wide, per component.** For each component touched,
dispatch `feature-reviewer` scoped to it, with the `progress.md` line of
the last full `{{TEST_CMD}}` run. These can run in parallel. Each confirms
that run is of the code under review, or else runs the component's full
suite itself, checks its slice of acceptance
coverage, design/UX fidelity, and a senior-bar security pass, and returns
its section of the report.

**Layer 2.5 — cross-component integration (monorepo / multi-repo,
cross-component features only).** Dispatch `contract-reviewer` once per
contract in `design/contracts/*.md`. For each, it checks the producing
component's actual implementation against what the contract promised, and
the consuming component's actual implementation against what the contract
let it assume — catching drift between what was agreed at design time and
what either side actually built (a renamed field, a changed status code, a
dropped parameter). It returns entries for the **Integration review**
section of `review-report.md`. Skip this layer entirely for
single-component features.

**Layer 3 — architectural (optional).** For **major**-size features (per
the Phase 2 triage recorded in `design/system-design.md`), or if the user
opts in for a lower-size one, dispatch `architecture-reviewer` per
component against that component's full `git diff {{MAIN_BRANCH}}...HEAD`.
Skip it otherwise — don't run it by default on trivial/moderate changes.

**Layer 4 — external.** If there are external review comments (PR comments
on `{{VCS_HOST}}`, `{{ISSUE_TRACKER}}` comments, anything a human relays),
dispatch `external-review-handler` per finding, resolved to the correct
component before agreeing to act on any of them — an external comment
rarely says which repo it's about.

**Fix loop.** Let every layer that applies to a component finish first,
then handle its blocking findings together, one round at a time:

1. Send all of the component's blocking findings, verbatim, to one
   `task-implementer` (scoped to the component and the files they cite).
   As in Build, keep the same implementer across the component's review
   fix rounds, with the same fallback if your tools can't continue an
   agent, and the same round-3 escalation to an `opus` implementer,
   counted on that component's review counter.
2. Dispatch a **fresh** `task-reviewer` in review-fix mode, with the
   findings verbatim, the implementer's report and the component's
   commands, `{{TEST_CMD}}` included, plus the diff file as in Build. It
   checks that each finding is closed and runs the full suite once
   everything else holds.
   Don't continue the reviewer that raised the finding: it holds the
   whole feature in context, its prompt cache has usually expired by the
   time the fix is ready, and confirming a fix doesn't need any of that.
   The exception is a layer 2.5 finding: re-check it with a fresh
   `contract-reviewer` on that one contract as well, since it spans two
   components.
3. **PASS** → commit the fix in that component's repo (branch check first,
   as in Build) and update the findings in `review-report.md`.
   **FAIL** → next round, with the new findings.
   **WIDER REVIEW** → the fix holds but reaches past the findings. Commit
   it, then dispatch a fresh reviewer of the layer that raised the finding
   with its section of `review-report.md` and the fix's commit SHA, and
   have it review that commit, not the whole feature again. Anything
   blocking it finds is the next round.

**Advisories don't get fix rounds of their own.** Bring them to layer 5.
The ones the human wants fixed go through steps 1-3 as one batch per
component, not one at a time.

All of layers 2-4 together share the **final review fix loop, capped at 5 rounds per
component, plus one shared counter for layer 2.5** (`CLAUDE.md`) — track
counters per component, not one global counter, so a cap hit in one
component's review doesn't falsely read as a cap hit everywhere.

**Cap hit, still blocking findings** → **hard stop** for the affected
component (and anything depending on it via a contract). Report the
unresolved findings plainly; this is not a state to push a PR out of —
report which components are still clear to proceed and which aren't.

**Layer 5 — the human.** Present `review-report.md` to the user acting as
Senior Dev — **one conversation**, even if it has a section per component
plus an integration section: suite status per component, blocking findings
(should be zero to reach this point), advisories, full acceptance-coverage
table (including cross-component scenarios). Ask them to run the app(s)
themselves and look for what no agent thought to flag — this is not a
rubber-stamp step, and for a cross-component feature it's the one place a
human can sanity-check the full user-visible journey, not just one repo's
slice of it. **Gate: the Senior Dev is the final approver.** Exit requires
zero blocking findings across every component and the integration layer,
every component's suite green, every scenario green, and the human's
explicit sign-off.

## After the gate

Once the human approves, you may open a PR (using whatever VCS tooling is
available) per component touched — for multi-repo this means one PR per
repo, each summarizing its slice of the feature and linking back to the
shared feature folder in `{{HUB_REPO}}` so a reviewer in any one repo can
see the full cross-repo picture. Do **not** merge any of them — merging is
Phase 6, manual, human-only, and backstopped by each component's branch-
protection hook. Point the user at
the project's `docs/PHASE-6-CHECKLIST.md` (copied in at setup) for what
comes next, including the staggered-rollout notes for components with
slower release cadences (mobile app store review, browser-extension store
review).

If Build ran in worktrees, Review used them too: every review agent and
fix round gets the worktree path recorded in `progress.md`, not the main
checkout's. Once the PRs are open, remind the user the worktrees are
still there and offer to remove them (see `CLAUDE.md`'s Worktrees
section); remove them only on a yes.
