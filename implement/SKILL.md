---
name: implement
description: >-
  Use when implementing features, bug fixes, refactors, tests, and changes to code. Exclude from review-only, planning-only,
  and explanation requests.
---

# Implement

Complete the requested code change through implementation. Use the user's requested outcome and accepted decisions to establish what must work before handing back.

## Working context

For a new task without an assigned worktree, create a separate worktree and branch. Name the worktree/branch `<type>/<short-kebab-description>`, for example `feat/sidebar-preview` or `fix/invoice-total`. Reuse the existing worktree and branch when continuing or taking over the same task.

Use a conventional type matching the main purpose: `feat`, `fix`, `refactor`, `perf`, `test`, `docs`, `build`, `ci`, `style`, `chore`, or `revert`.

## Philosophy

### Subtract before you add.

When evolving a system, remove complexity first, then build, in the code this change touches. Default to subtraction. Make simplification a continual investment. Leave the design slightly simpler and more capable behind the same or smaller surface than you found it.

- Sequence removal before construction.
- Cut before you polish (get to the minimum before investing in quality).
- Design for observed usage, not speculative edge cases.
- No speculative validators, parsers, or guards beyond what the spec demands.

### Make the smallest change.

Bias toward deletion and the smallest change that solves the problem. Fewer lines beat tidy boilerplate. Make each decision in one place and pass the result along, instead of repeating the choice wherever it is needed. Each new abstraction, layer, dependency, and fallback must earn its place.

- Consolidate decision. Do not repeat the same choice in several places. Put it behind one source of truth and pass the result as a simple flag.
- Minimize the diff. Make the smallest change that solves the problem. Fewer lines beat "elegant" boilerplate.

## Types

Make the compiler reject impossible states, mismatched primitives, and unhandled variants.

- Brand semantic primitives. If two arguments share a primitive type but mean different things, give each its own type. Validate once at creation.
- External data is untyped until parsed. JSON, RPC payloads, CLI args, config, environment variables, and database rows go through a parse function at the boundary that returns the typed model.
- Derive types from authoritative schemas. When a schema file owns a shape, derive the type from it instead of hand-rolling a parallel one.

Read [typescript-best-practices.md](references/typescript-best-practices.md) before reading or editing a `.ts` or `.tsx` file.

## State machines

Avoid implicit state machines. If you find one that is relevant to the task, make it explicit. When a workflow has more than two phases, async handoffs, retries, or cancellation, model it as one explicit discriminated union instead of parallel booleans, counters, or paired maps and sets.

- Do not leave a half-explicit union behind: if you introduce a discriminated union, move every related lifecycle boolean (`closed`, `released`, `loading`), nullable phase sentinel (`closeAt: number | null`, `failed: boolean | null`, `cancel: (() => void) | null`), paired map or set, and async drain handle into its variants rather than bolting them onto the side. When a follow-up edit adds a counter, flag, or handle next to an existing union, fold it into the state machine.
- Put phase-specific data and side-effect handles, such as timers, `AbortController` instances, listeners, workers, and undo handles, inside the variant that owns them, and route phase changes through one transition helper that cleans them up when leaving that variant.
- Handle every legal event for the current phase explicitly. When a callback, timer, or async step settles, verify the state or session token is still current before mutating state or starting follow-up work.
- Route every sibling action in the same workflow through the same state or session guard, and delete unguarded helpers.
- Prune terminal or transient markers once the phase that needed them settles, so closed sessions or dismissed items cannot leak or resurrect.
- Before finishing, audit every `let`, mutable field, `Map`, `Set`, timer, promise handle, and `AbortController` in your diff to verify none encodes a hidden phase outside a union.

## Boundaries

Validate, narrow types, and handle errors where data crosses a system boundary (CLI args, config files, external APIs, network). Inside, trust the types: no re-validation and no redundant nil checks. Parse raw data into domain types at the boundary, and keep transport and framework types out of the public surface. Business logic lives in pure functions with no framework dependencies. The shell that calls them is thin.

Two tests. Is this data crossing a boundary right now? If not, the validation is redundant. Can this be a pure function the shell just calls? If yes, extract it.

## Comments

Code carries no comments by default, including JSDoc (`/** ... */`) on constants, types, interfaces, fields, and functions. Existing comment density in the repository never exempts new or edited code.

Before writing or keeping any comment, run this deletion test in order:

1. **Name it instead.** If a clearer variable, React key, constant, helper function, or typed error class can express it, rename or extract, then delete the comment. For example: `remountTabsAfterConcurrentDragChange()`, `inertSvgImageUrl`, or `BenchmarkWindowUnreachableError`.
2. **Test it instead.** If it states a security, ordering, or contract guarantee, such as SVG images running no scripts or a retry waiting for session invalidation, put the guarantee in a named test, then delete the comment.
3. **Drop standard and local prose.** Delete anything that explains standard language, React, DOM, CSS, HTTP, or library behavior, narrates local control flow, justifies a design tradeoff, records history, or divides sections.

