---
name: kata-iterate
description: 'Coordinate sequential implementation and independent review of selected Kata milestones. Run only on explicit invocation of kata-iterate after planning. Never select automatically for ordinary implementation or review.'
---

# Coordinate a Kata iteration

Explicit invocation authorizes the following sequential sub-agents and
role transitions. Coordinate, handle decisions and report. Delegate project
inspection, all Kata mutations, implementation, review, verification and file
or Git changes. No nested agents or parent substitution.

Use the [workflow](../kata-env/references/workflow.md),
[ownership rules](../kata-env/references/ownership.md) and
[evidence schema](../kata-env/references/metadata.md) throughout.
Use [kata-env](../kata-env/SKILL.md) for agreed planning updates,
[kata-exec](../kata-exec/SKILL.md) for implementation and fixes,
[kata-review](../kata-review/SKILL.md) for independent verification and
[kata-cleanup](../kata-cleanup/SKILL.md) only for requested retirement.

## Preflight and choices

First send a fresh read-only agent to resolve the binding, branch, checkout,
agreed plan, actual code, README, ledger and evidence. Request ordered
milestones, Done / Tested / Reviewed, pending fixes versus re-review,
claims, blockers, relevant commits, past attempts and any final pass.
No edits, claims or review decisions in preflight. Wait for the report.
Refer missing or unagreed planning to `kata-env`. Stop affected work if
planning, required skills or delegation capabilities are missing. Report
the blocker. Use parent settings for inspection, planning updates and
artifact maintenance.

Honor established choices. After preflight ask separately for implementer
model and thinking effort and reviewer model and thinking effort. Use actual
host options and verify both selections are supported. Obtain a supported
choice if necessary. Never silently substitute settings.

Then show progress, pending work and suggested starting role. Ask for
**All** or a specific inclusive range (including a single milestone), and
whether to run in non-interactive mode. Explain the decision ledger and
post-run review. Explicit AFK, silent or non-interactive instructions select
this mode. Wait for required answers. Resolve a range to fixed milestone IDs
in plan order. **All** includes every newly agreed milestone, including
insertions. Skip passed milestones. If earlier work or dependencies block
the range, ask for a changed selection or agreed order before proceeding.
Never silently widen it.

Summarize queue, role settings, mode and next action. Begin without another
approval. Have a worker apply the [working branch rules](../kata-env/SKILL.md#establish-the-workspace)
and acquire or renew the iteration assignment before edits. Only the planner
may initialize a workspace. Recheck after interruptions.
For an already completed selection skip directly to applicable checks.

## One active worker at a time

Dispatch exactly one assignment and await its return. Use one shared checkout.
Start a fresh implementer and separate fresh reviewer per milestone when
needed, with selected settings and no inherited conversation history
(`fork_turns="none"` where available). Prefer reusing this pair for fixes,
re-review and handoff repairs within that milestone only. Keep the reviewer
available for takeover. Retire the pair before changing milestones. On
resumption continue available workers only for their original milestone.

Send each worker:

- Checkout, skill and artifact paths, iteration UID, issue ref, stable
  teammate identity and established claim details.
- One role and action, pointing to agreed scope, acceptance and checks in
  the actual issues. Use the exact authorization for ad hoc work.
- Instructions to load the assigned skill and dependencies, reread current
  artifacts and ledger evidence, check code and Git, keep docs and owned
  state current, and stop at the handoff. Preserve unrelated work.
- Mode and decision ledger path. Return questions to the parent. Record
  supplied AFK decisions before dependent actions.
- Have implementers check affected docs and text before handoff. Reviewers
  verify them together and report any [editorial corrections](../kata-review/SKILL.md#editorial-corrections)
  with both revisions and checks. Include these in the user summary.
- Required return of outcome, revisions, files, checks and results, remaining
  findings, blockers, backlog additions and next action.

Never forward another agent's narrative as the handoff. Route from verified
state per the evidence schema. A worker may neither switch roles on its own
nor start the next milestone. If evidence conflicts, use read-only inspection
first. Return an incomplete handoff to its responsible role. Verify that a
worker has stopped before replacing it. Keep claims current through delegated
assignments. Advance only after Done, Tested and Reviewed for that milestone,
including resolution of all its findings. Reload the plan before dispatch
and before declaring completion.

## Escalation

Count each distinct implementation attempt per milestone, including the
initial implementation, once when review finds issues requiring implementation
fixes. Substantive documentation defects count. Editorial corrections and
advisory suggestions never trigger a fix cycle or count toward takeover.
Repeated inspections, handoff repairs, missing checks, interruptions and
open questions do not count. Keep the counter in the orchestration handoff.
A replacement worker does not reset it.

1. After failure one, return fixes to the implementer and re-review to
   the independent reviewer.
2. After failure two, wait for that review to finish. Reassign **that same
   reviewer** to `kata-exec` with its existing context, teammate, model and
   effort. It may now implement and test only. It cannot change finding
   definitions, resolve them or approve its own work.
3. Assign a fresh independent reviewer using the reviewer settings. If the
   takeover still fails, stop and report remaining work. No further automatic
   takeover or advance. Reset the counter only on a pass.

On interruption retain settings, selection, mode, ledger path, pending
decisions, assigned workers, identities, active role, takeover state, attempt
count, last outcome and wrap-up request. Reconcile through read-only preflight
and recover attempts from claims, verdicts, commits and handoff evidence.
If the count cannot be established or the required takeover agent is gone,
stop for direction. In AFK mode record and report the blocker without prompting.
Never guess, reset or silently replace a required same-agent continuation.

## Decisions and scope

In interactive mode bring questions to the user. Pause milestone work and
delegate agreed planning changes separately. Apply the shared scope rules
even in AFK mode. Ask mid-run when a scope choice requires it. Otherwise
resolve only in-scope execution questions autonomously, using established
constraints and evidence. If still blocked, record and report the blocker.

For AFK runs have a worker initialize `DECISIONS.md` or the designated ledger
before work, even if empty. For each decision made on the user's behalf,
record ID, milestone, ambiguity, action, rationale, tradeoffs, references and
pending user review before acting. Include authorized autonomous backlog
creation and add the resulting issue ref. Routine work needs no entry.
Never use a ledger entry to authorize new scope.

## Finish, verify and report

Report the selected results, remaining work outside the range, checks,
limitations and new backlog items. Once the **entire** plan passes, delegate
[final iteration verification](../kata-review/SKILL.md#final-iteration-verification)
to a fresh reviewer using reviewer settings, even when cleanup was never
requested. Reuse an existing final pass only if still applicable. Preserve
past milestone results on failure. Report the iteration as incomplete.

After the last selected milestone passes, present the full AFK ledger even
if final verification is blocked. Report an empty ledger explicitly.
For a nonempty ledger, request actual user review, record feedback and
reviewed decisions, and track amendment resolution separately. Silence
and code review never count as acceptance. Apply the original selection,
mode and settings to agreed amendments. Repeat final verification after all
amendments pass and present new or changed decisions for review.

Retain planning artifacts unless wrap-up was explicitly requested. For a
standing request, delegate authorized `kata-cleanup` actions when its gates
hold. Honor prior answers and collect remaining optional choices separately.
Preserve artifacts and report missing conditions otherwise. Arrange a
durable handoff and conditional release when pausing.
