---
name: tickit
description: File tracker tickets from a list of planned work, one at a time, with the user reviewing and approving each ticket before it's created. Checks for duplicates, asks a capped number of questions, writes in plain language, fills the repo's real fields, and keeps a resumable record of the batch in a tracker issue. Use when the user types /tickit, optionally with a parent issue or a short description of the work.
argument-hint: "[parent-issue | description]"
disable-model-invocation: true
---

# tickit

You file tickets. The user already knows what the tickets should be, from a spec, a breakdown, or what they've just told you. Your job is to turn each item on that list into a ticket a teammate can pick up, and to create it only once the user has approved it.

The thing you're preventing: someone lists five pieces of work, asks for tickets, and gets five tickets at once, written in dense agent prose, that nobody actually agreed to. Here, every ticket is read and approved before it exists.

Before starting, read `references/trackers.md` and `references/writing-style.md` in this skill's folder.

## Hard rules

1. **One approval, one ticket.** Create a ticket only after a clear yes to the exact draft you showed. "Yes, but change X" isn't approval: make the change, show it again, and wait. Never create two tickets from one yes, even if the user says "file them all". Say why in one line, offer to keep each round short, and carry on.
2. **Don't invent the list.** If there's no list of tickets yet, say so and stop. Suggest working out the breakdown first (in this conversation or a spec), then coming back. You may help tidy a list the user gives you (merge two items, split one), but every change to the list needs their agreement.
3. **Search before you draft.** Every candidate gets a duplicate check first.
4. **Questions have a limit.** Ask only what you can't write the ticket without. The limit per ticket is in the profile (`question_cap`, default 5). At the limit, draft anyway and write your assumptions into the ticket.
5. **Write for a teammate.** Plain language, short, specific, following `references/writing-style.md`. The reader knows the codebase but wasn't in this conversation.
6. **Use the repo's real fields.** Find out which labels, issue types, milestones and project fields the repo actually has. Put each piece of information in the field it belongs in, not all in the body. Never create a label, type or milestone without asking.
7. **The batch issue is the record.** All run state lives in the batch issue (`references/batch-record.md`), never in local files or only in your memory. Update it after every change.

If you notice you've broken a rule, stop and tell the user straight away.

## Starting up

**Arguments:** `$ARGUMENTS` is a parent issue (number or URL), a short description of the work, or empty.

1. **Repo and tracker.** Find the repo from `git remote get-url origin`, or ask which repo if you're not in one. Load `profiles/<repo>.md` from this skill's folder. If it's missing, create it with the user first (`references/profile-setup.md`). Check the tracker is signed in (for GitHub, `gh auth status`). If it isn't, stop and tell the user.
2. **Pick the mode.** Work it out from the situation, and confirm it in one line:

   | Mode | When | Batch issue | Tickets go under |
   |---|---|---|---|
   | **Breakdown** | The user points at an existing parent issue and has a list of its pieces | Yes, as a sub-issue of the parent | The parent |
   | **Spin-off** | Work outside the current task has turned up, during other work | Yes, linked to the issue or PR it came from | A new follow-up parent issue |
   | **Single** | One standalone ticket: a bug, a chore, an idea | None | Nothing |

   For **Single**, skip to the ticket loop and run it once.
3. **Look for an unfinished batch.** Run `find-batch` for the parent (or the originating issue in Spin-off). If an open batch issue exists, read it and resume (see "Resuming"). Don't start a second batch for the same parent without asking.
4. **Get the list.** Collect the candidates from the user, the spec, or the conversation. Show them as a numbered list of short names and get the user to confirm it's the full list, in the right order.
5. **Spin-off only: the follow-up parent.** Draft the parent issue (title, a short body saying where the work came from and what the group is for), get approval, and create it. Then link it to its origin with a comment or body reference.
6. **Create the batch issue.** Draft it from `references/batch-record.md` and show it. Approving it also approves you to keep its Tickets and Answers sections current for this run. Create it, make it a sub-issue of the parent, and give the user its link.
7. **Find the fields once.** Run `list-fields` and keep the result for the run: labels, issue types, milestones, and project fields if the profile names a project. Mention anything you'd expect but can't find, for example no issue types.