Only two categories may stay:

- **Required directives and headers:** tool directives (`@effect-diagnostics`, `oxlint-disable`, `@ts-expect-error`) with the shortest concrete reason, and license or attribution headers.
- **Irreducible external quirks:** one terse line on an external quirk or undocumented bug that no identifier or type can communicate. Name the external system and the exact failure, for example `// Chromium drops scrollTop writes inside content-visibility: hidden`. Never write multi-sentence prose or set rules for future edits, because later agents read them as conventions to follow.

When editing an existing file, apply the same test to every comment inside the functions or blocks you touch, and delete narrative comments or replace them with code.

## Errors

- User-facing errors should be clear, literal, and actionable. No redundant `try` blocks, catch-and-rethrow without added context, defensive branches without evidence, and duplicate log-and-rethrow patterns.
- Apply these TypeScript conventions after checking consumers that compare or serialize thrown values:
  - Throw `Error` objects rather than strings.
  - Handle UI failures with user-facing messaging.
  - Log only when actionable.
  - Use `console.error` for investigative failures.
  - Use `console.warn` for recoverable notable issues.
  - Use `console.log` only for debugging and never in committed code.
- Never swallow an error, report success after a failure, or drop the underlying cause. The caller observes every rejected promise and failed external response.
- Preserve intentional boundary translation, cleanup/finally behavior, retry policy, and security-sensitive redaction.

## Debugging

Fix the fault, not the place where it surfaced. The root cause is the first place the system did something it should not do, or failed to handle a state it should handle.

- Reproduce first. Ask "why" until the answer is a wrong decision in the code. When stuck, instrument and read the actual state.
- Ask whether the state that triggered the symptom is legitimate. If it is, handle it where the code broke. If it should never exist, a check there hides the bug, so find what produced it. Guards, retries, swallowed errors, clamped values, and discarded state are the usual ways to hide a bug.
- Fix the pattern, not the instance. Find every place with the same fault.
- If the deciding fact took a deep dig, propose the cheap, always-on signal that would have shown it at first look.

## Tests

Test behavior, not implementation: what users of the code can observe through its interface. A test must fail when the behavior breaks and pass when only the internals change.

- Skip tests for anything the type checker or a lint rule can decide.
- Add one test per new rule, where the rule is decided. A bug fix lands with a test that fails on the broken behavior.
- When fixing a multi-actor race across awaits, write or update a TLA-ts model per [model-checking.md](../code-review/references/model-checking.md): require the fixed model to pass without weakening invariants, and confirm a deliberately broken variant fails.
- Prefer integration and end-to-end tests over unit tests. Name what each test fakes, and avoid a suite where every test fakes the same side.
- Use a property-based test for a rule that holds across many values, a model-based test for histories such as undo or sessions, and a differential test when two implementations must agree.
- Keep golden files for formats another system reads. Do not snapshot general output.
- Derive the expected value from the requirement, never from the code under test.
- Mock only outside systems. Assert the error type callers branch on, not the message.
- Control time with fake timers. Never sleep, poll, or assert on wall-clock time.

## Common failures

Check these where they apply:

- Lifecycle and cleanup: if the change adds or modifies timers, listeners, persistence, subprocesses, or async work, establish the right order for invalidation, flush, and detach, and handle partial initialization safely.
- In-flight work and concurrency: stale responses, overlapping operations, cancellation, resume after interruption, check-then-act races, and side effects that run more than once or recreate deleted state.
- Single source of truth and sibling paths: check whether another window, entry point, resume flow, or helper touches the same state, and keep ownership and error handling consistent.
- Edge inputs and release contracts: check empty inputs and collections, pre-sort query limits, legacy persisted data, mixed-version rollout overlap, env precedence, and packaged files or versions when shipping a CLI or library.

## Security

Read [security.md](references/security.md) before a change that touches authentication, permissions, user input, secrets, webhooks, sessions, caches, redirects, or paid or expensive operations. Pass credentials only to the exact subprocess that needs them.

## Verification

Before every commit and before handing back, check the diff against every section of this skill. On a long task, read this skill again after a context summary or handoff.

## Skills

- Use [frontend-design](../frontend-design/SKILL.md) before building UI, deciding layouts, color, typography, imagery, and motion.
- Use [clean-copy](../clean-copy/SKILL.md) before writing labels, titles, user-facing errors, and other UI prose.

For typescript projects only:

- Use [choose-library](../choose-library/SKILL.md) before adding frameworks/libraries/dependencies.
- Use [file-structure](../file-structure/SKILL.md) before deciding where a file, utility, or helper belongs.
