# agentic-sdlc

An open-source implementation of the **agentic SDLC** methodology — a
six-phase software development lifecycle where AI agents handle the volume
work (interviewing, validating, decomposing, test-writing, reviewing) and
humans own every decision, every gate, and every merge — as Claude Code
skills and subagents, for any stack, in a single repo, a monorepo, or
across a microservices-style fleet of repos.

Credit: this project implements a methodology described in a public tech
talk, *"Building software with an agentic SDLC"* (speaker: Adrian Apostol,
Tech Lead @ HEITS.digital). This repo is an independent, from-scratch
implementation written from the talk's publicly presented slides and
general Claude Code knowledge — it is not the speaker's own code.

## What this is

Three slash commands drive six phases, each with a named human gate (a
fourth, `/fix`, is the light path described below):

| # | Phase | Command | Gate owner |
|---|---|---|---|
| 1 | Discover | `/feature` | PM / BA |
| 2 | Design & architecture | `/tech-design` | Senior Dev |
| 3 | Plan | `/implement plan` | Senior Dev (orchestrator) |
| 4 | Build | `/implement build` | Orchestrator |
| 5 | Review | `/implement review` | Senior Dev |
| 6 | Ship & learn | manual — [checklist](docs/PHASE-6-CHECKLIST.md) | Product Owner |

A fourth command, `/fix`, is the light path for a bug or a small change
with no design decisions in it. It proves the root cause before anyone
writes code, gets a Senior Dev's confirmation, builds under the same TDD
and independent review, and closes on a second Senior Dev sign-off. It
skips the spec, Gherkin, design and planning work, and hands off to
`/feature` as soon as the change outgrows its limits (a schema change, a
new dependency, a contract change, a UI design decision, or more than
two tasks).

Every claim an agent makes gets checked against the real codebase before
it's trusted. Every loop that could run forever (fixing a spec, fixing a
design, fixing a failing task, fixing a review finding) has a hard round
cap — hitting it is a stop, never a silent push-through. The orchestrator
never writes code itself during Build, in any repo; every change goes
through an implementer subagent with an independent reviewer subagent
checking its work before anything is committed.

Full methodology detail lives in [`CLAUDE.md`](CLAUDE.md) (settings,
repo modes, roles, artefact layout, loop caps, layering rule) and in each
skill: [`/feature`](.claude/skills/feature/SKILL.md),
[`/tech-design`](.claude/skills/tech-design/SKILL.md),
[`/implement`](.claude/skills/implement/SKILL.md),
[`/fix`](.claude/skills/fix/SKILL.md).

This repo makes **no assumptions** about your language, cloud, database,
issue tracker, or deploy tool — every place one of those matters is a
`{{PLACEHOLDER}}` in a settings table in `CLAUDE.md`.

## One repo, a monorepo, or many repos

Set `{{REPO_MODE}}` in `CLAUDE.md` to pick the shape:

- **`single-repo`** (default) — one codebase. Exactly the flow above, no
  further setup.
- **`monorepo`** — one repo, several packages/apps (a service, an admin
  web app, a mobile app, etc. as sibling directories). Add a **Components**
  table to `CLAUDE.md` naming each package, its layer, and its path.
- **`multi-repo`** — one repo per component (classic microservices:
  separate repos for the database/schema, the REST/GraphQL service, the
  admin web app, the end-user web app, Android, iOS, a browser extension —
  any mix). Component repos are expected checked out as siblings under one
  `{{WORKSPACE_ROOT}}`; the feature's artefacts (spec, design, plan,
  progress, review report) live in one designated `{{HUB_REPO}}` so a
  cross-repo feature still has one place that describes the whole thing.

Either way, each component keeps **its own** `CLAUDE.md` with its own
`{{TEST_CMD}}`, `{{LINT_CMD}}`, `{{MAIN_BRANCH}}`, etc. — a mobile app's
settings have nothing to do with a service's, and this methodology never
assumes they match.

When a component depends on another (per the Components table's
`depends-on` column), `/tech-design` writes a **contract** — the shape of
whatever boundary crosses between them — so dependent components can be
planned and built in parallel against that contract instead of waiting on
a live, deployed dependency. `/implement review` then re-checks both sides
against each other once they're both built, catching drift a contract
alone can't prevent. See `CLAUDE.md`'s "Cross-component work" section for
the full mechanics.

## Install

Installing has two parts:

