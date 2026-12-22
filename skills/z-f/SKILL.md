---
name: z-f
description: >-
  Feature workflow tracker for a Jira card — worktree, plan, decisions, links, status. Use when the
  user invokes /z-f or asks to start or resume a Jira card; when a conversation starts on a branch named after a ticket (e.g. ABC-123); or,
  with a card in place, the moment any of these happen: a plan is approved or revised, a design
  or implementation decision is made, a file or another repo is named as important, a Jira/PR link appears or a PR
  changes state, work completes or blocks.
---

# z-f: Feature Workflow

Carry a feature across sessions. Everything here serves one test: a **cold** session — new
context, no chat history — reads the card and continues the work.

## The card folder

Each card has a folder, `$CARDS_DIR/{ID}-{desc}/`, holding the card's `index.md` alongside
`plan.md`, `memory.md`, `context.md`, `info.md`, `test.md`.

- `{ID}` is the full ticket ID, project key included: `ABC-123`. Any Jira key works. In a branch
  name, match `[A-Za-z][A-Za-z0-9]+-[0-9]+` and uppercase it.
- `$CARDS_DIR` is set per machine in `~/.config/z-f.conf`, as one line:
  `CARDS_DIR="/absolute/path/to/vault/Cards"`. If the file is missing on a `/z-f` command, ask the
  user where cards should live on this machine before doing anything else. Never guess or reuse a
  path from another machine. Write the answer as an absolute path (on Windows, in Git Bash form:
  `/c/Users/...`), create the folder if it doesn't exist, then continue with the command. Outside
  a `/z-f` command, a missing file means this skill is dormant.

To resolve a card: take the ticket ID from the branch name or the user, then
`. ~/.config/z-f.conf && ls -d "$CARDS_DIR"/{ID}-*`. Always use the absolute path, because the
working directory is usually a code repo. This resolution is the same everywhere in this skill.

Write feature files only here, never into the code repo.

## When to READ

