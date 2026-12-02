---
name: unslop
description: Clean up code slop in comments, types, naming, error handling, and tests when explicitly invoked or called from implement or code-review. Preserve required behavior and public contracts; use code-review for bug assessment.
disable-model-invocation: true
---

# Unslop

Apply concrete non-bug improvements toward the simplest clear implementation that meets the requirements. Prefer removing unnecessary work and indirection while preserving intent, readability, and needed safeguards. Adequate code needs no cleanup.

A cleanup request authorizes corrections within the selected scope. Honor read-only or proposal-only restrictions. Classify issues by their consequences, not just their category. Flag suspected bugs for [code-review](../code-review/SKILL.md) without silently fixing them. A swallowed error that causes false success is a bug; removing a redundant catch-and-rethrow is cleanup.

For a combined cleanup and review request, complete cleanup first, then run [code-review](../code-review/SKILL.md) on the resulting code and report cleanup and confirmed bugs in separate sections.

## Establish scope and impact

Follow the scope-pinning rules in [code-review](../code-review/SKILL.md) for named files, PRs, commit ranges, or attributable thread work. Preserve unrelated work and exclude unrelated uncommitted changes from PR or commit cleanup. Apply edits to the selected snapshot; use an isolated checkout if it differs from the active checkout. Stop if there is no code to clean up.

Enumerate scoped files and inspect relevant callers, consumers, tests, and configuration before editing. Distinguish code inspected for impact from code eligible for cleanup. Preserve public names, serialized fields, behavior, and contracts; update dependent references only as required for the scoped cleanup. Use [blast-radius](../blast-radius/SKILL.md) when cleanup could affect callers or contracts beyond the edited files.

## Apply cleanup

Assess Comments, Types, Naming, Errors, and Tests in that order within the requested scope.

### Comments

Keep or simplify comments that explain non-obvious whys: external API or platform quirks, business rules, invariants, security or privacy constraints, performance trade-offs, compatibility requirements, concrete limitations, actionable TODOs, or `SAFETY:` justifications.

Remove or rewrite comments that reference the prompt or coding conversation ("as requested", "we decided", "per your instructions"), narrate obvious syntax or control flow, restate identifiers, describe diffs against earlier versions, contain speculative TODOs, or instruct a future AI. When an AI-shaped comment carries useful domain information, rewrite it rather than deleting it.

**BAD**

```ts
// We need this because, as you mentioned, Stripe can send the same event more than once.
```

**GOOD**

```ts
// Stripe may deliver the same event more than once; processing must remain idempotent.
```

### Types

Remove chained assertions, `as unknown as T` or `as any as T` laundering, unnecessary annotations that discard inference, known values widened to `any`/`unknown`/`object`/broad `Record` and re-narrowed later, ad-hoc shape checks spread through business logic, and aliases that hide broad types.

Prefer inference, `as const`, `satisfies`, named domain types, and parsing untrusted data once at the I/O boundary. Keep legitimate boundary `unknown` types, narrowing, and type guards when their guarantees hold.

### Naming

Replace generic generated names (`data`, `item`, `result`, `handler`, `manager`, `processor`, `helper`, `utils`, `shape`, `config`) and step-encoding names when surrounding code clearly establishes a domain term. Tighten chat-like prose in error messages, docstrings, or UI copy.

### Errors and logging

Remove redundant `try` blocks, catch-and-rethrow without added context, defensive branches without evidence, and duplicate log-and-rethrow patterns. Flag swallowed errors, false fallbacks, or lost causes that hide real failures as suspected bugs.

Apply these TypeScript conventions (inspect consumers that compare or serialize thrown values before changing them):

- Throw standard `Error` objects rather than strings.
- Handle expected UI failures with user-friendly messaging; log only when actionable.
- Use `console.error` for failures needing investigation, `console.warn` for recoverable notable issues, and avoid `console.log` in committed app code (or use equivalent levels in a structured logger).

Preserve intentional boundary translation, cleanup/finally behavior, retry policy, and security-sensitive redaction.

### Tests

Remove excessive module mocking where a real dependency seam is practical, tests coupled to implementation details, assertions that cannot fail meaningfully, bloated generated setup helpers, trivial language/framework tests, and noisy snapshots where a focused assertion is clearer.

Prefer real interfaces, injected dependencies, lightweight fakes, and behavior-level assertions. Focus on slop introduced in scope; do not rewrite an established test architecture or weaken assertions to make tests pass.

## Verify and report

Inspect the final diff to confirm every edit belongs to the requested cleanup and preserves behavior and public contracts. Run checks proportionate to affected behavior and complete required repository checks. Fix or withdraw cleanup that introduces a regression.

Open with one summary line: `Assessed N files, applied M cleanups, checks passed.` List each logical cleanup concisely without horizontal dividers or before/after code dumps:

```text
1. order-labels.ts:18, Naming
   Removed temporary label objects created only to feed a second map.
```

List any suspected bugs in a separate numbered section for review, omitting it when none exist. Close with one short Checks line noting what ran and any unverified behavior.
