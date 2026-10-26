# Profile: example-repo

<!-- Copy to profiles/<repo>.md. Real profiles are git-ignored; only this example is committed. -->

## Repository
- Remote: `github.com/<owner>/example-repo`

## Tracker
- tracker: `github`  <!-- see references/trackers.md -->
- Issue types: Bug, Feature, Task  <!-- or "none: use labels bug / enhancement / chore" -->
- Project: `Roadmap` (number 3), fields Status = `Todo`, Priority, Size  <!-- or "none" -->

## Tickets
- question_cap: `5`
- duplicate_window: `180 days`
- Labels on every ticket: none
- Default assignee: none
- Milestone: ask each time

## Writing
- Titles start with a verb; no prefixes.
- Every ticket links the spec in `docs/specs/` when there is one.
- "Done when" items should be checkable by QA without reading the code.

## Notes
- The `needs-triage` label is applied by a bot; don't add it by hand.
