# tickit design

Date: 2026-10-26

## Purpose

A Claude Code skill that turns a list of planned work into tracker tickets, **one at a time**, with the user approving each ticket before it's created.

It fixes one failure: asked for "tickets for these five things", an agent files all five at once, in dense agent-style prose, with nobody having agreed to any of them. tickit replaces that with a loop: record the batch, then for each ticket check for duplicates, ask what's missing, draft in plain language, get approval, create, read back, record.

## Scope

- **In:** filing tickets from a list that already exists (from a spec, a breakdown, or the conversation).
- **Out:** deciding what the tickets should be. With no list, tickit says so and stops. Also out: bulk creation, editing existing tickets beyond linking, closing work.

## Modes

| Mode | When | Batch issue | Tickets' parent |
|---|---|---|---|
| Breakdown | Filing the planned children of an existing parent issue | Yes, sub-issue of the parent | The parent |
| Spin-off | Out-of-scope work turns up during other work | Yes, links to where the work came from | A new follow-up parent issue |
| Single | One standalone ticket | None | None |

## Layout

Same shape as the `supervisor` repo:

```
skills/tickit/
├── SKILL.md                     the process and hard rules
├── references/
│   ├── trackers.md              named operations, mapped to gh commands
│   ├── writing-style.md         how to write a ticket a teammate can act on
│   ├── batch-record.md          layout of the batch issue body
│   └── profile-setup.md         first-run profile creation
└── profiles/
    ├── example.md               committed, annotated
    └── <repo>.md                real profiles, git-ignored
```

The process speaks in named operations (`search-issues`, `create-issue`, `set-parent`, ...). `trackers.md` maps them to the GitHub CLI. A new tracker is a new section in that file, and the profile's `tracker:` field picks it.

## Hard rules

1. One approval creates one ticket. Approval is a clear yes to the exact draft shown.
2. tickit doesn't invent the list.
3. Duplicate search before drafting, with a check that search works when it finds nothing.
4. Questions are capped per ticket (profile, default 5). At the cap, draft with assumptions written into the ticket.
5. Plain language a teammate can act on (`writing-style.md`).
6. Fields come from what the repo actually has (labels, issue types, milestones, project fields), found at run time.
7. The batch issue is the only run state. No local scratch files.

## Batch issue

A tracker issue, titled `Ticket batch: <parent title>`, whose body (`batch-record.md`) lists each candidate with a status (`pending`, `drafting`, `filed #n`, `skipped`, `duplicate of #n`) and the answers given for each. Creating it needs approval; that approval covers keeping its status and answers sections current for the run, each update reported in one line.

## Resume

On start, look for an open batch issue for the same parent. If found, read it and continue from the first unfinished entry, reusing recorded answers. Before redrafting an entry left at `drafting`, search for an issue with its title, in case it was created before the record was updated.

## Testing

Pressure scenarios against a scratch GitHub repo: "just file them all", a candidate that duplicates an existing issue, a user who never stops adding detail (question cap), resume after a context reset, a repo with no issue types or no permission to set a parent.
