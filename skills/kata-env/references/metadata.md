# Evidence and handoffs

Use `kata show <ref> --json` for `issue.metadata`, `comments`, `verification`
and relationships. Dotted keys are literal JSON property names. Use
`kata meta get <ref> --json` for `metadata` and `revision`. Write one key with
`kata meta set <ref> <key> <value>`, clear it with `kata meta unset <ref> <key>`.
Use `--if-match <revision>` for guarded updates. Re-read on conflict. Metadata
revisions cannot detect every change to comments, issue content or Git.

## Six workflow keys

| Key | Issue | Writer | Value |
|---|---|---|---|
| `flow.spec_commit` | Iteration | Planner | Commit of latest agreed specification |
| `flow.milestone` | Milestone | Planner | Stable ID, e.g. `M2.1` |
| `flow.done_commit` | Milestone | Implementer | Revision meeting scope and documentation criteria |
| `flow.tested_commit` | Milestone | Implementer | Implemented revision that passed required checks |
| `flow.claim` | Milestone | Implementer | Current completion comment reference |
| `flow.fix_commit` | Finding | Implementer | Revision submitting the fix for review |

Use full Git hashes and string values. Absence means unestablished. Clear
obsolete fields instead of storing empty strings. Use the same evidence
rules for ad hoc work without assigning a milestone ID.

The planner enables native `verify.required` on each milestone and ad hoc
issue with `kata meta set <ref> verify.required true --json-value --agent`.
`create --meta` stores strings, so set this Boolean separately and verify it.
Use the [review exception procedure](../../kata-review/SKILL.md#explicit-self-review)
for the sole temporary relaxation. An unexpected missing or disabled flag
requires restoring Boolean true before work proceeds, including on resumption
or reopening. Report it during read-only preflight and delegate the repair
before other changes.

## Derive progress

- **Done** requires implemented acceptance criteria, current documentation,
  completed required tasks and a matching implementation revision.
- **Tested** requires successful required checks against that revision.
  Inspect the claim for actual commands, results and limitations. Missing,
  failed or skipped required checks leave verification incomplete.
- **Reviewed** requires a whole-scope pass covering the current claim with
  no unresolved findings. Match the claim's handle in `verification.confirmed`
  and check the verdict's actual author, teammate, evidence and scope. The
  explicit self-review procedure provides the separately labeled exception.
  Check closure reason and evidence. A reopened issue needs a fresh review.
  A closed status, missing findings or an old confirmation alone proves no pass.

A completion claim is a comment, distinct from an ownership claim. Prefer
the full `comment.uid` returned by `kata comment <ref> --json` with a body.
Resolve it in `comments` to the current `c:…` handle for verdicts and closure.
For truncated results retrieve the relevant thread with
`kata show <ref> --thread <comment-uid> --json`. Preserve old claims and
verdicts. Submit a new claim for a new attempt. A refutation of an earlier
submission can remain visible after a later pass. Match each verdict to its
target and verify resolution of the underlying findings.

Compare the claimed base, implementation and specification revisions with
the working tree and relevant later changes. Check for intervening commits
outside the milestone. Unrelated commits alone do not invalidate a pass.
Before further implementation edits to unreviewed work, the implementer clears
the claim and invalidated testing and implementation evidence. Rerun affected
checks. An amended plan requires reassessment. Keep historical passes intact.
If evidence is inconsistent, investigate before advancing.

| Observed state | Next assignment |
|---|---|
| Incomplete implementation or checks | Implement or verify |
| Implemented and tested, missing submission | Implementer repairs handoff |
| Current claim awaiting a verdict | Independent review |
| Reviewer editorial commit awaiting verification or closure | Resume review against the original claim |
| Open finding without a current fix, or fix rejected | Implementer fixes it |
| All fixes submitted with fresh checks and claim | Whole-milestone re-review |
| Review passed, delivery still pending | Follow the applicable delivery conditions |

Rejection overrides an old `flow.fix_commit`. The implementer clears or
replaces that field on the next attempt. Report progress on demand as a
Done / Tested / Reviewed table with next actions. Distinguish self-review.
Keep live progress in Kata and derive reports from the evidence.

## Editorial corrections

For a [reviewer's editorial correction](../../kata-review/SKILL.md#editorial-corrections),
Done and Tested still refer to the submitted revision. Verify the original
claim, the exact Git diff through the editorial commit and any later changes.
The only additional change relevant to the assignment may be the isolated,
meaning-preserving correction. Require evidence of affected checks on the
corrected tree, both revisions in the verdict and close, and confirmation
of the implementer's claim. No workflow key changes hands.

On interruption inspect Git and the existing verdict before retrying. Complete
missing checks or evidence before closing. If verification fails or the diff
is uncertain, keep review open. Further implementation changes require fresh
checks and a new implementer claim.
