# agent-skills

Portable [Agent Skills](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)
that establish a disciplined, spec-driven process for building software. They
work across **Claude Code**, **OpenAI Codex**, **Google Antigravity**, **OpenCode**,
**Grok Build**, and **Cursor** — the skill format (`SKILL.md` + YAML frontmatter)
is shared by all of them; only the install location differs.

## The flow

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

## Install

Symlink the skills into each tool's user-level skills directory. A `git pull`
updates skills that are already linked. Rerun the installer to pick up newly
added skills such as `spec-cleanup`, or to refresh a copy-based installation.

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
> `spec-iterate` is manual-only; its instructions require explicit invocation,
> and its Codex metadata disables implicit invocation.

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

## Use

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
  code-quality/               # shared implementation and review standards
    SKILL.md
install.ps1                   # symlink/copy into supported tools (Windows)
install.sh                    # symlink/copy into supported tools (POSIX)
```
