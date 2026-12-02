---
name: code-review
description: Review code or a PR and list all substantiated bugs in scope, with severity, evidence, and coverage. Read-only.
---

# Code review

Use this skill for a requested correctness review. Work through the stages below in order, inspect the selected snapshot, and report every substantiated in-scope bug. Keep the reviewed files unchanged. When called from a repair workflow, return findings to the owner for disposition. A cleanup or change summary is a separate deliverable.

## Stage 1: Establish scope and snapshot

Read repository instructions and the latest accepted requirements. Verify the checkout, branch, and working tree. Honor the requested file, component, or change before choosing a broader scope. Without a specified scope, use the current PR or, without one, attributable current-thread work.

- **Files or components:** inspect the named code and relevant callers.
- **PR:** verify the target, base and head SHAs, commits, and changed files. Review the full provider diff or `git diff <base-sha>...<head-sha>`. Use the actual PR head, which may differ from local HEAD.
- **Last X commits:** verify a positive X and sufficient history; review `git diff HEAD~X HEAD`. X counts first-parent commits. Compare against the empty tree when the selection includes the root commit.
- **Thread:** use messages, accepted decisions, tool history, and current files to identify attributable work across turns and repositories, including committed and uncommitted changes.

Exclude unrelated work and, in PR or commit mode, uncommitted changes unless requested. For a combined cleanup and review, include the cleanup produced for the selected target and identify the resulting working tree as part of the reviewed snapshot. Ask only when missing context prevents establishing scope. State remaining gaps; stop if there is no code or change to review.

For a follow-up round or recheck, pin both the original base and the repair delta since the last reviewed revision. Keep prior finding IDs and honor supplied dispositions for declined or out-of-scope items unless new concrete evidence refutes them.

## Stage 2: Map files and blast radius

Enumerate every scoped file and logical change, including named files with no diff. Trace affected callers, consumers, sibling paths, tests, configuration, and data contracts, including unchanged code. Inspect relevant neighboring code and follow inputs, state, side effects, and failure paths across those boundaries. Compare what one component guarantees with what the next component assumes, and check sibling, legacy, resume, retry, and error paths for equivalence rather than mere presence. Apply repository standards over general preferences.

Use the deeper [blast-radius procedure](../blast-radius/SKILL.md) for a requested full audit or a material assumption that crosses a boundary, such as persisted data compatibility, release coordination, or a change in who may call an operation. Follow any affected path beyond the diff while keeping findings within the selected scope.

## Stage 3: Investigate defects

Inspect every scoped file and logical change. Compare the implementation with accepted requirements and, for a change review, its prior behavior. Check required behavior, regressions, and unnecessary scope additions. Investigate security and trust-boundary defects first, then other correctness failures.

For a recheck, verify closure of the underlying root cause and its sibling cases, not only the single example named in the prior finding. Focus regression checks on newly added error, timeout, cancellation, and cleanup paths in the repair delta.

Use the areas below where they apply. For a requested full audit or a material cross-boundary risk, keep a coverage ledger for the audited scope: issue found, checked, not applicable, or unverified, with the evidence or reason. For ordinary reviews, summarize the scope, checks, and material gaps.

### Security and trust boundaries

- **Authentication and entry gates:** verify every entry path enforces auth before protected work, whether via a direct wrapper on the handler, Server Action, or RPC procedure or via a proven shared gate in the right order. Edge middleware, proxy matchers, CDN rules, or WAF rules are not sufficient mitigation on their own.
- **Authorization and subtle bypasses:** verify resource-level ownership and tenant isolation, not only login state. Check for parameter pollution, URL or double-encoding mismatches, spoofable headers such as `X-Forwarded-For`, and inverted permission checks.
- **Injection, XSS, and redirects:** check SQL, command, template, and header injection; unsafe HTML or unescaped `JSON.stringify()` inside `<script>` or `dangerouslySetInnerHTML`; SSRF; and open or unsafe redirects.
- **Webhooks, CSRF, sessions, and caches:** check webhook signature verification, CSRF on state-changing operations, session fixation, flags, and expiration, and cache keys that mix attacker-controlled input or leak across tenants.
- **Secrets and subprocess isolation:** check for hardcoded credentials, secrets leaking into client bundles or logs, credentials requested in chat or transcripts, and secrets exposed to unrelated child processes via broad environment inheritance.
- **Abuse, crypto, and business logic:** check missing rate limits or bounds on expensive operations and paid APIs, weak cryptography or randomness, timing or error disclosure, state machine violations, and numeric overflow.

### State, lifecycle, and async behavior

Check the relevant failure modes in the affected flow:

- **Lifecycle and teardown ordering:** pending edits or debounced writes flushed before detaching persistence, finalizers running after partial initialization or failed spawns, and listener or waiter sets mutated during dispatch.
- **In-flight work and concurrency:** stale responses, overlapping operations, cancellation, resume after interruption, TOCTOU races, and side effects that run more than once or recreate deleted state.
- **Single source of truth and sibling paths:** independent writers or windows diverging on the same state, cross-window or cross-tab staleness, and partial writes across transaction or storage boundaries.
- **Queries, boundaries, and selection:** limits or pagination applied before sorting or filtering, empty or malformed collections widening a command or selection, and edge-case numeric, time, or focus handling.

Establish the actual ordering, constraints, and supported inputs before reporting an edge case. Avoid inventing callers or hypothetical requirements.

### Compatibility, configuration, and release contracts

- **Persisted data and rollouts:** schema narrowing against legacy rows, migrations, wire formats, and mixed-version overlap across Workers, Durable Objects, RPCs, or old clients.
- **Config, hooks, and packaging:** environment variable precedence across stages, staged versus working-tree snapshots in Git hooks, published package contents, version bumps for paired releases, and docs or CLI hints that contradict actual runtime behavior.

