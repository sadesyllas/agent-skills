# agent-skills

Portable [Agent Skills](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)
that establish a disciplined, spec-driven process for building software. They
work across **Claude Code**, **OpenAI Codex**, **Google Antigravity**, **OpenCode**,
**Grok Build**, and **Cursor** — the skill format (`SKILL.md` + YAML frontmatter)
is shared by all of them; only the install location differs.

Choose a workflow by invoking its skills. Both use Git, keep the README
current and apply [code-quality](skills/code-quality/SKILL.md). Each family
has its own planning, implementation, review, orchestration and cleanup rules.

| Workflow | Start with | Plan and progress | Guided run |
|---|---|---|---|
| [Markdown](#markdown-workflow) | `spec-env` | `SPEC.md`, `MILESTONES.md` and `REVIEW.md` | `spec-iterate` |
| [Kata](#kata-workflow) | `kata-env` | `SPEC.md` plus issues, findings and verification in Kata | `kata-iterate` |

See [Install](#install) for both families. The user chooses which to use for
an iteration. Neither family selects or migrates the other.

## Documentation and text review

Both workflows use the same [text review rules](skills/code-quality/SKILL.md#check-documentation-and-user-facing-text).
Before handoff, the implementer checks the affected docs, examples, help and
user-facing messages against the implementation. The reviewer checks them
together and reports related problems in one pass.

| Kind | Example | Outcome |
|---|---|---|
| Editorial | A misspelled word in explanatory prose | The reviewer may correct it in a separate commit and pass the review after checking the result. |
| Advisory | A preference for shorter sentences | The reviewer may suggest it without blocking review. |
| Substantive | A misspelled command flag, wrong default or missing required instruction | The implementer fixes the finding and the reviewer verifies it. |

Only substantive text problems count toward escalation. Editorial changes
must preserve meaning and behavior. Reviewers report the changes, commit and
checks. In Kata, the reviewer confirms the implementer's original claim and
cites both revisions at closure. Final verification leaves reviewed work intact.

## Markdown workflow

```text
spec-env → spec-exec → spec-review → spec-cleanup (when requested)
              ↑           │
              └── fixes ──┘
```

| Skill | Responsibility |
|-------|----------------|
| `spec-env` | Establish agreed requirements and ordered milestones; ask about missing requirements. |
| `spec-exec` | Implement, test, and fix findings; maintain Done and Tested. |
| `spec-review` | Review milestones, verify fixes and run final iteration verification. Own REVIEW.md and Reviewed. |
| `spec-iterate` | Manually orchestrate sequential implementer and reviewer sub-agents across selected milestones. |
| `spec-cleanup` | Remove iteration planning files and ask how to handle the AFK decision ledger, commits, and branches. |
| `code-quality` | Shared coding standards, including mandatory DRY for production logic. |

Planning stops until the user explicitly invokes `spec-exec` or `spec-iterate`
by name for implementation. The user can include that invocation in the planning
request. After implementation, the agent says the milestone is
ready for review. Asking for a review invokes `spec-review`; the implementer does
not silently become the reviewer. No additional agents are launched unless asked.
Explicitly invoking `spec-iterate` requests that orchestration: after planning,
it delegates each implementation and review step for one milestone at a time.

Each project's `README.md` is the lasting source of truth for how the project
works at the current revision, with links to supporting documentation.
`SPEC.md` defines the agreed changes for this iteration. Git records the
implementation and its history.

Planning starts from the README and checks it against the code. The implementer
keeps affected documentation current as part of Done. The reviewer checks it
against the implementation before marking Reviewed. Both cleanup paths check
that readers can understand and use the result without the planning files.

`MILESTONES.md` holds the plan, the Done/Tested/Reviewed table,
and one short **Current work** block: Milestone, Next action, Blocker, Verification.
Each role replaces stale values at meaningful changes and handoffs. New sessions
check the block against the spec and actual code before resuming. `REVIEW.md`
contains findings while review is open; its absence alone does not prove review
occurred.

Milestone reviewers inspect the implementer's evidence and run targeted checks.
Once the whole plan passes review, `spec-iterate` assigns a fresh reviewer to
check the combined implementation against the full specification and README,
then run the complete verification suite agreed in `SPEC.md`. In a manual
workflow, ask `spec-review` to verify the iteration after the last milestone.
Finishing a range with other milestones outstanding leaves this check pending.

The reviewer records the verified revision and result in Current work and
the detailed checks in the Git commit message. A failed or unavailable check
keeps the iteration open. Both cleanup paths require a current final pass.
After an amendment passes review, repeat final verification.

Work within a milestone includes the fixes needed to meet its agreed criteria.
For a newly discussed change, a milestone that has passed review keeps its scope
and status. Later changes to that work get a new milestone. If the current
milestone has yet to pass review and a change falls outside its agreed name,
description, or scope, the agent explains the mismatch and asks whether to
create a new milestone or expand the current one. It waits for your choice
before listing the change as current work or starting it. You can explicitly
request an ad hoc change outside the milestone plan. That exception applies
only to the change you named.

There is **no `AGENTS.md`** — shared workflow rules live in the skills. Agents
read relevant instructions and project state when starting or resuming, and
report actions and results without reciting the rules. Git retains history;
project documents describe the current state.

## Kata workflow

Install [Kata](https://github.com/kenn-io/kata) and Git on each machine
where you use this workflow. The CLI examples and evidence procedures target
Kata 0.27.0. Use a local Kata database on each machine. The skills work
with the tools available on macOS and Windows, including WSL when it reaches
the intended checkout and daemon. They require no particular shell or JSON
parser. Database administration, backups and restoration remain separate.

| Skill | Responsibility |
|---|---|
| [kata-env](skills/kata-env/SKILL.md) | Bind the workspace, inspect backlog, agree on requirements, plan or amend milestones and recover the specification. |
| [kata-exec](skills/kata-exec/SKILL.md) | Implement, document, test, fix findings and submit revision-specific completion claims. |
| [kata-review](skills/kata-review/SKILL.md) | Independently assess claims, manage findings, close milestones and verify the combined iteration. |
| [kata-iterate](skills/kata-iterate/SKILL.md) | On explicit invocation, coordinate sequential workers through an agreed selection. |
| [kata-cleanup](skills/kata-cleanup/SKILL.md) | Archive the specification, retire planning files and finish authorized delivery. |

### Start and resume

1. Ask “Use kata-env to plan OAuth support.” The planner checks your current
   documentation and code, proposes relevant backlog items and discusses
   requirements and final checks. It initializes the workspace only if needed,
   keeps the project binding in `.kata.toml`, removes Kata's generated guidance
   header and keeps `.kata.local.toml` ignored. No guidance files or hooks
   are installed.
2. Agree on `SPEC.md` and the ordered milestone issues. The specification
   identifies the project and parent iteration by short ID and permanent UID.
   The parent records the branch and agreed Git revision. Other worktrees
   can have their own iterations. Keep the local Kata data available to resume.
3. Explicitly request `kata-exec` or `kata-iterate` for implementation.
   You can include this request during planning. For example, “Use kata-iterate
   for M2 through M4 in AFK mode.” On resumption the agent reconciles the
   issues, current checkout and Git evidence before proceeding.

### Execution and review

For manual execution, ask “Use kata-exec to implement M2.” The implementer
updates affected documentation as part of Done and records the tested
revision and checks. Ask “Use kata-review to review M2.” A separate reviewer
checks the entire milestone and runs targeted verification. Ask `kata-exec`
to fix any findings, then request re-review. Reviewers verify fixes and close
findings. Continued implementation may advance after Done and Tested when
explicitly requested.

Kata requires independent confirmation for normal milestone closure. A
combined implementation and review request still calls for a separate
reviewer. An explicit request to review one's own work allows a documented,
scope-limited exception labeled `self-reviewed`. The worker keeps its
identity and restores the confirmation requirement after closure.

For orchestrated execution, `kata-iterate` starts with read-only preflight.
Choose implementer and reviewer models and thinking efforts, **All** or a
fixed inclusive range, and interactive or AFK mode. The host must support
independent workers and the selected settings. Each milestone gets a fresh
pair, one active at a time, through implementation, fixes and review. After
two failed attempts the reviewer takes over implementation and a fresh
reviewer checks the result. A further failure stops the run.

Milestones follow numeric component order, such as M2, M2.1, M2.2, M2.10,
M3. **All** incorporates agreed insertions. A fixed range keeps the original
membership. Preserve reviewed milestones and plan later changes as amendments.
Expanding an unreviewed milestone requires your decision even in AFK mode.
Only explicitly requested ad hoc changes run outside the plan.

Use checklists for small steps and task children for separately tracked work.
Future ideas become parked backlog issues after your permission in interactive
mode. AFK agents may record them autonomously in Kata and log the decision in
`DECISIONS.md`. Backlog items confer no implementation authority. Review the
AFK ledger after the selected work passes and agree on any amendments.

### Verification and delivery

When the whole plan passes, `kata-iterate` assigns a fresh reviewer to check
the combined result against the specification and docs and run the complete
suite. For manual work ask “Use kata-review for final iteration verification.”
The iteration issue holds the evidence. Repeat after amendments or material
changes. Completing a partial selection leaves final verification pending.

Ask “Use kata-cleanup to wrap up this iteration.” After final verification and
decision review, cleanup [archives and verifies the agreed specification](skills/kata-cleanup/references/archive.md)
in Kata before removing `SPEC.md`. The ledger is retained by default. Choose
local completion, direct landing or an optional iteration PR. Squash, landing,
push, PR operations, published rewrites and branch deletions require explicit
authorization. A draft can be requested earlier. The iteration stays open
while its PR is unmerged. For requested changes after retirement, `kata-env`
can restore the archived specification under the original UID. Resume
`kata-cleanup` to verify delivery and close the iteration.

The [workflow](skills/kata-env/references/workflow.md),
[metadata](skills/kata-env/references/metadata.md) and
[ownership](skills/kata-env/references/ownership.md) references describe
issue structure, progress, claims and handoffs. Git alone cannot recover the
local ledger. Keep [Kata backups](https://github.com/kenn-io/kata/blob/v0.27.0/docs/operations/backup-restore.md)
including the archived specifications.

## Install

Symlink the skills into each tool's user-level skills directory. A `git pull`
updates skills that are already linked. Rerun the installer to pick up newly
added skills such as `kata-*`, or to refresh a copy-based installation.

```powershell
# Windows / PowerShell
pwsh ./install.ps1            # symlink (recommended)
pwsh ./install.ps1 -Copy      # copy instead, if symlinks are unavailable
```

```bash
# macOS / Linux / WSL
./install.sh                  # symlink (recommended)
./install.sh --copy           # copy instead
```

> After installing for Grok Build or Cursor, the skills become available as
> slash commands (e.g. `/spec-env`) and for automatic invocation when the
> description matches the task. Grok and Cursor both discover skills in the
> documented native paths plus compatibility locations.
> Both `spec-iterate` and `kata-iterate` require explicit invocation.
> Their Codex metadata disables implicit invocation.

> **Windows symlinks** require Developer Mode (Settings → System → For
> developers) or an elevated shell. If linking fails, re-run with `-Copy`.

### Where they land (global install)

| Tool                       | User-level skills directory          |
|----------------------------|--------------------------------------|
| Claude Code                | `~/.claude/skills/`                  |
| OpenAI Codex               | `~/.codex/skills/`                   |
| Antigravity IDE / 2.0      | `~/.gemini/config/skills/`           |
| Antigravity CLI (global)   | `~/.gemini/antigravity-cli/skills/`  |
| Antigravity (shared)       | `~/.gemini/skills/`                  |
| Grok Build                 | `~/.grok/skills/`                    |
| Cursor                     | `~/.cursor/skills/`                  |
| Cursor / shared agents     | `~/.agents/skills/`                  |
| OpenCode                   | `~/.config/opencode/skills/`         |

> **Antigravity caveat.** The IDE and the CLI currently read *different* global
> skill directories and the layout is still being standardized (see
> [gemini-cli#17495](https://github.com/google-gemini/gemini-cli/issues/17495)),
> so the installer writes to all known Antigravity candidates. If a future
> Antigravity build settles on one path, prune the list. **Plugins are not
> required** — Antigravity loads a standalone `SKILL.md` from any recognized
> skills directory; plugins are only an optional way to *bundle/distribute*
> skills, rules, MCP servers, and hooks.

### Per-project install (most reliable)

For a single project, install into its `.agents/skills/` (shared, Codex,
Antigravity), `.grok/skills/` (Grok Build), `.cursor/skills/` (Cursor),
`.opencode/skills/` (OpenCode), and `.claude/skills/` (Claude Code):

```powershell
pwsh ./install.ps1 -Project C:\path\to\repo
```
```bash
./install.sh --project /path/to/repo
```

## Using the Markdown skills

- Starting a project: invoke **`spec-env`** (e.g. ask the agent to "set
  up the spec and milestones"). Agree on `SPEC.md`, then derive `MILESTONES.md`.
  Missing planning files alone do not require this workflow for routine fixes.
- Building: invoke **`spec-exec`** (for example, "Use spec-exec to implement
  the next milestone"). It implements and tests one milestone, then hands off to
  review — unless you tell it to continue implementation across several.
- Reviewing: invoke **`spec-review`** or ask to "review the milestones".
  Findings go to `REVIEW.md`; fixes return to `spec-exec`. Ask for re-review
  when fixes are ready. Only the reviewer verifies closure and removes the file
  after all its findings are resolved and affected milestones pass review.
- Changing roles: explicitly request a combined workflow if desired, such as
  "Use spec-exec to implement M1, then review it". Otherwise each role stops at its handoff.
- Iterating: explicitly invoke **`spec-iterate`** after `spec-env` has established
  the planning artifacts. It checks current progress through a read-only agent,
  asks separately for implementer and reviewer models and thinking efforts, then
  asks for **All** remaining milestones or a specific inclusive range and whether
  to run in **non-interactive mode**. If you choose **All** when the plan has
  M1–M5, an agreed M6 added to the same iteration is picked up automatically
  in plan order. If you choose **M1–M5**, M6 needs a separate request.
  Explicit **non-interactive**, **silent**, or **afk** instructions select
  that mode without another question. It uses
  one sub-agent executing at a time and completes implementation and review of
  each milestone before advancing. Each milestone uses a fresh implementer and
  separate reviewer, reused within that milestone's implementation, review, and
  fix cycles; each assignment checks the current project artifacts and code.
  Workers are never reused across milestones. If the initial implementation and
  first fix both fail review, the latest reviewer continues with `spec-exec` to
  fix the milestone, and a fresh reviewer verifies the result. This requires a
  host with sub-agent model/effort selection. In non-interactive mode, it makes
  execution decisions within agreed milestone scope, records them in `DECISIONS.md`,
  and presents them for user review after the last selected milestone passes.
  Adding new scope to an unreviewed milestone still requires your choice during the run.
  That review can lead to agreed amendment milestones. Initial specification
  and milestone planning still require the usual discussion and agreement.
  When explicitly asked to wrap up, it removes `SPEC.md` and `MILESTONES.md` only
  after all planned work and review pass, `REVIEW.md` is absent, and any
  non-interactive decisions and requested amendments have been reviewed and
  resolved. The decision ledger is retained unless its removal is also requested.
- To clean up an iteration, ask for **`spec-cleanup`**. It removes `SPEC.md`
  and `MILESTONES.md` by default. It asks separately whether to delete an
  existing AFK decision ledger, squash the iteration, land it on the default
  branch, push the result to the named remote branch, and delete the local
  and remote iteration branches. Each optional action needs your explicit
  approval. You can give those choices up front or narrow the request, for
  example, “Use spec-cleanup for the planning files only.”

## Repository layout

```
skills/
  spec-env/                   # requirements and milestone planning
    SKILL.md
    assets/
      SPEC.template.md
      MILESTONES.template.md
  spec-exec/                  # implementation, tests, and fixes
    SKILL.md
  spec-review/                # review and verification of fixes
    SKILL.md
    assets/
      REVIEW.template.md
  spec-iterate/               # manual orchestration of sequential sub-agents
    SKILL.md
    agents/
      openai.yaml             # disables implicit invocation in Codex
  spec-cleanup/               # planning file and branch cleanup
    SKILL.md
  kata-env/                   # Kata planning and shared Kata conventions
    SKILL.md
    assets/                   # SPEC and milestone templates
    references/               # workflow, metadata and ownership
  kata-exec/                  # implementation and testing
    SKILL.md
    assets/CLAIM.template.md
  kata-review/                # findings, confirmation and final verification
    SKILL.md
    assets/                   # finding and self-review templates
  kata-iterate/               # sequential orchestration
    SKILL.md
    agents/openai.yaml        # explicit invocation only
  kata-cleanup/               # verified retirement and delivery
    SKILL.md
    references/archive.md
  code-quality/               # shared implementation and review standards
    SKILL.md
install.ps1                   # symlink/copy into supported tools (Windows)
install.sh                    # symlink/copy into supported tools (POSIX)
```
