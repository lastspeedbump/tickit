# Tracker operations

`SKILL.md` refers to tracker operations by name. This file maps each name to real commands for each supported tracker. The repo's profile chooses the tracker (`tracker:` field).

Reading is always allowed. Every **write** is visible to other people, so show the exact text first and get the user's approval. The one standing approval is the batch issue: approving its creation covers keeping its Tickets and Answers sections current for the run. Report each of those updates in one line.

## Operations every tracker must define

| Operation | Read/Write | Purpose |
|---|---|---|
| `search-issues <terms> [window]` | read | Open issues, plus closed ones inside the window, matching the terms |
| `read-issue <id>` | read | Title, body, state, type, labels, milestone, parent, sub-issues, project items, URL |
| `list-fields` | read | Labels, issue types, milestones, assignable users, project fields |
| `find-batch <parent>` | read | An open batch issue for this parent, if any |
| `create-issue <draft>` | write | New issue with title, body, type, labels, milestone, assignee |
| `set-parent <child> <parent>` | write | Make one issue a sub-issue of another |
| `set-project-fields <id> <fields>` | write | Add to a project and set its fields |
| `edit-body <id> <file>` | write | Replace an issue's body (used for the batch issue) |
| `comment <id> <file>` | write | Comment on an issue |
| `close-issue <id>` | write | Close an issue as completed |

## GitHub (`tracker: github`)

Needs a recent GitHub CLI (`gh`), one whose `gh issue create --help` lists `--parent` and `--type`, signed in (`gh auth status`). Pass `--repo <owner>/<repo>` when you're running outside the repo.

| Operation | Command |
|---|---|
| `search-issues` | `gh issue list --state all --limit 30 --search "<terms> in:title,body" --json number,title,state,closedAt,labels,url`. Ignore closed results older than the window |
| `read-issue` | `gh issue view <n> --json number,title,body,state,issueType,labels,milestone,assignees,parent,subIssues,projectItems,url` |
| `list-fields` | Labels: `gh label list --limit 200 --json name,description`. Milestones: `gh api repos/<owner>/<repo>/milestones --jq '.[] \| {title, due_on}'`. Issue types: see below. Project fields: `gh project field-list <number> --owner <owner> --format json` |
| `find-batch` | `gh issue list --state open --search "\"Ticket batch:\" in:title" --json number,title,body,url`, then keep the one whose body names this parent |
| `create-issue` | `gh issue create --title "<title>" --body-file <file> [--type <type>] [--label <a> --label <b>] [--milestone "<title>"] [--assignee <login>] [--parent <n>]` |
| `set-parent` | `--parent <n>` on `create-issue`, or later `gh issue edit <child> --parent <n>` |
| `set-project-fields` | `gh project item-add <number> --owner <owner> --url <issue-url> --format json`, then `gh project item-edit --id <item-id> --project-id <project-id> --field-id <field-id> ...` per field |
| `edit-body` | `gh issue edit <n> --body-file <file>` |
| `comment` | `gh issue comment <n> --body-file <file>` |
| `close-issue` | `gh issue close <n> --reason completed` |

Issue types are set per organization, so personal repos have none. To list them:

```bash
gh api graphql -f query='query($o:String!,$r:String!){repository(owner:$o,name:$r){issueTypes(first:25){nodes{name description}}}}' -f o=<owner> -f r=<repo> --jq '.data.repository.issueTypes.nodes'
```

Notes:
- Write bodies to a temporary file and pass it with `--body-file`, so shell quoting can't change what the user approved. Delete the file once the issue is created.
- Search ignores very common words and matches whole words, so try the key noun alone as well as a phrase.
- Project commands need the `project` token scope. If they fail on scope, tell the user they can run `gh auth refresh -s project`, and carry on without the project fields until they do.
- **Fallbacks.** No issue types: use a label (`bug`, `enhancement`, ...) and say so in the draft. Can't set a parent: put `Part of #<parent>` as the body's first line, and add the new issue to the parent's task list only if the user approves editing the parent.

## Adding another tracker

Copy the GitHub section, rename it (`tracker: jira`, `tracker: azure-devops`, `tracker: linear`, ...), and fill in a command or MCP tool for every operation in the table above. If an operation isn't possible, write "not supported: <what to do instead>", so the skill asks the user instead of improvising. Nothing else in the skill needs to change.
