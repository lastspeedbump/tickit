# The batch issue

One tracker issue holds everything about a run, so the run can stop and pick up again, even in a new session. The title is always `Ticket batch: <parent title>` so `find-batch` can locate it.

In Breakdown mode it's a sub-issue of the parent. In Spin-off mode it's a sub-issue of the new follow-up parent, and its Origin line points at the issue or PR the work came from.

## Body

```markdown
Filing tickets for #<parent> one at a time. Each one is reviewed and approved before it's created.

- **Mode:** breakdown | spin-off
- **Parent:** #<parent>
- **Origin:** #<issue or PR>          (spin-off only)
- **Started:** <YYYY-MM-DD>
- **State:** in progress | complete

## Tickets

| # | Candidate | Status |
|---|---|---|
| 1 | Retry failed webhook deliveries | filed #142 |
| 2 | Show delivery history in settings | drafting |
| 3 | Alert on repeated failures | pending |
| 4 | Webhook signing | duplicate of #97 |
| 5 | Rate-limit retries | skipped: covered by 1 |

## Answers

### 2. Show delivery history in settings
- How far back should history go? 30 days.
- Who can see it? Org admins only.
- Assumption: the list is paginated at 50 rows.

## Notes

Anything that affects more than one ticket: a scope line agreed between two tickets, a field that doesn't exist, a decision to change the list.
```

## Rules

- Statuses are exactly `pending`, `drafting`, `filed #n`, `duplicate of #n`, and `skipped: <reason>`.
- Only one entry is `drafting` at a time.
- Record each answer as soon as you get it, not at the end of the ticket. A reset in the middle of questioning shouldn't lose them.
- Change only the Tickets, Answers, Notes and State lines. Anything else needs its own approval.
- Write `complete` in State when every entry is finished, before offering to close.
