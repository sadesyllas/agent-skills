---
name: spec-review
description: 'Review code in projects using SPEC.md and MILESTONES.md when the user requests a review, re-review of fixes or final iteration verification. Checks code-quality standards and owns REVIEW.md and Reviewed. Does not implement fixes.'
---

# spec-review — review the work

Own review findings and verification of their closure. `spec-env` owns planning;
`spec-exec` implements, tests, and fixes findings. Do not switch roles or launch
another agent unless the user asks. Follow explicit user changes to these
boundaries, and make any requested role switch clear.

## Start or resume

Read `README.md`, relevant supporting docs, `SPEC.md`, the relevant sections
of `MILESTONES.md` including Current work, and any `REVIEW.md`. Check the
actual working tree and Git changes. Load `code-quality`.
Establish the requested review scope from the user and handoff; ask if unclear.
Do not assume a clean working tree or that a previous tick covers later changes.

Use the README for current behavior and `SPEC.md` for the agreed changes.
Reconcile stale Current work notes against the actual files and Git. If an
omission or conflict leaves a requirement unclear, ask the user. If a proposed
fix falls outside the milestone's agreed name, description, or scope, follow
the [milestone change rules](../spec-env/SKILL.md#change-an-established-specification)
before handing it off.

## Review and record findings

1. Check the requested changes and relevant surrounding code against the spec,
   acceptance criteria, required verification, and `code-quality`. Check reported
   verification evidence and run targeted checks needed to assess correctness.
   Compare `README.md` and supporting documentation with the implementation,
   even when the diff contains no documentation changes. Report a missing
   README, gaps in guidance or inaccurate claims about the reviewed work as
   findings for `spec-exec` to fix before review can pass.
2. Mark Reviewed only when the whole milestone passes and required verification
   succeeds. Preserve the definition and tracking row of every milestone that
   has passed review. Review later changes under the milestone that owns them.
   If a new finding calls for a change to previously reviewed work, route it
   through the milestone change rules before handing it to the implementer.
   An explicitly authorized ad hoc change can be reviewed on its own without
   changing a milestone's status.
3. For actionable problems, create or update `REVIEW.md` using
   [assets/REVIEW.template.md](assets/REVIEW.template.md). Give each finding a
   stable ID, its milestone or authorized ad hoc change, location, concrete
   problem and impact, and a verifiable resolution. Keep findings concise and
   grounded in the applicable standards.
4. For repeated findings, replace stale evidence and guidance. Explain briefly
   why the attempted fix was insufficient and what would demonstrate resolution;
   do not append a history of review conversations.
5. Commit review-owned changes in a focused commit. Do not change product code,
   mark implementation Done/Tested, or implement findings under this role.

## Maintain Current work and hand off

Maintain the single Current work block: Milestone, Next action, Blocker, and
Verification. If missing, add only this block from verified project state.
Keep each field short, replace stale values when
meaningful state changes, and update before pausing or handing off. Record the
latest relevant check and result, including unavailable checks. Use links to
findings instead of copying them into the block. Do not add session logs or
tracking columns. Any role may maintain this block within its scope; table
ownership remains separate.

If fixes are needed, name `spec-exec` in Next action and briefly hand off the
findings: “Review found issues in M<n>. Ask spec-exec to fix the findings in
REVIEW.md, then request re-review.” Stop unless the user already requested the implementation
role as well; load `spec-exec` before an authorized switch. Report a missing
dependent skill rather than silently assuming its role.

## Verify fixes and close

On re-review, inspect the actual fixes and relevant verification; a coder's
report alone does not close a finding. Only the reviewer resolves findings,
marks Reviewed, or deletes and commits removal of `REVIEW.md`. Preserve findings
outside the current review scope. Delete the file only when all its findings
are resolved and the associated milestones or ad hoc changes have passed review.

The absence of `REVIEW.md` means no findings file is present; it does not prove
review occurred. The Reviewed table and Git history record completed review
passes, which do not certify later changes.

After a clean milestone review, preserve pending work outside the reviewed
scope. When the entire plan has passed, set Milestone to `Final verification`
and name `spec-review` as the next action. Otherwise record the next required
review or implementation step. Report scope, result and limitations. A request
to review one milestone ends at this handoff.

## Final iteration verification

Perform this separate check when asked to verify the iteration or assigned
by `spec-iterate`. First confirm every planned milestone, including amendments,
is Done, Tested and Reviewed and no findings remain open.

1. Check the combined implementation against the entire agreed `SPEC.md`,
   including interactions between milestones. Verify the README and supporting
   docs describe the final behavior.
2. Run the full applicable project verification suite, including all agreed
   automated and manual checks in `SPEC.md`. Earlier milestone results cannot
   substitute for this run. Check the working tree for changes that would
   make the results unrepresentative of the recorded revision.
3. Record the tested Git revision and overall result in Current work's
   Verification field. Commit the update with the commands, checks and
   outcomes in the commit message. Keep the planning file concise.

Failed, skipped or unavailable required checks block completion. Keep
Milestone at `Final verification` and record the blocker and next action.
For a defect or documentation gap, record the finding in
`REVIEW.md` under Final verification and route it through the milestone
change rules for an agreed amendment. Preserve reviewed milestones. Verify
the fix through the amendment's review, then repeat final verification.

On a pass, set Milestone to `None — complete`. Keep any pending AFK decision
review in Next action. Before relying on an earlier final
pass, compare the verified revision with the current tree and agreed plan.
Repeat the full check after amendments or changes affecting the result,
or if the evidence cannot be established. Recording the result alone does
not invalidate it.
