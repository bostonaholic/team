### Orchestrator-Emit Gate (PR / ship)

When the newest `review-<n>.md` and the newest `security-review-<n>.md` both
carry PASS and are current:

1. **Edit nothing before `team-pr` binds the review and security statuses**
   (from the newest `review-<n>.md` and `security-review-<n>.md`), including
   `CHANGELOG.md`, which `team-pr` updates after binding. A record is current
   only over a tree clean outside `docs/plans/`, so an edit here binds `stale`.
2. **Never version here.** Touch no version string, cut no dated changelog
   section, and put no version in the PR title. A reported owed bump is a
   *merge* precondition, not a cue to bump.
3. Call the Skill tool with `team-pr` to open one PR ready for review per
   repo with commits ahead. Do not stop to ask.
4. **Link the ticket on PR open.** If `1-task.md` has `ticketId`
   set, apply the ticket-lifecycle rules in
   [tracking rules](../../team-pr/references/tracking.md). `team-pr` passes
   the closing line: in multi-repo mode only the home repo's PR carries the
   closing keyword, and companions get a non-closing qualified reference.
   Move the ticket to in-review when the home PR opens ready for review.
   Never close it by hand or block the pipeline on a tracker update.
5. Report the PR URL, the `ticketId`, and the absolute worktree-rooted
   `docs/plans/<id>/` path. Mark all TodoWrite items complete.
6. **Leave the worktree(s) in place.** Clean up a worktree only after its PR
   merges or on explicit user request, following "Ship (teardown)" in the
   [worktree playbook](../../team-worktree/playbooks/worktree.md) for every
   involved repo.