1. **The skills and agents**: either copy them into the project or install
   them as a plugin. See [Choose where the skills live](#choose-where-the-skills-live).
2. **The project setup**: `CLAUDE.md` with your settings, the Phase 6
   checklist, and the git hooks. This is needed either way, because the
   settings belong to each project. See [Single repo](#single-repo),
   [Monorepo](#monorepo) or [Multi-repo](#multi-repo).

### Choose where the skills live

| | Copy into the project | Install as a plugin |
|---|---|---|
| Where they live | The project's `.claude/skills/` and `.claude/agents/` | The `agentic-sdlc` plugin, installed for you or for the project |
| Commands | `/feature`, `/tech-design`, `/implement`, `/fix` | `/agentic-sdlc:feature`, `/agentic-sdlc:tech-design`, `/agentic-sdlc:implement`, `/agentic-sdlc:fix` |
| Team gets the same version | Yes, it's in the repo | Yes with project scope, which pins it in `.claude/settings.json` |
| Phase 6 retro edits to skills | A PR to the project | A PR to the plugin repo (or your fork), which reaches every project |
| Updates | Copy the new files in by hand | `claude plugin update agentic-sdlc@agentic-sdlc` |
| Available from any repo | Only where it's copied | Yes with user scope, which helps multi-repo |

Copying is the default: the harness is versioned with the code it governs,
and retro edits go through the same review as everything else. The plugin
suits running the methodology across many projects, or across many repos
of one multi-repo system. Use one or the other in a given project, not
both, or every command shows up twice.

#### Option A: copy into the project

Copy `.claude/` into the project (step 1 of the setup below).

#### Option B: install as a plugin

This repo is both the plugin and a one-plugin marketplace. Add the
marketplace once, then install at the scope you want:

```bash
claude plugin marketplace add andyghiuta/agentic-sdlc
```

```bash
claude plugin install agentic-sdlc@agentic-sdlc --scope user
```

- **`--scope user`**: available in every project on your machine.
- **`--scope project`**: enabled for everyone in the repo you run it from.
  It writes to `.claude/settings.json`, which you commit. Each teammate
  still runs the install command once to download it. To have Claude Code
  offer the marketplace to them automatically, also commit this:

  ```json
  {
    "extraKnownMarketplaces": {
      "agentic-sdlc": {
        "source": { "source": "github", "repo": "andyghiuta/agentic-sdlc" }
      }
    },
    "enabledPlugins": {
      "agentic-sdlc@agentic-sdlc": true
    }
  }
  ```

- Inside a session, `/plugin install agentic-sdlc@agentic-sdlc` does the
  same and asks for the scope. Run `/reload-plugins` if Claude Code asks
  you to.

To try a local checkout without installing, start Claude Code with
`claude --plugin-dir /path/to/agentic-sdlc`.

With the plugin, skip copying `.claude/` in the setup steps below. Copy
`CLAUDE.md`, the checklist and the templates from this repo as described.

### Single repo

1. Copy the project files in:

   ```bash
   cp -r .claude /path/to/your-project/   # Option A only; skip with the plugin
   cp CLAUDE.md /path/to/your-project/    # or merge into an existing CLAUDE.md
   mkdir -p /path/to/your-project/docs
   cp docs/PHASE-6-CHECKLIST.md /path/to/your-project/docs/
   ```

2. Fill in the **Value** column of the settings table in your project's
   `CLAUDE.md`: your real test command, lint command, issue tracker,
   deploy command, and so on. Leave the placeholder names in the left
   column alone; skills look values up by those names. Leave
   `{{REPO_MODE}}` as `single-repo`.

3. Install the branch-protection hooks (see
   [Branch-protection hooks](#branch-protection-hooks) below).

4. In Claude Code, from your project root, run `/feature` to start your
   first feature.

### Monorepo

Same as above, but:

- Copy `CLAUDE.md` (and `.claude/`, for Option A) to the monorepo
  **root**.
- In the root `CLAUDE.md`, set `{{REPO_MODE}}` to `monorepo` and fill in
  the **Components** table, one row per package/app, with `location`
  relative to the repo root.
- For a package whose stack differs from the root's (say, a Kotlin Android
  module in an otherwise TypeScript monorepo), copy
  [templates/component-CLAUDE.md](templates/component-CLAUDE.md) into the
  package directory, fill it in, and point that row's `settings` column at
  it. Packages that share the root's tooling can point `settings` at the
  root `CLAUDE.md` instead.
- Install the hooks once, at the monorepo root; there's one `.git`, so
  they cover every package.

### Multi-repo

- Check out every component repo as a sibling directory under one
  `{{WORKSPACE_ROOT}}` (e.g. `~/dev/acme/service-api`,
  `~/dev/acme/admin-web`, `~/dev/acme/mobile-android`, ...).
- Pick one repo as `{{HUB_REPO}}` (any component, or a dedicated
  coordination repo) and copy `CLAUDE.md` there (plus `.claude/`, for
  Option A). Set
  `{{REPO_MODE}}` to `multi-repo`, and fill in `{{WORKSPACE_ROOT}}`,
  `{{HUB_REPO}}`, and the Components table (each row's `location` relative
  to `{{WORKSPACE_ROOT}}`). If the hub is also a component, its own
  settings go in that same file's Settings table.
- In **every other** component repo, copy
  [templates/component-CLAUDE.md](templates/component-CLAUDE.md) to the
  repo root as `CLAUDE.md` and fill it in. This is the file each row's
  `settings` column points at. It's deliberately small: just that
  component's settings and an optional layer-order override, with the
  methodology itself staying in the hub.
- Give Claude Code access to the sibling repos. It only works inside the
  directory it was started in, so without this, reading or editing another
  component prompts for permission or is refused. In the hub's
  `.claude/settings.json`, list every other component's location:

  ```json
  {
    "permissions": {
      "additionalDirectories": [
        "../db-schema",
        "../admin-web",
        "../enduser-web",
        "../mobile-android",
        "../mobile-ios",
        "../browser-ext"
      ]
    }
  }
  ```

  For a one-off session, `claude --add-dir ../admin-web` does the same.
- Install the hooks **separately in every component repo**; there's no
  shared `.git` to hook once.
- Run `/feature` from `{{HUB_REPO}}`.

### Branch-protection hooks

Two hooks guard the protected branch: `pre-commit` refuses commits made on
it, and `pre-push` refuses pushes to it (which catches a local merge onto
`main` followed by a push). Install both in every repo that holds a
component: once for single-repo and monorepo, once per repo for
multi-repo.

First check whether the repo already uses a hook manager (husky,
lefthook, pre-commit, ...):

```bash
git -C /path/to/repo config core.hooksPath
```

If that prints nothing, no manager has redirected git's hooks, so copy the
scripts into `.git/hooks`:

```bash
REPO=/path/to/repo
cp hooks/pre-commit-branch-protection.sh "$REPO/.git/hooks/pre-commit"
cp hooks/pre-push-branch-protection.sh "$REPO/.git/hooks/pre-push"
chmod +x "$REPO/.git/hooks/pre-commit" "$REPO/.git/hooks/pre-push"
```

Check first that `.git/hooks/pre-commit` and `.git/hooks/pre-push` don't
already exist, since `cp` overwrites them. If either does, call the script
from inside the existing hook instead.

If `core.hooksPath` prints a path, a hook manager is in charge and
`.git/hooks` is ignored. Copy the two scripts somewhere in the repo and
call them from the manager's `pre-commit` and `pre-push` hooks. The
pre-push script reads the list of refs being pushed from standard input,
so make sure the manager passes that through.

For multi-repo, once you've run those checks for every component and
found no hook manager and no existing hooks, loop over the components
(adjust the list to yours):

```bash
for repo in db-schema service-api admin-web enduser-web mobile-android mobile-ios browser-ext; do
  cp hooks/pre-commit-branch-protection.sh "$WORKSPACE_ROOT/$repo/.git/hooks/pre-commit"
  cp hooks/pre-push-branch-protection.sh "$WORKSPACE_ROOT/$repo/.git/hooks/pre-push"
  chmod +x "$WORKSPACE_ROOT/$repo/.git/hooks/pre-commit" "$WORKSPACE_ROOT/$repo/.git/hooks/pre-push"
done
```

Both scripts protect `main` and `master` by default. If your
`{{MAIN_BRANCH}}` is something else, edit the `PROTECTED_BRANCHES` line in
each; keep the two lists the same. `git commit --no-verify` and
`git push --no-verify` skip the hooks. That's there for humans who need it
deliberately; no skill or agent in this repo ever uses it.

## Usage

```
/feature          # Phase 1 — interview a new feature into a validated spec
                   #   {{HUB_REPO}}/docs/<feature>/specs/spec.md
                   #   {{HUB_REPO}}/docs/<feature>/acceptance/*.feature

/tech-design       # Phase 2 — design, scaled to size AND (monorepo/
                   #   multi-repo) topology: single- vs cross-component
                   #   docs/<feature>/design/system-design.md
                   #   docs/<feature>/design/decisions/ADR-*.md
                   #   docs/<feature>/design/contracts/*.md   (cross-component)
                   #   docs/<feature>/design/ux-spec.md (+ mockups/)

/implement         # Phases 3-5 — plan (tasks tagged per component,
                   #   ordered by each component's own layering rule plus
                   #   the cross-component dependency graph), build (TDD,
                   #   task by task, reviewed before every commit, in the
                   #   right repo), then a layered review including a
                   #   cross-component integration check. Resumable:
                   #   re-run /implement after an interruption and it
                   #   picks up where progress.md left off, per component.

/fix               # The light path — a bug or small change: reproduce and
                   #   prove the root cause, Senior Dev confirms, TDD build
                   #   with per-task review, Senior Dev signs off
                   #   docs/fixes/<fix>.md
```

With the plugin, the same commands are `/agentic-sdlc:feature`,
`/agentic-sdlc:tech-design`, `/agentic-sdlc:implement` and
`/agentic-sdlc:fix`.

`/implement` and `/fix` only run when you type them. Claude won't start
them on its own, because they write code and make commits. `/feature` and
`/tech-design` can also be picked up from a plain request like "let's
spec out bulk export"; `/feature` suggests `/fix` when the request looks
like a bug or a small change.

Build runs in your current checkout by default. To keep that checkout
free, you can opt into a git worktree when `/implement` shows you the
plan, or at `/fix`'s first gate. Set `{{WORKTREE_SETUP_CMD}}` in
`CLAUDE.md` to copy ignored files like `.env` into it and install
dependencies; see `CLAUDE.md`'s Worktrees section.

Each agent sets its own model in its frontmatter, so cost doesn't depend
on the model your session runs. The agents that run per task or check
facts against code (`task-implementer`, `task-reviewer`, the validators,
`contract-reviewer`, `external-review-handler`) use Sonnet. The ones whose
mistakes carry into everything after them (the interviewer, the designer,
the planner, `fix-investigator`, `feature-reviewer`,
`architecture-reviewer`) use Opus. A task
still failing review at fix round 3 gets an Opus implementer. Change
`model:` and `effort:` in `.claude/agents/*.md` to retune.

Your own session's model is still your choice, and during `/implement` it
runs the orchestrator, which can be the largest single share of a
feature's usage, even in a session that only runs `/implement build`:
every turn re-reads its whole conversation, and the conversation grows
with each task. The biggest lever is a Sonnet session for every phase:
the orchestrator dispatches, relays and commits, while the agents doing
the hard thinking keep their own model. Use Opus where you want a stronger
partner for a gate discussion, most likely `/tech-design`. Each command
checks this when it starts, and also offers a fresh session if the
conversation is already long. For a long Build, stop and
resume it in a fresh session now and then (`/clear`, then
`/implement build`); `progress.md` picks it up exactly where it stopped.
The same goes for starting each phase in its own session, since every
phase reads what it needs from the feature folder. The orchestrator also
batches its per-task bookkeeping into as few turns as it can, and agents
keep their reports short and don't read test logs whole, for the same
reason.

A subagent's prompt cache lasts five minutes by default, so one that waits
longer than that, for you or for another agent, has its whole context
billed again when it's continued. That's why design fixes, re-validation
and the check on a review fix go to fresh agents with a short brief, and
why `requirements-interviewer`, which waits for your answers, sets
`experimental.cacheTtl: 1h` (Claude Code 2.1.248 or later; older versions
ignore it). Don't set that on every agent: an hour-long cache costs more
to write, and most agents finish without waiting.

Then work through [Phase 6's checklist](docs/PHASE-6-CHECKLIST.md) by hand:
decide rollout order across components, merge, deploy/release each one
(accounting for app-store/extension-store review lead time), validate the
outcome in production, and run a retrospective that edits the harness
itself — so the next feature starts ahead of this one.

## Releasing the plugin

`.claude-plugin/plugin.json` sets `version`, and plugin installs stay on
that version until it changes. When a change to the skills or agents
should reach plugin users, bump `version` in the same commit, then check
the manifests with `claude plugin validate .`. The project-copy install
isn't affected by this; those projects take changes by copying files in.

## Repo layout

```
CLAUDE.md                          # settings, repo mode, Components table, roles,
                                    #   artefact layout, cross-component rules, loop caps
.claude-plugin/
  plugin.json                      # plugin manifest; points at .claude/skills and .claude/agents
  marketplace.json                 # one-plugin marketplace, so the repo installs directly
.claude/
  skills/
    feature/SKILL.md               # /feature
    tech-design/SKILL.md           # /tech-design
    implement/SKILL.md             # /implement
    fix/SKILL.md                   # /fix
  agents/                          # 12 subagents backing the four skills
hooks/
  pre-commit-branch-protection.sh  # blocks commits made on a protected branch
  pre-push-branch-protection.sh    # blocks pushes to a protected branch
templates/
  component-CLAUDE.md              # per-component settings for monorepo/multi-repo
docs/
  PHASE-6-CHECKLIST.md             # manual Ship & Learn checklist
  <feature-slug>/                  # created per feature as you run the skills,
                                    #   in {{HUB_REPO}} for monorepo/multi-repo
```

## License

MIT — see [LICENSE](LICENSE).
