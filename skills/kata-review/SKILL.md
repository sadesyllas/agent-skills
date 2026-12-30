---
name: kata-review
description: 'Independently review Kata milestones or ad hoc work, verify fixes, resolve findings and run final iteration verification. May correct editorial issues during independent review. Use self-review only by explicit user instruction.'
---

# Review a Kata assignment

Read the [workflow](../kata-env/references/workflow.md),
[ownership rules](../kata-env/references/ownership.md),
[evidence schema](../kata-env/references/metadata.md) and
[code-quality](../code-quality/SKILL.md). Resolve the iteration, working tree,
assignment and evidence before acting. Claim the work or verify the delegated
assignment. Keep the requested scope. Leave implementation, fixes and
Done/Tested evidence to `kata-exec`. The only permitted product edits are
[editorial corrections](#editorial-corrections).

## Establish independence

Use a genuinely separate reviewer who did not implement the assigned changes.
A standalone request for review in the implementer's session calls for a fresh
reviewer with no inherited conversation. Delegate when authorized and supported,
or request an independent review session if unavailable. Supply the checkout,
issue references and role instructions. Changing a teammate name never creates
independence. A worker already assigned by the coordinator never delegates.
See [explicit self-review](#explicit-self-review) for the narrow exception.

## Review and re-review

1. Read the specification, milestone, README, supporting docs, current claim,
   previous findings and actual Git changes. Check the original base through
   the submitted revision and relevant later changes. Resolve `flow.claim` to
   the current comment handle. Check author, teammate, scope, revision and
   required test evidence. Return incomplete submissions for repair.
2. Assess the **whole assigned milestone**, including relevant surrounding
   code and interactions. Independently run targeted checks as needed.
   Apply the [documentation and text checks](../code-quality/SKILL.md#check-documentation-and-user-facing-text)
   even when docs are unchanged. Collect all related substantive issues in
   one pass. Keep past reviews intact. Missing checks or ambiguous
   requirements are blockers. Record what remains without
   declaring failure of an implementation attempt on that basis alone.
3. For actionable problems create or update [finding issues](assets/FINDING.template.md)
   under the assigned issue. Use `finding` and one of `blocker`, `major` or
   `minor` as labels. Preserve IDs and unrelated findings. Explain why a
   repeated fix failed and what would demonstrate resolution. Never change
   `flow.fix_commit`. Route additional scope or previously reviewed work
   through the shared amendment rules.
4. Verify each submitted fix against the affected files and checks. Close
   only verified findings with evidence. If actionable problems remain, use
   `kata --teammate <worker> comment <ref> --refute <claim-handle> --body-file <path>`
   with concrete evidence and finding refs. Leave the milestone open and hand
   it to [kata-exec](../kata-exec/SKILL.md). Reuse a recorded verdict on
   retry. Require a new claim after fixes.
5. On a pass verify all children and outstanding objections are resolved.
   Handle any [editorial corrections](#editorial-corrections) before confirming
   the current claim with `--confirm` in place of `--refute`.
   Use at least 40 characters of evidence for either verdict, including the
   revision and checks. Check the confirmation actually counted and recheck
   the claim, scope and working tree before closing. If the current claim
   is contested, investigate.
   Cite the **claim** in the close, for example:

```text
kata --teammate <worker> close <ref> --done --confirmed <claim-handle> --commit <revision> --message "<scope and verification>" --agent
```

Report outcome, revisions, checks, finding IDs, limitations and next action.
Review of one milestone ends here. When the last planned milestone passes,
identify final verification as pending. Do not start implementation.

## Editorial corrections

After independently verifying an otherwise passing milestone or authorized
ad hoc claim, you may correct in-scope editorial issues under the shared text
rules. Make a separate commit and verify the corrected tree. Preserve the
implementer's claim and all `flow.*` values. Record both revisions, the edits
and checks in the verdict and report. Confirm only the current implementer
claim. Cite both commits at close with
`--commit <submitted-sha> --commit <editorial-sha>`.
Check the [revision evidence](../kata-env/references/metadata.md#editorial-corrections)
before closing or resuming an interrupted review.

Editorial corrections and advisory suggestions alone never require a finding,
refutation, new claim or re-review. In explicit self-review or final verification,
report them as optional suggestions without editing. Preserve reviewed work.

## Explicit self-review

Only the user's explicit direction to review one's own specified work permits
this route. Ordinary combined requests, takeover and AFK mode do not. Keep
the original teammate identity and switch to the reviewer role. First record
[the authorization](assets/SELF-REVIEW.template.md) in a milestone comment.
Leave `verify.required` enabled while following the normal checks and finding
rules. Record the self-review verdict as an ordinary comment. Never simulate
a second worker or submit an independent confirmation of your own work.

For a failed self-review, leave the issue open. Return to implementation only
with authorization. A new revision needs fresh permission unless the user
expressly covered that fix cycle. A milestone exception never extends to final
verification or to the independent review after takeover.

For a pass, recheck authorization, current submission, actor, evidence,
children, branch and any delivery conditions. Prepare the complete close
before the short exception window. Use the same teammate throughout.

1. Record the passing verdict and reference the authorization. Add
   `self-reviewed`. Read `revision` and the true Boolean from
   `kata meta get <ref> verify.required --json`.
2. Run `kata --teammate <worker> meta set <ref> verify.required false --json-value --if-match <revision> --json`.
   Immediately issue `kata --teammate <worker> close <ref> --done --if-match <new-revision> --commit <sha> --message "<explicit self-review, authorization reference and evidence>"`
   using the returned `issue.revision`. Omit `--confirmed`.
3. **Always restore the Boolean to true**, even after closure, conflict or
   timeout. Read current state and use a guarded `meta set` with the current
   revision, for example
   `kata --teammate <worker> meta set <ref> verify.required true --json-value --if-match <current-revision> --agent`.
   Verify the value, status, label and actual closure evidence.
   On interruption repair this first at the next authorized opportunity.
   Until verified, report an incomplete exception. Escalate unresolved
   conflicts. Remove a premature label on an open failed attempt. On reopening,
   preserve history, clear the old label and require fresh review.

The operations are separate. A disabled flag never grants permission. Never
relax it in response to an ordinary failed close.

## Final iteration verification

Run separately when requested or dispatched after the entire plan passes.
Use a fresh independent reviewer. Reconcile all current milestones, including
amendments, verification evidence and findings against Git. A partial range
with outstanding work cannot qualify.

Check the combined implementation against the entire agreed specification,
including cross-milestone behavior, README and supporting docs. Run the full
applicable project suite, including agreed automated and manual checks.
Ensure the working tree represents the tested revision. Record a durable
iteration comment with the implementation and specification commits, scope,
checks, results, limitations, reviewer and verdict. Leave delivery and
iteration closure to [kata-cleanup](../kata-cleanup/SKILL.md).

Missing, failed, skipped or unavailable required checks block completion.
Record blockers and next action. For an integration defect or substantive
documentation gap create a `finding` on the iteration, obtain an agreed
amendment and link it to the finding.
Verify resolution through amendment review. Preserve past passes and repeat
final verification after amendments, material changes or uncertain evidence.
