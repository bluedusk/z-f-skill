# z-f

An agent skill that carries a feature across coding sessions. Each Jira card gets a folder of
markdown files, so a new session with no chat history can read the card and continue the work.

## What it keeps

| File | Holds |
|---|---|
| `index.md` | Card home page and notes |
| `plan.md` | The plan of record, written for an agent with no context |
| `memory.md` | Status and progress log |
| `context.md` | What the Jira card asks for, decisions and why, code references, docs |
| `info.md` | Jira and PR links, branch, worktree |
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

In the repo the card changes, run `/z-f init ABC-123` or pass the Jira URL. Any Jira project key
works. It creates a git worktree and branch, creates the card folder, and fills it from the Jira
card. Reading Jira needs a Jira MCP server or CLI; without one, it asks you to paste the card.

| Command | Does |
|---|---|
| `/z-f init <ticket>` | Create the worktree and card, fill it from Jira, catch up on state |
| `/z-f status` | Show status and latest activity |
| `/z-f info` | Show links |
| `/z-f list` | List active cards |
| `/z-f sync` | Check the card against Jira, the PR, plan and code |
| `/z-f summarize` | Write a summary and mark the card done |
| `/z-f archive` | Tag the card as done |
| `/z-f close` | Run sync, summarize and archive |

After `init`, the skill logs decisions, links and status changes as you work.