### Type safety

Trace values from their source through validation, inference, domain types, and consumers. Inspect type slop for a concrete loss of checking or a mismatch with runtime values:

- chained assertions, `as unknown as T`, `as any as T`, non-null assertions, and suppressions that hide incompatible or absent values;
- known values widened to `any`, `unknown`, `object`, broad records, or aliases that erase a meaningful contract;
- incorrect generics, type guards, or annotations that claim stronger guarantees than the implementation provides;
- external data asserted into a trusted type without the required boundary validation;
- optional, nullable, union, and serialized values that consumers handle as if they were a narrower type.

For a finding, show the invalid value or operation the type allows, the useful check that was lost, or the violated contract and affected consumer. A minimal compiler example can establish a type-safety defect without a runtime reproduction. Keep legitimate boundary types, narrowing, assertions, and inference choices when their guarantees hold.

### Error handling and diagnostics

Trace failures from their origin through callers, cleanup, retries, logging, and the user-facing result:

- swallowed errors, false success responses, or fallback values that let invalid state continue;
- lost causes, stacks, error codes, or misclassified failures that report the wrong reason or recovery action;
- rejected promises or unsuccessful external responses that the caller never observes or handles;
- incorrect retry behavior, cancellation, timeouts, or cleanup that masks or worsens the original failure;
- misleading user messages, incorrect status codes, missing recovery feedback, or errors that leave the UI stuck;
- duplicate reporting with a concrete operational consequence, or sensitive details exposed to users or logs.

Apply these conventions in TypeScript files:

- Throw standard **`Error`** objects (don't throw strings).
- Handle expected failures in UI with user-friendly messaging; log only when actionable.

For application logging:

- `console.error`: failures that need investigation.
- `console.warn`: recoverable/expected-but-notable issues.
- Avoid `console.log` in committed app code.

Use equivalent levels when the project has a structured logger. Before recommending a conversion to `Error`, inspect consumers that compare or serialize the thrown value. Logging hygiene alone belongs to unslop; report concrete diagnostic failures, misleading feedback, or sensitive-data exposure here.

Judge technical diagnostics separately from public messages. A generic public error can be intentional when protected diagnostics retain useful context. Preserve security-sensitive redaction, boundary translation, cleanup/finally behavior, and intentional retry policy.

### Tests and behavioral evidence

Check whether the relevant tests exercise the affected behavior and failure paths. Inspect mocks, fixtures, assertions, and asynchronous completion for ways a test can pass while the behavior is broken. Compare changed expectations with requirements so a rewritten assertion does not hide a regression.

A missing test alone is not proof of a bug. Use existing tests and focused reproductions where they help establish the failure. Test-structure cleanup belongs to unslop unless the test defect demonstrably defeats a required safeguard.

## Stage 4: Validate findings and assign severity

For each candidate finding:

1. Establish the trigger, affected execution path, expected behavior, actual consequence, and relevant file locations.
2. Check whether the issue is handled elsewhere, including unchanged middleware, callers, boundary validation, or database constraints.
3. Inspect existing tests and run a focused reproduction or check when it materially improves confidence. Use the actual pinned dependency or its source when the claim depends on library behavior.
4. Respect source visibility: when a decisive control lives outside the repository, such as deployment config, proxy policy, provider settings, or production data counts, do not assume it is present or absent. Record the exact missing fact and a safe owner check as a verification gap.
5. Check affected consumers before suggesting the smallest source change that enforces the missing invariant at the last trusted decision point.
6. Discard disproven, unsupported, duplicate, and unrelated findings. Keep unresolved material concerns as verification gaps rather than counting them as confirmed bugs, and never assign severity to a verification gap.

For change reviews, distinguish defects introduced or exposed by the changes from unrelated pre-existing issues. For named-file reviews, assess the requested code even when it has no recent diff. Report each root cause once, listing its affected locations.

Run checks proportionate to scope and risk, complete required repository checks, and reuse applicable results. Recheck files or refs that change during review. A passing build or typecheck does not prove browser, interaction, or live-service behavior. Mark the review partial when any scoped file, required behavior, or material concern remains unassessed.

Assign severity only to confirmed findings, based on demonstrated impact and reachable conditions:

| Severity | Meaning                                                                                                                |
| -------- | ---------------------------------------------------------------------------------------------------------------------- |
| Critical | Broad compromise, catastrophic data loss, or failure of a critical system with no reasonable mitigation.               |
| High     | Serious security exposure, data corruption, or failure of a core supported workflow.                                   |
| Medium   | A supported case fails or a concrete type-safety, diagnostic, or recovery defect materially weakens the affected flow. |
| Low      | A localized correctness or diagnostic defect with limited impact.                                                      |

High versus Medium discriminator: does the demonstrated result fully defeat an explicit control or core invariant with concrete damage, or only weaken it under narrower conditions? An unsafe-looking pattern or theoretical worst case alone does not justify severity. If there are no substantiated bugs, say so and retain any verification gaps.

## Stage 5: Report findings and coverage

List every confirmed bug once, highest severity first. Give each a stable ID, severity, file and line, trigger, expected and actual behavior, and supporting evidence. Include a brief corrective direction focused on the missing invariant where useful. Keep IDs across rechecks, note closure status for prior IDs, and identify the revision or working-tree changes covered.

List unresolved verification gaps separately without severity, naming the exact missing fact and how to check it safely. State what was reviewed, which checks ran, and any material gaps. If no bug is confirmed, say so. For a partial review, identify what remains unassessed. Return the findings directly to the requester.
