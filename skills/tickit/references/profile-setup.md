# Creating a repo profile

Run this when `/tickit` finds no `profiles/<repo>.md`. Copy `profiles/example.md` and fill it in.

1. **Fill in what you can observe first,** and mark those values `[observed]`:
   - Owner and repo, from `git remote get-url origin`
   - Tracker: if the remote is on github.com, suggest `github` and check `gh auth status`
   - Labels, issue types, milestones and projects, using `list-fields` from `trackers.md`
   - The repo's existing ticket style: read the 10 most recent issues (`gh issue list --limit 10 --json number,title`), plus two or three of them in full. Note title patterns, common sections and the labels people actually use
2. **Ask the user only about what you couldn't observe,** in one message, offering a default for each:
   - Labels to add to every ticket. Default: none.
   - Project and its fields (status, priority, size), if any. Default: none.
   - Default assignee. Default: none.
   - Questions allowed per ticket. Default: 5.
   - How far back to search closed issues for duplicates. Default: 180 days.
   - Anything team-specific about how tickets are written.
3. Show the finished profile, save it on approval, and tell the user it's git-ignored and stays on this machine.
4. If the profile names a tracker that `trackers.md` doesn't cover, say so. Offer to draft that tracker's section, or to run with the user creating each approved ticket by hand.
