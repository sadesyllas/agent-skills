# Identity, claims and handoff

Keep the effective Kata actor shown by `kata status <ref> --json`. Its
`actor` and `owner` describe responsibility. The issue author can differ.
Assign each real worker one unique, role-neutral teammate name, for example
`abc4-run7-w2`. Include a fresh run identifier to avoid collisions. Keep that
name for the life of the agent, including across role changes. Use
`kata --teammate <name> …` on supported mutations, especially creation,
claims of completion and verdicts. Never change identity to imply independence.

## Assignment

- Claim active work with `kata claim <ref> --if-unowned --ttl 2h --agent`.
  Leave future work unclaimed. While coordinating, hold the iteration and
  current milestone through delegated assignments. Claim active tasks and
  findings as needed. Keep the same actor's assignment through consecutive
  orchestrated implementation, review and fix steps.
- Check owner, expiry and session provenance before dispatch and on resume.
  Renew established claims before expiry with `kata claim <ref> --ttl 2h --agent`.
  Matching actor names alone cannot distinguish sessions. Investigate an
  unfamiliar claim or a lost lease before writing. Confirm the former worker
  has stopped before reclaiming. Never force a takeover.
- At a manual handoff or deliberate pause, first record the remaining work,
  then release only your established open assignments with
  `kata unassign <ref> --expect-owner <actor> --agent`. Reclaim on resumption.
  A reviewer taking a standalone assignment claims it before review.
  Expiration alone proves neither failure nor success.

## Communication

The active worker owns its issue's `work.attention` and `work.attention_msg`.
Use `ok` during normal progress, `stuck` for a blocker or `needs-human` for
user input. Give the next role, action or obstacle in a short message.
Add `needs-review` at an unfinished handoff. Refresh stale signals on resume.
The coordinator reads worker state and delegates updates to the responsible
worker. Never edit `work.*` on closed issues.

Record the working branch in `work.branch` on the iteration. The PR manager
records the iteration PR in `work.pr_url`. Keep comments for durable evidence,
findings and decisions. For a verified close use `--done`, a specific
`--message` of at least 40 characters and typed evidence such as `--commit`,
`--test` or `--pr`. Check children first. Never close an issue with its own
unmerged PR. Confirm the resulting state after mutations with uncertain
outcomes before retrying.
