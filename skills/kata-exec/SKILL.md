---
name: kata-exec
description: 'Implement and test agreed Kata milestones, fix Kata findings or perform explicitly authorized ad hoc work. Own implementation evidence and hand off to kata-review.'
---

# Implement and verify

Read the [workflow](../kata-env/references/workflow.md),
[ownership rules](../kata-env/references/ownership.md),
[evidence schema](../kata-env/references/metadata.md) and
[code-quality](../code-quality/SKILL.md). Start planned implementation only
on explicit invocation of `kata-exec` or assignment from `kata-iterate`.
A delegated step covers exactly one assigned action. Never delegate further.

## Start or resume

Resolve the iteration, inspect the assigned issue, prior claims, task children,
findings, checks, Git changes and documentation. Confirm the working branch,
assignment, dependencies, scope and agreement. Claim the work or verify
the orchestrated assignment. State the next action. Follow the shared scope
rules before changing the plan. Refer missing or disputed requirements to
[kata-env](../kata-env/SKILL.md) via the coordinator when applicable.

Establish the Git base immediately before the first implementation change.
Keep this same base for fixes and takeover. Recover it from Git and previous
evidence on resumption. Record it in a durable milestone comment before the
first edit if it could otherwise be lost. Report uncertainty rather than
guessing a range. In AFK mode return questions to the coordinator and record
its supplied decisions before acting.

## Implement and submit

1. Invalidate affected pending evidence. Implement the assigned change,
   including meaningful tests. Use optional checklists or `task` children
   as useful. Follow the [TODO rules](../kata-env/references/workflow.md#todos)
   for out-of-scope discoveries.
2. Keep `README.md` and supporting docs accurate for this revision, including
   setup, usage, behavior, limitations and architecture. Create the README
   if missing. Include documentation with the relevant implementation,
   including fixes and ad hoc work. Before claiming completion,
   [check affected docs, examples, help and messages](../code-quality/SKILL.md#check-documentation-and-user-facing-text)
   against the implementation.
3. Make focused, buildable commits. Reference the milestone and any finding
   IDs. Stage only relevant files and exclude secrets. Keep ad hoc commits
   separate. Verify and close completed task children with evidence.
4. When scope, criteria, required tasks and docs are satisfied, set
   `flow.done_commit`. Run the required checks and ensure the tested tree
   represents that commit. Set `flow.tested_commit` only after success.
   If a check fails, is skipped or cannot run, report the blocker and leave
   the issue open without claiming a pass.
5. Submit a [completion claim](assets/CLAIM.template.md) as the actual worker
   with `kata --teammate <worker> comment <ref> --body-file <path> --idempotency-key <attempt-key> --json`.
   Use a new key per distinct submission. Verify the comment and store its
   `comment.uid` in `flow.claim`. Update the handoff and report the revision,
   checks, limitations, backlog additions and review needed. Keep the issue open.

## Fix findings

Read the reviewer's findings directly. Check that fixes belong to the assigned
unreviewed work. Claim assigned findings, fix the affected code, tests or
documentation and recheck related text. Set each `flow.fix_commit` to the
submitted fix and rerun required verification.
Reference finding IDs in the new completion claim. Hand the whole milestone
back for re-review. Never change finding definitions, resolve findings,
confirm your own claims or approve the milestone while implementing.
These limits apply to a reviewer acting as takeover implementer too.

## Stop or continue

Normally stop after one tested milestone and invite independent review.
Only continue implementation when explicitly requested, in agreed order
after Done and Tested, respecting real blockers. For **All**, reload the plan
before choosing the next milestone and before stopping. Include newly agreed
work. For a specific selection preserve the initial membership. Review may
lag during continued implementation.

If a standalone request also includes review, arrange a fresh independent
[kata-review](../kata-review/SKILL.md) assignment when authorized and supported.
Otherwise hand off to an independent session. Only an explicit instruction
to review your own work permits a role switch under the self-review procedure.
Orchestrated workers always return at the assigned handoff. Release claims
on deliberate pauses and standalone handoffs per the ownership rules.