| Trigger | Read |
|---|---|
| Conversation starts on a ticket branch with a card folder | all five files |
| About to implement | `plan.md` (what's next), `context.md` (references to use) |
| About to test | `test.md` |

Reading all five at the start is the main continuity mechanism. Do it before answering.

## When to WRITE

Writing needs a resolved card folder holding `memory.md`. Without one, this skill is
dormant — on a ticket branch, mention `/z-f init` once and carry on with the work.

With a card in place, writing is automatic: write in the same turn the thing happens, without
asking permission, and mention it in one line ("Logged to context.md: …"). Before ending every
turn, ask: **did something just happen that a cold session needs?** If no, write nothing.

| What happened | Write to |
|---|---|
| Plan approved, or iterated into existence | `plan.md` + `memory.md` status — see [Plans](#plans) |
| Plan revised mid-feature | `memory.md` (why), then overwrite `plan.md` |
| Meaningful work done, blocker hit or cleared | `memory.md` |
| A file or function named as important | `context.md` → Code References |
| Another repo's logic named as reference | `context.md` → Cross-Repo References |
| Design or implementation decision, by the user, the team, or you with the user's agreement | `context.md` → Decisions |
| Decision reversed | `context.md` → replace it, keeping what it replaced and why |
| Ticket scope or acceptance criteria change | `context.md` → Jira Card + `memory.md` |
| Confluence / Slack / spec link | `context.md` → External Docs |
| Jira or PR link appears | `info.md` |
| PR created, approved, merged | `memory.md` frontmatter — see [Status](#status) |
| Test steps, edge cases, test data found | `test.md` |

Routine work — formatting, lint, test fixes to match implementation, renames, import order —
leaves no trace. The diff already says it.

**Decision rule.** *When* it happened → `memory.md`. *Where* to find it, or *why* it is built
this way → `context.md`.
The link itself → `info.md`. The plan of record → `plan.md`. How to test → `test.md`.
Each fact has exactly one home.

## Plans

`plan.md` is always written for a **cold** agent: zero conversation context, no access to
this chat, possibly a different repo than the current worktree. There is no draft mode. Run
the gate below silently after every write and fix inline — surface the plan only once it
passes. Do not wait to be asked whether it is ready.

**Never write `plan.md` alone.** The same step sets `memory.md` frontmatter: `status:
In Progress` and `current_work` = the first pending step.

When a plan is revised, log `- Plan revised: <what changed and why>` to `memory.md` first,
then overwrite `plan.md`. The log keeps the trail the overwrite destroys.

### Cold-read gate

A plan is ready when every box holds:

- [ ] **Repo and branch named**, with the exact commands to set up the working area.
- [ ] **Every touched file at its exact path** — including transitively affected ones: type
      files, context files, barrels, specs, consumers. A change to a shape lists every file
      that declares or consumes that shape.
- [ ] **Code, not prose.** Each step shows what to write. "Add a prop and thread it through"
      fails.
- [ ] **Signatures consistent across tasks** — a symbol's name, params and return type are
      identical everywhere; what Task N produces is what Task N+1 consumes.
- [ ] **No placeholders** in executable steps.
- [ ] **Tests with exact run commands** and expected pass/fail, using this repo's runner.
- [ ] **Verification commands** — lint, typecheck, build, format, at a scope that catches
      downstream breakage (`affected`, not just the edited unit).
- [ ] **Cross-repo and downstream work called out** — what the plan does *not* do but the
      feature needs at runtime.
- [ ] **Open items flagged** — decisions an implementer cannot make (prod URLs, product
      choices) are marked as open, not silently resolved.

Prefer settling open items over flagging them: if `mattpocock-skills:grilling` is installed, it
works the decision tree in rounds until nothing is silently assumed. For plan structure,
`superpowers:writing-plans` has three devices worth copying — the per-task
`Interfaces: Consumes/Produces` block, a `Global Constraints` header, and its task
right-sizing rule. Read it as a format reference; invoking it writes and commits a plan file
into the repo, which is the wrong home. For a card's plan, this overrides any general rule that
routes plan docs to that skill.

## Status

`memory.md` frontmatter `status` takes exactly these values. This table is the only place
they are defined.

| Trigger | status |
|---|---|
| Card created, no plan | `Planning` |
| `plan.md` written | `In Progress` |
| `gh pr create` ran, or a PR URL appears | `PR Raised` |
| PR approved | `PR Approved` |
| PR merged | `Merged` |
| `/z-f summarize` finished, or user says done | `Done` |

Every transition also refreshes `current_work`, and updates the card's row on the epic board
when `context.md` links one.

A populated `plan.md` sitting at `status: Planning` is drift. Fix it the moment you see it,
in the same turn — this is not a job for `/z-f sync`.

## Memory logging

`memory.md` is a progress log. An entry earns its place by telling a cold session something
it needs to continue:

- "Validation endpoint done and tested — form wiring is next"
- "Blocked on the search API — waiting on team X to expose the endpoint"
- "Split into two PRs — one API, one UI"

Format:

- One bullet per logical change, ~15 words, with the *why* when it isn't obvious.
- At most 5 bullets a day. Needing more means the entries are too granular.
- Newest date first, under `## Log`. Insert each entry in place under today's heading —
  reverse-chronological order means a blind append lands in the wrong year.
- Every memory write refreshes `current_work`. A log entry describing finished work while
  `current_work` still calls it pending is drift.

**Compaction.** Reading `memory.md` at conversation start: entries older than 7 days collapse
into one "Prior work" paragraph at the bottom, and the dated originals go.

## Context and info capture

Append to `context.md` under the matching heading as things come up, one line each, with
enough detail that a cold session can find the thing without this conversation:

- **Code References** — `src/lib/validation.ts:parseInput()` — form validation
- **Cross-Repo References** — design-system `src/components/ErrorPage.tsx` — error page behaviour to match
- **Decisions** — 2026-01-15: validate on the server — client-side had a race condition
- **External Docs** — Confluence pages, Slack threads, API specs

Jira and PR URLs go straight into `info.md` as they appear. Add them without asking.

## Epic linkage

A card may belong to an epic at `$CARDS_DIR/../Epics/{ID}-{desc}/`. Epics never live in
`Cards/`. An epic folder holds:

- `index.md` — dashboard: a card board (status, owner) linking each child card folder
- `decisions.md` — dated epic-wide decisions
- `meetings.md` — dated meeting notes; outcomes are promoted to `decisions.md`

Rules:

- `context.md` links the epic dashboard; every status change updates the card's board row.
- A decision affecting more than this card belongs in the epic's `decisions.md`. Link to it
  from `context.md` rather than copying it.
- On `init`, if the ticket appears on a known epic board, link both directions.

## Commands

`init`, `status`, `info`, `summarize`, `sync`, `list`, `archive`, `close` — see
[`commands.md`](commands.md). Read it when the user types one.
