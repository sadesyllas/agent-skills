# Working with a Kata iteration

## Resolve the assignment

Use the project's Git checkout and locally configured Kata CLI. Git records
the implementation. `README.md` and linked docs describe the current revision.
`SPEC.md` defines agreed changes. Kata holds the plan, findings and progress.
Keep one active iteration per checkout. Other branches or worktrees can have
different iterations in the same project.

1. Check the workspace, Git branch, working tree, relevant history and existing
   project binding. Read `SPEC.md`. Use its `iteration_uid` with
   `kata show <uid> --json`. Match `issue.uid`, the `iteration` label,
   bound project and `work.branch`. The project name and short ID help
   people locate the issue. Resolve a rename or mismatch by checking history
   and identity before updating any reference through `kata-env`.
2. Check `flow.spec_commit` against the agreed Git version of `SPEC.md`.
   Check for uncommitted changes and unfinished planning. Reconcile conflicting
   state before dependent writes. A closed iteration normally needs only
   reporting or remaining authorized cleanup.
3. Read the iteration's `children` and inspect the assigned issues, their
   comments, child issues, dependencies and claims. For a complete inventory
   use `kata list --status all --label milestone --limit 0 --json` and match
   `parent.uid` to this iteration. Include closed work. Check truncation and
   follow any remaining pages. Resolve an M number **within this parent**.
4. If the file is absent, inspect Git history, the current branch and
   `kata list --status all --label iteration --limit 0 --json`. Check for an
   interrupted plan, another checkout or a retired specification. Cleanup can
   resume from an unambiguous iteration and its verified archive. For planning
   or recovery use [kata-env](../SKILL.md). Ask when several candidates fit.
   A missing file, unavailable daemon or unknown UID never authorizes a new
   iteration. Preserve local overrides and report inaccessible data.

An explicitly requested project backlog inspection needs only the bound project.

## Use the CLI

Use `--agent` normally and `--json` for structured values. Examples use
placeholders. Adapt arguments, quoting, paths and tooling to the host. Any
available parser or shell is fine if it operates on the intended checkout and
Kata instance. Preserve encoding and line endings. Use `--body-file` or literal
`--body-stdin` for multiline content. Keep temporary files out of commits.
Consult `kata cli search "<task>"` and command help for syntax.

Search with `kata search "<distinctive words>" --agent` before creating.
Reuse an exact match within scope. Inspect look-alikes
before using `--force-new` for genuinely different work. Link related issues
with `--related` and children with `--parent`. Supply a stable
`--idempotency-key` per creation and retry an uncertain request with identical
fields. Check the ledger first even with a key, since creation retries expire
after seven days. Edit existing records for changes. Preserve unrelated work.
Do not delete or purge issues as routine maintenance.

## Ordering and changes

Sort `flow.milestone` by the integer components after M, shorter equal
prefix first. For example, M2, M2.1, M2.1.1, M2.2, M2.10, M3. All are direct
children of the iteration. Preserve IDs and append the next unused integer
by default. Use dotted IDs for agreed insertions. Resolve duplicates or
ambiguous placement before dispatch.

Use `--blocked-by` only when a prerequisite must actually be resolved.
Check its outcome even after closure. A canceled prerequisite may leave work
blocked. Enforce the agreed order, selection, dependencies and any scheduling
holds yourself. `kata ready` helps inspect eligibility. Priority and `kata next`
cannot determine the next assignment. Respect explicit user changes to order.

- Keep fixes needed for an unreviewed milestone's existing criteria in it.
- Preserve reviewed scope and its evidence. Plan later changes as amendments
  in new milestones, even when they touch the same files.
- If new work exceeds the current unreviewed milestone's name, description
  or scope, explain the mismatch. Ask whether to expand it or create another
  milestone. Wait for the user's choice even in AFK mode. Honor prior choices.
- Have `kata-env` update agreed requirements, placement and checks before
  implementation. Reassess completion evidence against any revised criteria.
- Only a specific user instruction permits work outside the plan. Track it
  as a standalone `ad-hoc` issue related to the iteration. Use separate
  commits, checks and review, preserving the existing milestone records.

## TODOs

Use the native `checklist` on a milestone for optional implementation steps.
Each item needs a unique 26-character ULID `id`, `text` and Boolean `done`.
Preserve existing items when updating the array. Checkmarks alone prove
nothing about acceptance. For work needing separate ownership or evidence,
create a `task` child within scope. The implementer verifies and closes it.

For a concrete future improvement, search the backlog first. In interactive
mode ask **before** recording it. In AFK mode record the decision and rationale
in `DECISIONS.md` (or the designated ledger) before creation and add the
resulting reference. Create a standalone `backlog` issue with motivation,
evidence and `--related <origin>`.
Park it with `kata meta set <ref> someday true --json-value --agent`.
Report new items at handoff. They neither authorize work nor block retirement.
Never park required work as a future improvement.
