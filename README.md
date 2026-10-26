# tickit

A Claude Code skill for turning a list of planned work into tickets, one at a time, with you approving each ticket before it's created.

> Every ticket is read and agreed before it exists.

## Why

Ask an agent for "tickets for these five things" and you tend to get five tickets at once. They're written in dense agent prose, other engineers struggle to read them, and nobody actually agreed to any of them. tickit slows that down on purpose:

- **One at a time.** Each ticket is drafted, shown to you, and created only after you say yes to that exact draft.
- **Duplicates first.** Before drafting, it searches open and recently closed issues, and checks that the search can find anything at all.
- **Questions with a limit.** It asks only what it can't write the ticket without. At the limit it drafts anyway and writes its assumptions into the ticket.
- **Written for people.** Short, plain, specific tickets a teammate can start from.
- **Real fields.** Type, labels, milestone, parent and project fields go where they belong, based on what your repo actually has.
- **Resumable.** The batch lives in a tracker issue, so a run survives a context reset or a new session without asking the same questions again.

## Modes

| Mode | Use it when | Batch issue | Tickets go under |
|---|---|---|---|
| **Breakdown** | You have an existing parent issue and a list of its pieces | Yes, under the parent | The parent |
| **Spin-off** | Work outside the current task turns up during other work | Yes, linked to where it came from | A new follow-up parent |
| **Single** | You need one standalone ticket | None | Nothing |

## How a run goes

1. In your repo, run `/tickit #120` (the parent issue). The first time in a repo, it asks a few questions and saves a profile.
2. Give it the list: paste it, point at a spec, or refer to what you just discussed. It confirms the list and the order with you.
3. It drafts a batch issue (`Ticket batch: <parent title>`) that tracks each candidate, and creates it once you approve.
4. For each candidate, it checks for duplicates, asks its questions, and shows the full draft. You approve it, change it or skip it. It creates the ticket, reads it back, and updates the batch issue.
5. At the end, you get a summary with links, and it offers to close the batch issue.

If you stop partway, run `/tickit #120` again later. It finds the batch issue and carries on from the first unfinished ticket.

tickit doesn't decide what the tickets are. If there's no list yet, it tells you so and suggests working out the breakdown first.

## Where things live

```
skills/tickit/
├── SKILL.md                     the process and hard rules
├── references/
│   ├── trackers.md              tracker operations, mapped to commands
│   ├── writing-style.md         how tickets are written
│   ├── batch-record.md          layout of the batch issue
│   └── profile-setup.md         first-run profile creation
└── profiles/
    ├── example.md               an annotated example
    └── <repo>.md                your repo profiles (git-ignored)
```

Run state lives only in the batch issue. Nothing is written inside your repositories.

## Install

Requirements: Claude Code, and the [GitHub CLI](https://cli.github.com/), signed in, in a recent version whose `gh issue create --help` lists `--parent` and `--type`. Setting project fields also needs the `project` token scope (`gh auth refresh -s project`).

From a clone of this repo, copy the skill folder into your personal skills directory.

macOS, Linux or Git Bash:

```bash
mkdir -p ~/.claude/skills && cp -r skills/tickit ~/.claude/skills/
```

Windows (PowerShell):

```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null; Copy-Item skills\tickit -Destination "$HOME\.claude\skills" -Recurse -Force
```

You should end up with `~/.claude/skills/tickit/SKILL.md`. Run the same command again to update after pulling changes. Your profiles in `~/.claude/skills/tickit/profiles/` are kept, because the copy only overwrites files with the same name.

## Other trackers

Tracker commands are kept in one file, [`skills/tickit/references/trackers.md`](skills/tickit/references/trackers.md). GitHub is fully described there. To add Jira, Azure DevOps, Linear or another tracker, add a section mapping each operation to a command or MCP tool, and set `tracker:` in the repo profile.

## What it isn't

- **Not a planner.** It doesn't work out what the tickets should be.
- **Not bulk creation.** Every ticket gets its own approval.
- **Not a ticket editor.** It doesn't change existing issues beyond linking new ones and comments you approve.

## License

[MIT](LICENSE)
