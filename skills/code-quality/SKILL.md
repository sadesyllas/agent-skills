---
name: code-quality
description: 'Shared standards for implementation and review. Enforce DRY, document contracts, check documentation and user-facing text, and follow language and project conventions. Applies independently of the planning and milestone workflow.'
---

# code-quality — shared engineering standards

These standards apply during implementation and review. They do not assign a
workflow role. Follow explicit user requirements and project-specific conventions.

## Enforce DRY

DRY is a requirement, not an optional preference. Each production business rule
and repeated non-trivial behavior must have one maintained implementation.
Before adding logic, look for an existing implementation to reuse or extend.
Consolidate duplicated logic, query behavior, and change-sensitive boilerplate;
do not leave copies that must be kept in sync.

Share actual behavior, not merely similar-looking syntax. Do not couple unrelated
concepts or introduce speculative abstractions to eliminate incidental repetition.
Simple test setup and assertions may repeat when sharing would hide test intent;
tests must still reuse maintained test helpers where useful and must not copy
production algorithms to calculate their expected results. Generated code is
maintained through its generator, not manual deduplication.

## Document useful contracts

Document public API contracts and non-obvious behavior: inputs, results, failures,
side effects, and constraints as relevant. Explain complex flows and decisions
where a reader needs context. Avoid comments that merely repeat a declaration.
Use the project's documentation conventions; stricter requirements for every
type or member belong in the project specification.

## Check documentation and user-facing text

Before handing off implementation or fixes, compare affected README sections,
supporting docs, examples, help text and user-facing messages with actual
behavior. Check related occurrences, including unchanged ones. During review,
cover the same material in one pass and group related problems by cause so
the implementer can address them together.

Classify text by its effect. A typo in prose can be editorial. The same
typo in a command flag can break the example.

- **Editorial** covers typos, grammar, punctuation and formatting in prose
  that preserve meaning, facts, requirements, contracts and behavior.
- **Advisory** covers style preferences and optional clarifications. Offer
  these as suggestions only. Leave accurate wording alone.
- **Substantive** covers misleading guidance, missing instructions needed to
  use the feature, incorrect commands or defaults, and unmet criteria such as
  required wording. Report these as findings for implementation and re-review.
  Resolve uncertainty about correctness before passing review.

Editorial and advisory items never block review or become formal findings.
Where the review role expressly allows it, the reviewer may correct in-scope
editorial issues in a separate commit. Limit edits to human-readable prose.
Exclude executable or machine-consumed text, command syntax, link targets,
tests and planning records. Inspect the diff, rerun affected checks and
report the correction, commit and results. Leave any remaining editorial
items as optional suggestions. Required checks still apply.

## Follow language and project conventions

Keep code idiomatic, readable, and focused. Use file organization appropriate to
the language and surrounding project. For C#, default to one top-level type per
file with a matching name; nested types, partial types, generated files, and
entry-point statements are exceptions. Do not impose this layout on all languages.

Apply these standards while working and check them before handoff. Refer to this
skill from other skills instead of copying or repeatedly announcing its rules.
