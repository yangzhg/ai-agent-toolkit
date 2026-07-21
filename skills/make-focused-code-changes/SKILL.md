---
name: make-focused-code-changes
description: Implement, fix, refactor, or review a bounded code change in an existing codebase with the smallest correct and coherent patch. Use only for a concrete feature, bug, maintenance change, test change, PR/diff, or narrowly scoped review target when scope control, repository consistency, API compatibility, meaningful tests, and a reviewable diff matter. Do not use for read-only whole-repository exploration, codebase familiarization, architecture mapping, broad audits, or requests to read, understand, or assess the entire codebase without a bounded change target.
---

# Make Focused Code Changes

## Apply only to bounded change work

Use this workflow only to make a code change or review a bounded change, diff, or target. Do not reinterpret an explicit request for whole-codebase reading, architecture exploration, broad auditing, or general familiarization as a narrow change task. If this skill is loaded for such a request, follow the requested breadth and skip the patch-focused workflow unless the user later asks for a concrete change.

## Optimize for the smallest correct patch

Produce the smallest patch that fully satisfies the requested behavior and preserves relevant quality attributes. Treat smallness as a constraint on unnecessary change, not as a reason to omit error handling, compatibility work, clarity, or valuable tests.

Keep every changed hunk causally connected to one of:

1. the requested behavior;
2. a necessary supporting change;
3. a regression test or validation for a material risk.

Do not continue polishing after the acceptance criteria are met.

## Follow the focused-change workflow

### 1. Define the contract and boundary

- Translate the request into observable acceptance criteria before editing.
- Separate required behavior, necessary support, and explicitly excluded or opportunistic work.
- Preserve existing public APIs, data formats, configuration semantics, error behavior, and compatibility unless the request requires a change.
- Treat the user's existing working-tree changes as owned work. Do not overwrite, revert, reformat, or absorb them without necessity.
- Ask only when ambiguity would materially alter behavior, architecture, compatibility, or scope. Otherwise make the narrowest reasonable assumption and state it when relevant.

### 2. Inspect before designing

- Read repository instructions, the target implementation, its callers, nearby tests, and the relevant configuration.
- Check the working-tree status and current diff before editing.
- Identify the repository's existing extension points, helpers, patterns, naming, error handling, and test style.
- Determine the root cause for bug fixes. Avoid symptom patches that merely hide invalid state, swallow errors, or broaden fallbacks.
- Search narrowly first, then expand only when the behavior crosses a boundary.

### 3. Choose the least disruptive design

- Reuse the closest existing mechanism when it expresses the behavior clearly.
- Prefer a local change over a new abstraction when only one call site needs the behavior.
- Introduce or reshape an abstraction only when the current task demonstrates real duplication, complexity, or an invariant that the abstraction immediately improves.
- Avoid speculative hooks, configuration, feature flags, generalized frameworks, defensive layers, and future-proofing without a present requirement.
- Avoid new dependencies when standard-library or existing-project facilities are adequate.
- Do not redesign adjacent architecture merely because a cleaner design is imaginable.
- Do not minimize line count at the cost of readability, consistency, or correctness.

### 4. Implement surgically

- Change only the files and lines needed for the chosen design.
- Match local style and naming. Avoid drive-by renames, formatting, import reordering, comment rewrites, dependency upgrades, and generated-file churn.
- Handle edge cases directly implied by the contract and known call sites; do not invent an unbounded matrix of hypothetical cases.
- Keep error handling explicit. Do not catch broadly, silently ignore failures, or convert programmer errors into misleading success.
- Add comments only for non-obvious intent, constraints, or tradeoffs. Do not narrate the code.
- Update documentation, schemas, migrations, fixtures, generated output, or callers only when the behavior or repository workflow requires it.
- Keep unrelated issues out of the patch. Mention them separately as follow-up candidates instead of silently bundling fixes.

### 5. Test according to risk and information value

- Inventory the nearest existing tests before creating a new test file or harness.
- Prefer extending an existing test at the correct layer over building parallel infrastructure.
- Add a regression test for a bug when it can fail for the original defect and pass for the fix.
- Test externally observable behavior, contracts, boundaries, and meaningful failure modes rather than private implementation details.
- Add each test only when it protects a distinct behavior, branch, boundary, or material risk.
- Avoid duplicate assertions, one-test-per-trivial-line expansion, tautological mocks, brittle snapshots, exhaustive permutations without distinct risk, and tests that merely restate the implementation.
- Reuse existing helpers and fixtures. Add a helper only when it makes multiple tests clearer.
- Never weaken assertions, broadly rewrite snapshots, or change expected behavior solely to make the suite pass without validating that the new expectation is correct.
- Run the narrowest relevant check first, then expand validation in proportion to blast radius. Use existing repository commands rather than inventing new tooling.
- If no automated test has positive value, perform the best targeted validation and state why no test was added.

### 6. Audit the final diff

Review the complete diff, not only the last edit. Check repository status, diff statistics, whitespace errors, and each changed hunk.

For every hunk, ask:

- Which acceptance criterion or necessary support does this serve?
- Is there a smaller change with equal correctness and clarity?
- Did this alter an interface, dependency, configuration, generated artifact, or unrelated behavior?
- Does it follow the repository's established pattern?
- Can any code, test, comment, or file be removed without reducing correctness or confidence?

Then verify:

- the original behavior outside the requested scope remains intact;
- failure paths are not hidden;
- tests would detect the intended regression rather than merely execute the code;
- formatting and generated changes are intentional;
- validation is sufficient for the risk.

If a check fails because of a pre-existing or unrelated issue, distinguish that evidence from regressions caused by the patch. Do not fix the unrelated issue unless it blocks the requested work and the smallest safe enabling change is clearly necessary.

## Resist common model failure modes

- Do not turn a local feature or fix into an architecture migration.
- Do not mix cleanup, modernization, renaming, formatting, dependency updates, or unrelated bug fixes into the same change.
- Do not create wrappers, factories, interfaces, utilities, or configuration for a single simple use without a demonstrated need.
- Do not duplicate an existing helper or convention because it was not discovered before coding.
- Do not change public behavior accidentally while improving internals.
- Do not add broad fallbacks that make tests pass while masking the root cause.
- Do not add comments, types, logs, metrics, documentation, or validation mechanically; add them only where they carry durable value.
- Do not overfit to visible tests or hard-code their fixtures. Preserve the underlying contract.
- Do not add large test matrices to create an appearance of rigor. Maximize defect-detection value per test.
- Do not report completion based only on code generation. Inspect the diff and run proportionate validation.

## Report completion concisely

Lead with the behavior delivered. State the important design choice, the validation run and result, and any remaining risk or unverified condition. Mention unrelated findings separately without implying they were fixed. Do not inflate the summary with every file touched or every command executed.