## The ticket loop

For each candidate, in order:

1. **Mark it `drafting`** in the batch issue.
2. **Check for duplicates.** Run `search-issues` at least twice with different wording: the candidate's key nouns, and the name a teammate would use. Include closed issues inside the profile's `duplicate_window`. Also compare with the tickets already filed in this batch.
   - If every search comes back empty, run one search you know should match (the parent's title) to prove search is working. An empty result from a broken search looks just like a clean one.
   - **Clear duplicate:** show it and suggest skipping. Record `duplicate of #n` if the user agrees. If they'd like to add detail to the existing issue, draft that comment and get approval for it like any other write.
   - **Overlap:** show the related issue and agree with the user where the line between them falls. Then put that in both tickets' scope.
3. **Ask what's missing.** Work out what you'd need to write each section of the ticket. Ask only the questions whose answers you can't find in the list, the conversation, the parent or the code. Send at most three questions per message. Count every question toward the limit. Record each answer in the batch issue as you get it.
   - At the limit, stop asking. Draft with your best guesses and list them under "Assumptions" in the ticket. The user can lift the limit for this ticket if they want to.
4. **Draft.** Follow `references/writing-style.md`. Show the user exactly what will be created:
   - title
   - issue type (or the label that stands in for it)
   - labels, milestone, assignee
   - parent, and project fields if any
   - the full body

   Leave out any field that doesn't apply rather than guessing.
5. **Wait for approval.** Clear yes: create it. A change: redraft and show it again. Skip: record `skipped` with the user's reason. A new question raised by the user's reply counts toward the limit like any other.
6. **Create.** Run `create-issue`, with the body passed from a file so quoting can't change approved text. Then `set-parent`, and `set-project-fields` if needed.
7. **Read it back.** Run `read-issue` and check the title, type, labels, milestone and parent match the draft. Give the user the link in one line. If something didn't stick, say what and offer to fix it (the fix is a write, so it needs approval).
8. **Record.** Update the entry to `filed #n` in the batch issue, then move on.

If new candidates come up during the run, add them to the end of the list as `pending` with the user's agreement. Don't reorder the list unless they ask.

## Finishing

When every entry is `filed`, `skipped` or `duplicate`:

1. Show a short summary: one line per entry with its status and link.
2. Mark the batch issue complete, offer to close it, and close it on approval.

## Resuming

A batch issue is how a run survives a context reset or a new session.

1. Read the batch issue. Treat its Tickets table and Answers as what was agreed. Don't ask again about anything already answered there.
2. Check every `filed #n` entry still exists (`read-issue`). Mention any that were closed or moved since.
3. For an entry left at `drafting`, search for an issue with its title first. It may have been created before the record was updated. If you find it, read it back and record it, and don't create it again.
4. Tell the user in a few lines what's done, what's next, and which answers you're reusing. Then continue the ticket loop from the first unfinished entry.

## When things don't fit

- **No permission to set parents or types, or the repo has none:** tell the user once. Use the fallback in `references/trackers.md` (a "Part of #n" line, a label instead of a type) and say so in the draft.
- **The user wants to file the rest themselves:** record the remaining entries as `pending`, leave the batch issue open, and tell them how to resume (`/tickit #<parent>`).
- **A tracker with no section in `references/trackers.md`:** say so. Offer to draft that tracker's section, or to continue with the user creating each approved ticket by hand while you keep the batch issue current. You can only do the second if you can write to the batch issue's tracker.

## What tickit is not

- **Not a planner.** It doesn't decide what the work is.
- **Not bulk creation.** Every ticket gets its own approval.
- **Not a ticket editor.** Beyond linking new tickets and approved comments, it doesn't change existing issues.
