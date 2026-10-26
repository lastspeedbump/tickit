# Writing a ticket

Write for a teammate who knows the codebase but missed the conversation that produced this ticket. They should be able to start work from the ticket alone, without asking you anything.

## Title

- Say what changes, starting with a verb: "Retry failed webhook deliveries", not "Webhook improvements".
- For a bug, say what's wrong: "Export drops rows after the first 1,000".
- Around 4 to 10 words. No prefixes like `[FEAT]` unless the repo already uses them.

## Body

Use these sections, in this order, and leave out any that would be empty:

```markdown
## Why
One to three sentences: the problem or goal, and who it affects.

## What to do
The change, in a few sentences or a short list. Name files, endpoints, tables and settings by their real names or paths.

## Done when
- [ ] Observable results someone could check without reading the code
- [ ] ...

## Not included
Things a reader might assume are part of this, but aren't. Link the ticket that covers them, if there is one.

## Assumptions
Guesses made because a question went unanswered. Each one is something the person picking this up should confirm.

## Links
Parent, related issues, the spec or doc, a key file or line.
```

For a bug, replace "What to do" with:

```markdown
## Steps to reproduce
1. ...

## Expected
## Actual
```

## Style

- Plain words. Write "use", not "leverage". Write "check", not "validate the correctness of".
- Short sentences, active voice.
- Be specific. "Slow" becomes "takes 8 seconds on a 50 MB file". "Some users" becomes "users on the Team plan".
- Spell out abbreviations the first time, unless every engineer on the team would know them.
- Under about 250 words. A long ticket usually means two tickets, so suggest a split.
- No agent voice: no "I have analyzed", no summary of the conversation, no emoji, no bold scattered through sentences.
- Don't paste the chat. Pull out the decisions and put them where they belong.
- "Done when" items are results, not steps. Write "Failed deliveries are retried up to 5 times", not "Add a retry loop".

## Choosing a type

Use the repo's issue types if it has them, otherwise the matching label:
- **Bug:** something that worked, or was meant to work, doesn't.
- **Feature:** new behaviour someone will notice.
- **Task:** work with no direct change to behaviour (refactor, upgrade, docs, cleanup).

If a candidate is both a bug and a feature, it's probably two tickets.
