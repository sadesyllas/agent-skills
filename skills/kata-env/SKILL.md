---
name: kata-env
description: 'Plan or amend a Kata iteration, initialize its workspace, inspect future work or recover its specification. Establish SPEC.md and ordered Kata milestones with the user. Stop before implementation unless explicitly authorized.'
---

# Plan a Kata iteration

Own the agreed specification and milestone definitions. Read the shared
[workflow](references/workflow.md), [ownership rules](references/ownership.md)
and [evidence schema](references/metadata.md). Use
[code-quality](../code-quality/SKILL.md) for shared engineering standards.
Keep planning, execution and review separate. A request to inspect the backlog
alone needs no initialization, Git changes or issue creation.

## Establish the workspace

Only this skill may initialize a Kata workspace. Check `kata version`.
Before repository edits, inspect Git state and identify the default branch
from Git metadata, falling back to conventional main, master or trunk names.
Initialize Git if needed. On the default or initial branch create and switch
to a task branch unless explicitly asked to stay. Resolve ambiguous or
detached checkouts first. Preserve existing work.

Check the selected daemon and existing binding with `kata daemon locate --json`,
the workspace files and `kata list --limit 1 --json`. A project lookup can
succeed via a Git alias even without a binding file. Verify the actual project
before initializing. Reuse an existing valid binding. For a new workspace run
`kata init --agent` at its root, supplying `--project <name>` for an existing
alias or an agreed name when needed. Never initialize over evidence of a
lost database, an unavailable project or a conflicting binding.

Whenever present, remove only this generated header from `.kata.toml`,
including after any initialization that restores it:

```toml
# This repository tracks its work in kata.
# Coding agents: read `kata quickstart --format contract` before changing code here.
```

Preserve other comments, settings, encoding and line endings. Verify the
header is absent, the binding resolves and Git ignores `.kata.local.toml`.
Never commit local overrides. Commit actual binding and ignore changes
separately. Do not install or upgrade Kata, generate agent guidance, install
hooks, replace or reassign a binding, or administer the daemon.

## Establish requirements

1. Resolve existing work first using the shared workflow. For an interrupted
   plan, reconcile the branch, Git history, specification, parent and existing
   children. For authorized amendments after cleanup, use
   [archive recovery](../kata-cleanup/references/archive.md) under the original
   UID. Do not start a replacement iteration.
2. Read the request, README, supporting docs and relevant code. Check the
   baseline against Git. Inspect `kata list --label backlog --limit 0 --json`
   and present relevant candidates. Obtain agreement before including any.
3. Draft from [the specification template](assets/SPEC.template.md).
   Discuss missing behavior, possible omissions, constraints, significant
   decisions, scope and exclusions. Agree on the complete verification suite
   and pass criteria, including interactions between milestones. Never invent
   requirements or infer approval from silence. Reuse previous answers and
   leave unresolved matters visible. Continue only independent planning.
4. Present the draft and resolve questions. Once agreed, reuse or create the
   `iteration` parent. Search first and check branch associations even after
   a lost response. Use a stable key for this planning attempt, such as a
   project, branch and starting revision plus agreed objective. Record a
   concise objective and the specification path in its body.
   For a new parent use `kata create` with the title `Iteration — <objective>`,
   agreed body, `--label iteration --meta work.branch=<branch> --idempotency-key <key> --json`.
   Reuse the returned `issue.uid` and `issue.short_id`.
5. Claim the parent or verify the orchestrated claim. Fill in the project
   name, short ID and full iteration UID in `SPEC.md`. Commit the agreed
   specification separately and set the
   parent's `flow.spec_commit` to that full commit. Verify the binding both
   ways. On a retry reuse an existing matching commit.

## Plan and amend milestones

Derive small, ordered milestones. Agree on scope, observable acceptance
criteria and required checks using the [milestone body](assets/MILESTONE.template.md).
Check parent UID and milestone number before creating each child. For example:

```text
kata create "M2.1 — <title>" --label milestone --parent <iteration-uid> --meta flow.milestone=M2.1 --idempotency-key <iteration-uid>-milestone-m2.1 --body-file <body-path> --json
kata meta set <child> verify.required true --json-value --agent
```

Apply actual blockers separately from numerical order. For an agreed backlog
promotion, reuse the issue where practical, update parent, classification,
body and metadata, and clear `someday`. Otherwise link the existing item
and record how its scope is covered. Avoid duplicate work.

Apply the [scope rules](references/workflow.md#ordering-and-changes) for
amendments. Commit revised requirements and update `flow.spec_commit` when
they change. Update affected unreviewed issue bodies before dispatch. Have
the implementer reassess evidence. Preserve previous passes. For explicitly
authorized ad hoc work establish the separate related issue and checks.

Verify the full plan against the specification, including ordering, parentage
and confirmation settings. Summarize milestones, remaining questions and the
next action. Hand off and release paused claims. Wait for explicit invocation
of [kata-exec](../kata-exec/SKILL.md) or [kata-iterate](../kata-iterate/SKILL.md)
by name before implementation. An invocation supplied in advance counts.
Generic approval or “continue” keeps the agent in planning.
