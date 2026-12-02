# Reviewing changes

## Review the change

- Inspect the complete diff, including new and generated files. For docs-only
  changes, check links, anchors, command examples, and `git diff --check`.
- For behavior changes, inspect ownership, compatibility, failure paths, and the
  tests that exercise the touched contract. Fix material findings and rerun
  checks affected by the fix.
- Use a fresh independent review when compatibility, lifecycle, security, or
  unresolved uncertainty makes a change material. Use the trusted base's
  policy for that review. Carry forward unresolved findings and reassess the
  scope and evidence after about three unresolved review rounds.

## Checks by risk

- **Command contract.** Check flags and precedence, CLI error or status
  behavior, and stdout/stderr for terminal or machine-readable consumers.
- **Debugging and runtime.** Review [supported debugger modes](README.md#debugging),
  local source identity, explicit runtime selection, acquisition, and cleanup.
  Exercise the actual built-in or Wire route affected by the change.
- **Project mutation.** Check staging, recovery, version and mode preservation,
  and immutability boundaries. Verify that Specs and Barn retain validation and
  publication ownership.

## Report evidence

Record the candidate revision, review policy revision when applicable, affected
contract, exact commands and environment, and the observed outcomes. Separate
passes, failures, empty selections, skips, blocked checks, and checks that did
not run. A successful package exit cannot prove that a named test ran. For
significant performance changes, include comparable baseline and candidate
measurements. Follow the [local verification guide](docs/maintainers/development.md#verification).

## Detailed implementation checklist

After completing the implementation and initial validation for any non-trivial task, agents must review the complete resulting diff before considering the task finished.

The purpose of this review is to catch problems in the implementation itself, not to generate additional work or redesign unrelated parts of the repository.

Review the final change for:

- **Correctness**
    - Verify that the implementation satisfies the task requirements completely.
    - Look for missing cases, incorrect assumptions, regressions, boundary conditions, and failure paths.
    - Check error handling, cancellation, cleanup, state transitions, ownership, and lifecycle behavior where applicable.
    - Verify that tests exercise the intended contract rather than merely mirroring the implementation.
- **Code clarity and cleanliness**
    - Look for unnecessary complexity, duplication, excessive nesting, awkward control flow, misleading naming, or code that is difficult to reason about.
    - Prefer straightforward and idiomatic Go over clever implementations.
    - Remove implementation artifacts that are no longer necessary after the final design has taken shape.
- **Repository and Go best practices**
    - Verify that the implementation follows the conventions and mandatory structure rules in this file.
    - Check relevant Go practices, error handling, resource ownership, concurrency behavior, and API design.
    - Do not introduce a pattern merely because it is generally fashionable; it must improve this repository specifically.
- **Architecture**
    - Verify that responsibilities remain in the correct package, type, and layer.
    - Check dependency direction and existing architectural boundaries.
    - Look for unwanted coupling, leaked implementation details, misplaced semantics, or abstractions at the wrong level.
    - Verify that shared semantics remain owned by the appropriate subsystem rather than being duplicated by consumers.
- **Code organization and split**
    - Verify that files, types, methods, functions, and packages have clear responsibilities.
    - Check compliance with the Go type/file and function/method ownership rules in this file.
    - Look for files or functions doing too much.
    - Also avoid unnecessary fragmentation where closely related logic has been split into excessive helpers or files.
    - Ensure that the primary execution path remains easy to follow.
- **Tests**
    - Look for meaningful behavioral gaps, especially negative cases and boundary conditions.
    - Check for brittle tests, redundant tests, tests coupled unnecessarily to implementation details, and assertions too weak to catch plausible regressions.
    - For bug fixes, verify that a test would fail without the fix whenever practical.
- **Performance**
    - For significant changes, inspect the final implementation for accidental allocations, repeated work, unnecessary materialization, or additional hot-path overhead.
    - Compare required benchmark results with the baseline.
    - Do not trade clear correctness for speculative micro-optimization.

When the review finds a problem:

1. Fix correctness issues and regressions.
2. Fix meaningful architectural, ownership, lifecycle, or maintainability problems.
3. Simplify unnecessarily complicated code when doing so clearly improves the implementation.
4. Add or improve tests when the review exposes a behavioral coverage gap.
5. Re-run validation affected by the review-driven changes.
6. Re-run relevant benchmarks if a review-driven change affects benchmarked code.

Do not use the self-review as justification for speculative refactoring, unrelated cleanup, API redesign, or stylistic churn.

Distinguish actual problems from optional preferences. Existing code that is already clear, correct, idiomatic, and appropriately structured should be left alone.

The first working implementation is not automatically the final implementation. The task is complete only after implementation, validation, self-review, necessary corrections, and final validation have been performed.
