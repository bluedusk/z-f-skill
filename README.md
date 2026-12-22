# z-f

An agent skill that carries a feature across coding sessions. Each Jira card gets a folder of
markdown files, so a new session with no chat history can read the card and continue the work.

## What it keeps

| File | Holds |
|---|---|
| `index.md` | Card home page and notes |
| `plan.md` | The plan of record, written for an agent with no context |
| `memory.md` | Status and decision log |
| `context.md` | Code references, design decisions, docs |
| `info.md` | Jira and PR links |
| `test.md` | How to test |

## Install

```bash
git clone https://github.com/bluedusk/z-f-skill.git
mkdir -p ~/.claude/skills
cp -r z-f-skill/skills/z-f ~/.claude/skills/
```

The first `/z-f` command on each machine asks where cards should live (an Obsidian vault or any
folder) and saves the answer to `~/.config/z-f.conf`. To set or change it yourself:

```bash
mkdir -p ~/.config
echo 'CARDS_DIR="/absolute/path/to/Cards"' > ~/.config/z-f.conf
```

PR checks use the [GitHub CLI](https://cli.github.com).

## Use

On a branch named after a ticket, such as `ABC-123-error-page`, run `/z-f init`. Any Jira
project key works.

| Command | Does |
|---|---|
| `/z-f init` | Create the card folder and catch up on state |
| `/z-f status` | Show status and latest activity |
| `/z-f info` | Show links |
| `/z-f list` | List active cards |
| `/z-f sync` | Check the card against the PR, plan and code |
| `/z-f summarize` | Write a summary and mark the card done |
| `/z-f archive` | Tag the card as done |
| `/z-f close` | Run sync, summarize and archive |

After `init`, the skill logs decisions, links and status changes as you work.
