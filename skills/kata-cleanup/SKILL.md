---
name: kata-cleanup
description: 'Retire a verified Kata iteration, archive SPEC.md, prepare its branch or PR for delivery, or resume delivery and close the iteration. Respect the user’s individual Git, PR and ledger choices.'
---

# Retire and deliver a Kata iteration

Run on an explicit cleanup or wrap-up request. A general request authorizes
archiving and removing the iteration's root `SPEC.md` once ready. Honor a
narrower request. Use the [workflow](../kata-env/references/workflow.md),
[ownership rules](../kata-env/references/ownership.md) and
[evidence schema](../kata-env/references/metadata.md). Keep the binding,
issue history, archived specification and unrelated files.

## Establish readiness

Resolve the iteration UID and actual state before each phase, including on
resumption. Inspect the branch, default branch, Git range, worktrees, staged
and uncommitted changes, remote refs and any PR at its provider. Identify
the requested destination. Claim open work. Never assume a fresh run or
repeat a completed side effect. For a closed iteration restrict activity to
remaining authorized operations.

Require Done, Tested and Reviewed for all planned work including amendments.
Check for unresolved findings and unfinished children. Check that the README
and supporting docs stand alone. Check the AFK ledger and evidence of actual
user review and amendment resolution. Verify a current whole-iteration pass
against the specification and product contents. If missing or stale, keep
planning artifacts and request [final verification](../kata-review/SKILL.md#final-iteration-verification).
Do not infer success from a clean checkout, closed children or a green PR.
For an explicit abandonment establish disposition separately. Never report
abandoned work as verified delivery.

## Collect choices

Ask together about applicable choices in scope, naming actual files, branches,
PR and remote. Honor answers already supplied. Require an explicit decision
per optional action. An unambiguous “yes to all” covers the listed choices.
A partial answer, AFK mode or generic wrap-up supplies no other approval.

- Delete the AFK decision ledger? Establish its origin and actual path.
- Squash the iteration's commits into one? Always ask unless answered or
  explicitly excluded. Obtain separate approval for published history rewrites.
- Finish locally on the working branch, land on a named destination, or
  deliver through a PR? A local landing alone authorizes no publication.
- Push to the named remote branch? Ask alongside landing, including when a
  chosen delivery operation publishes changes.
- Create a PR, update it, mark it ready, post a reply or merge it? Obtain
  approval for each intended action. Use one iteration PR by default.
- Delete the local iteration branch? Separately, delete its remote branch
  if present? Exclude detached HEAD, default and destination branches.

## A. Prepare for delivery

1. [Archive and verify the specification](references/archive.md) **before**
   removal or any operation that could lose its agreed revision. If already
   retired, verify the recorded archive and prior removal instead.
2. Remove only the authorized files. Keep the decision ledger unless its
   removal is approved. Record tracked removals in a focused commit. Confirm
   only intended retirement changes separate the product from the final pass.
3. Record the verified commit, prepared commit and Git tree ID on the iteration
   before rewriting history. Limit an approved squash to the agreed range.
   Check equivalent trees after a rewrite and record the mapping.
4. Apply only approved push and PR actions. Prefer publication after verification,
   decision review and preparation. An explicitly requested early draft may
   precede retirement. Record its URL in `work.pr_url` while the iteration is
   open. Summarize actual changes, verification and limitations in the PR.
   Treat requests for implementation changes as amendments. Restore the
   specification under the original UID through `kata-env` when needed.

If delivery is pending, keep the parent open, record what remains and hand
off. A planning-files-only request ends at the authorized boundary.

## B. Complete delivery

Recheck approval, provider state, CI, branch tips and actual content before
landing, closing or deleting. Investigate changed refs and failed checks.
A closed unmerged PR does not establish delivery. If integration or a conflict
resolution changed the verified result, reassess, route required amendments
and repeat applicable verification before claiming success.

Close the iteration with a substantive summary and evidence matching the
chosen outcome. Cite the verified local commit for explicit local completion,
the resulting destination commit for direct landing, or both `--pr <url>`
and `--commit <merged-sha>` after confirmed merger. Record equivalence or
additional checks after a squash. Never close for a requested delivery that
has yet to succeed.

Verify resulting commits and any required remote update before dependent
deletions. Switch away from the branch and delete only approved refs. If
unlanded work would be discarded, identify it and obtain explicit authority
to lose it. Report archived revision, file and ledger disposition, delivery
evidence, branches and remaining work.
