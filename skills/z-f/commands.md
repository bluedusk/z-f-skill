# z-f commands

The explicit-command branch of [`SKILL.md`](SKILL.md). Card-folder resolution, the status
table, and the cold-read gate live there and are not repeated here.

Every command except `init` and `list` resolves its target by:

1. The explicit name if passed (`/z-f status ABC-123-foo`)
2. Otherwise the current git branch matched against card folder names — ask if several match
3. No match → suggest `/z-f init <name>`

## `/z-f init [name]`

Create the card folder and its files, then catch up on state. Idempotent: an existing card
folder keeps its files untouched, and the run continues at step 5.

1. Name defaults to `git branch --show-current`. Outside a git repo, stop and say
   "Not in a git repository. `/z-f init` requires a git repo."
2. Extract the ticket ID (e.g. `ABC-123`). None found → ask for it.
3. Find an existing card, as `SKILL.md` describes.
4. If none, create `$CARDS_DIR/{ID}-{short-desc}/` and copy every file from this skill's
   `templates/` into it. In `index.md`, replace `{{ID}}` with the ticket ID and `{{REPO}}`
   with the repo name.
5. Run the `/z-f sync` logic below.
6. Confirm: "Feature `<name>` initialized. Files at `$CARDS_DIR/{ID}-{desc}/`." Include
   anything sync found.

## `/z-f status [name]`

Read `memory.md` frontmatter and the newest log entry. Print:

```
Status: <status> — <current_work>
Last activity: <date> — <latest log bullet>
```

## `/z-f info [name]`

Print `info.md`.

## `/z-f list`

Scan `$CARDS_DIR` for folders holding `memory.md`. Skip `_archive/` and any card whose
`index.md` is tagged `status/done`. Read each frontmatter and print:

```
Feature                      Status        Current Work
ABC-123-error-page           In Progress   Implementing error page
ABC-140-settings-redesign    PR Raised     Awaiting review
```

## `/z-f sync [name]`

Seven checks. Run all seven, then report every one — what changed, and what was already
consistent.

1. **PR state** — `gh pr list --head <branch> --state all --json state,url,reviewDecision`. Apply the
   status table in `SKILL.md` and add the PR URL to `info.md` if missing.
2. **Plan present** — `plan.md` empty while a plan exists in the conversation → flag it.
3. **Plan/status agreement** — `plan.md` populated but `status: Planning` → set
   `In Progress` and derive `current_work` from the first incomplete step.
4. **Jira link** — `info.md` Jira field empty → build the link from the branch's ticket ID
   and suggest it.
5. **Code references** — every path in `context.md` still exists. Flag the stale ones.
6. **Epic row** — if `context.md` links an epic's `index.md`, compare that board row's
   status and owner against this card. Flag drift.
7. **Cold read** — `plan.md` populated → run the cold-read gate in `SKILL.md`. Report which
   boxes fail.

## `/z-f summarize [name]`

1. Read `memory.md` in full, plus `plan.md` and `context.md`.
2. Draft `summary.md`: what was done and why, decisions that outlived the work, learnings,
   and anything a future card would want to find. Every plan task is accounted for —
   shipped, dropped, or deferred.
3. Show the draft. Revise until the user approves.
4. On approval, write `summary.md` and set `status: Done`.

## `/z-f archive [name]`

No `summary.md` → suggest `/z-f summarize` first. Otherwise flip the `index.md` frontmatter
tag `status/active` → `status/done` and confirm. The folder stays where it is, so links to it
keep working.

## `/z-f close [name]`

`sync` → `summarize` → `archive`, in that order, each per its section above. Stop between
steps if one surfaces a problem — an open PR, stale references, failing gate boxes — and ask
whether to fix or proceed. The point is a clean trail, so a problem is worth the pause.
