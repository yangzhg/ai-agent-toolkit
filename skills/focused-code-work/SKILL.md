---
name: focused-code-work
description: Diagnose, implement, refactor, or review a bounded code task using current evidence, repository conventions, compatibility checks, and risk-based verification. Use for a concrete feature, bug, maintenance task, PR, or diff; exclude whole-repository exploration and broad audits.
---

# Focused Code Work

Resolve the requested code task with evidence-backed conclusions and, when changes are requested, a coherent patch. Keep each changed hunk connected to the requested result, necessary support, or validation of a material risk.

## Scope and evidence

Respect the user's operating mode: investigation, review, design, implementation, or publication. Continue work already authorized; ask only about unresolved choices that materially change behavior, compatibility, architecture, or scope.

Inspect the relevant instructions, implementation, callers, and existing tests. Verify the branch, worktree, build configuration, and generated artifacts when they affect the conclusion. Recheck evidence after changes that invalidate it.

For a bug, trace the shortest real path needed to establish the cause. Distinguish observation from inference and test a cheap, decisive hypothesis when possible. Preserve the user's existing work.

## Design and implementation

Preserve public APIs, data formats, configuration semantics, and compatibility unless the requested behavior requires changing them.

Use existing mechanisms and conventions where they fit. Add an abstraction, dependency, flag, fallback, or helper only when the current task demonstrates its value. Keep error behavior explicit and comments focused on non-obvious intent.

Handle the edge cases implied by the contract and known callers. Keep unrelated cleanup and formatting out of the patch. If new evidence changes the necessary scope, reassess the design and explain material consequences.

## Verification and completion

Use the nearest relevant checks and existing test infrastructure. Add a regression test when it detects the original defect and protects meaningful behavior. Avoid tests for trivial, reversible edits or assertions that simply repeat the implementation.

Scale verification to the affected behavior and risk. Distinguish patch failures, baseline failures, environment limits, and unrun checks. Repeat a check only when changes or remaining uncertainty justify it.

Review the complete final diff for accidental behavior changes and unrelated edits. Report the delivered behavior, significant design decisions, verification results, and material remaining limitations. Stop when the requested outcome and appropriate checks are complete.
