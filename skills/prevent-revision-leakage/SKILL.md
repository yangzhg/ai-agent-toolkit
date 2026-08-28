---
name: prevent-revision-leakage
description: Prevent corrections, rejected alternatives, negative constraints, and superseded requirements from leaking into final code, names, comments, documentation, UI copy, or other deliverables. Use when a task contains removals, exclusions, reversals, or iterative feedback and the result should express only the current intended state. Do not use when the user requests history, comparison, migration guidance, or an audit trail.
---

# Prevent Revision Leakage

Treat corrections, exclusions, and rejected alternatives as control information for deriving the current target, not as content that must appear in the deliverable.

## Derive the effective state

Before producing or editing an artifact, internally consolidate the applicable instructions:

- Preserve requirements that remain active.
- Replace superseded requirements with their latest versions.
- Remove rejected alternatives and obsolete assumptions from the working specification.
- Resolve conflicts in favor of the latest instruction at the same authority level.
- Retain historical details only when the user requests a changelog, migration note, compatibility explanation, audit trail, or comparison.

Generate from this consolidated state. Make the result read as though the effective requirements had been supplied from the beginning.

## Keep control information out of the artifact

Do not expose a correction or exclusion merely to demonstrate compliance. Prevent superseded material from resurfacing in:

- titles, labels, filenames, identifiers, types, flags, or configuration keys;
- code comments, docstrings, tests, logs, errors, or commit-style explanations;
- documentation, UI copy, descriptions, captions, or metadata;
- parenthetical qualifications or contrastive wording that exists only because of the conversation history.

Apply this rule semantically rather than as a forbidden-word list. A term may appear when it is genuinely necessary to describe the final domain, behavior, safety condition, compatibility boundary, or requested rationale.

## Clean up edited artifacts

When removing or replacing something, inspect adjacent names, comments, documentation, tests, and abstractions. Remove traces whose only purpose was to describe the superseded state. Preserve material necessary for correctness, public API compatibility, data migration, security, or maintenance.

Do not introduce a boolean, mode, wrapper, branch, alias, or named variant solely to encode an exclusion when the final model no longer needs that distinction.

## Check silently before delivery

Review the artifact without narrating the review:

1. Does any element exist only because an earlier or rejected alternative was mentioned?
2. Does any wording advertise an exclusion instead of naturally describing what remains?
3. Did the revision history create unnecessary structure or terminology?
4. Would a reader who never saw the conversation find every remaining reference natural and useful?

Remove incidental traces. Return only the clean final artifact and any explanation the user requested.

## Preserve necessary history

Do not erase history when history is part of the requested deliverable or required for safe operation. If hiding a change would mislead users, break compatibility, obscure a migration, or remove a necessary warning, retain the minimum clear explanation.
