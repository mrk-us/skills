---
name: unslop
description: Remove AI-generated slop from comments, UI copy, naming, types, user-facing errors, logging, and tests when explicitly invoked or called from implement. Preserve required behavior and public contracts.
disable-model-invocation: true
---

# Unslop

Polish AI-generated code toward the simplest clear implementation that meets the requirements. Remove unnecessary indirection, chatter, and noise while preserving intent, behavior, and public contracts. Adequate code needs no cleanup.

A cleanup request authorizes behavior-preserving edits within the selected scope. Honor read-only or proposal-only restrictions. Do not silently change application logic if you notice a real bug; leave the logic intact and note the suspected bug briefly in the handoff.

## Establish scope

Clean up only the requested files, current PR diff, or attributable thread changes. Preserve unrelated work and exclude unrelated uncommitted changes from PR or commit cleanup. Inspect relevant callers, consumers, and tests before renaming or changing types, and keep public names and serialized contracts intact. Use [blast-radius](../blast-radius/SKILL.md) if a cleanup could affect callers beyond the edited files.

## Remove slop

Assess Comments, UI copy, Naming, Types, Errors and logging, and Tests in that order within scope.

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

### UI copy

For new or edited interface text in scope, apply [clean-copy](../clean-copy/SKILL.md) to prune redundant hints, unnecessary labels, defensive fixed-bug captions, and filler messages.

### Naming

Replace generic generated names (`data`, `item`, `result`, `handler`, `manager`, `processor`, `helper`, `utils`, `shape`, `config`) and step-encoding names when surrounding code clearly establishes a domain term. Tighten verbose chat-like prose in docstrings and copy.

### Types

Remove chained assertions, `as unknown as T` or `as any as T` laundering, unnecessary annotations that discard inference, known values widened to `any`/`unknown`/`object`/broad `Record` and re-narrowed later, ad-hoc shape checks spread through business logic, and aliases that hide broad types.

Prefer inference, `as const`, `satisfies`, named domain types, and parsing untrusted data once at the I/O boundary. Keep legitimate boundary `unknown` types, narrowing, and type guards when their guarantees hold.

### Errors and logging

Make user-facing errors clear, literal, and actionable. Remove redundant `try` blocks, catch-and-rethrow without added context, defensive branches without evidence, and duplicate log-and-rethrow patterns.

Apply these TypeScript conventions after checking consumers that compare or serialize thrown values:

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

Close with one short Checks line noting what ran and any unverified behavior, plus any suspected bugs noticed in passing without altering them.
