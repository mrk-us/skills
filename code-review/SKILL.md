---
name: code-review
description: Review code, a PR, or a whole repository. Use when user says 'review code' or 'code review'.
---

# Code review

Use this skill for a requested review of correctness and code quality. Keep the reviewed files unchanged. When called from a repair workflow, return findings to the owner for disposition. A cleanup or change summary is a separate deliverable.

Default reviewer model and effort: the code review row in the [model table](../delegate/references/model-tiers.md), unless the user specifies another model. If the current thread wrote the code under review, delegate the review to a fresh independent reviewer with that policy instead of reviewing in the same thread. Deep-audit workers use the same policy unless overridden.

Review once per task, on the final combined change. The reviewing agent is the one that owns the whole task: the agent the user asked, or the owner or orchestrator that launched the workers. A worker handed one part of a task returns its result unreviewed, unless review is its assignment.

For whole-repository audits or explicit deep-audit requests, follow [deep-audit.md](references/deep-audit.md) using the standard, proof rules, severity rubric, and output format below. Otherwise, review in a single pass at any size: work through the stages below yourself in order, inspect the selected snapshot, and report every substantiated in-scope bug and code quality finding. For a large scope, take it in subsystem batches within the same pass.

## Stage 1: Establish scope and snapshot

Read repository instructions and the latest accepted requirements. Verify the checkout, branch, and working tree. Honor the requested file, component, or change before choosing a broader scope. Without a specified scope, use the current PR or, without one, attributable current-thread work.

- **Files or components:** inspect the named code and relevant callers.
- **PR:** verify the target, base and head SHAs, commits, and changed files. Review the full provider diff or `git diff <base-sha>...<head-sha>`. Use the actual PR head, which may differ from local HEAD.
- **Last X commits:** verify a positive X and sufficient history; review `git diff HEAD~X HEAD`. X counts first-parent commits. Compare against the empty tree when the selection includes the root commit.
- **Thread:** use messages, accepted decisions, tool history, and current files to identify attributable work across turns and repositories, including committed and uncommitted changes.

Exclude unrelated work and, in PR or commit mode, uncommitted changes unless requested. Ask only when missing context prevents establishing scope. State remaining gaps; stop if there is no code or change to review.

For a follow-up round or recheck, pin both the original base and the repair delta since the last reviewed revision. Keep prior finding IDs and honor supplied dispositions for declined or out-of-scope items unless new concrete evidence refutes them. Scope the recheck to closure of prior IDs and to the repair delta with the code it affects. Code that an earlier round already reviewed and the delta leaves untouched stays settled: report a newly noticed bug there only when it is High or Critical, and label it a late finding.

## Stage 2: Map files and blast radius

Enumerate every scoped file and logical change, including named files with no diff. Trace affected callers, consumers, sibling paths, tests, configuration, and data contracts, including unchanged code. Inspect relevant neighboring code and follow inputs, state, side effects, and failure paths across those boundaries. Compare what one component guarantees with what the next component assumes, and check sibling, legacy, resume, retry, and error paths for equivalence rather than mere presence. Apply repository standards over general preferences.

Read and follow the deeper [blast-radius procedure](../blast-radius/SKILL.md) for a requested full audit or a material assumption that crosses a boundary, such as persisted data compatibility, release coordination, or a change in who may call an operation. Follow any affected path beyond the diff while keeping findings within the selected scope.

## Stage 3: Investigate

Inspect every scoped file and logical change. Compare the implementation with accepted requirements and, for a change review, its prior behavior. Check required behavior, regressions, and unnecessary scope additions. Investigate security and trust-boundary defects first, then other correctness failures, then code quality.

For a recheck, verify closure of the underlying root cause and its sibling cases, not only the single example named in the prior finding. Focus regression checks on newly added error, timeout, cancellation, and cleanup paths in the repair delta.

For a requested full audit or a material cross-boundary risk, keep a coverage ledger for the audited scope: issue found, checked, not applicable, or unverified, with the evidence or reason. For ordinary reviews, summarize the scope, checks, and material gaps.

### The standard

Review against the rules the author works to. They live in [implement](../implement/SKILL.md) and its references. Use them read-only as a checklist, and skip the Working context, Verification, and Skills sections there.

| Area                                                                | Read                                                                                          |
| ------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| Security and trust boundaries                                       | [security.md](../implement/references/security.md), on every review                           |
| State, lifecycle, concurrency, compatibility, and release contracts | [Common failures](../implement/SKILL.md#common-failures) |
| Concurrency and multi-actor protocols                               | [model-checking.md](references/model-checking.md), when triggered |
| Implicit state machines                                             | [State machines](../implement/SKILL.md#state-machines) |
| Types                                                               | [Types](../implement/SKILL.md#types), plus [typescript-best-practices.md](../implement/references/typescript-best-practices.md) for `.ts` and `.tsx` files |
| Validation and trust inside the system                              | [Boundaries](../implement/SKILL.md#boundaries) |
| Error handling and diagnostics                                      | [Errors](../implement/SKILL.md#errors) |
| Tests                                                               | [Tests](../implement/SKILL.md#tests) |
| Scope and simplicity                                                | [Philosophy](../implement/SKILL.md#philosophy) |
| Comments                                                            | [Comments](../implement/SKILL.md#comments) |

### Bugs

A bug is a concrete failure: a trigger, an affected path, and a wrong result. Hold each area to its proof:

- **State and edge cases:** establish the actual ordering, constraints, and supported inputs before reporting. Avoid inventing callers or hypothetical requirements.
- **Types:** show the invalid value or operation the type allows, the useful check that was lost, or the violated contract and affected consumer. A minimal compiler example can establish the defect without a runtime reproduction. Keep legitimate boundary types, narrowing, assertions, and inference choices when their guarantees hold.
- **Errors:** trace the failure from its origin through callers, cleanup, retries, logging, and the user-facing result. Judge technical diagnostics separately from public messages: a generic public error can be intentional when protected diagnostics retain useful context.
- **Tests:** inspect mocks, fixtures, assertions, and asynchronous completion for ways a test can pass while the behavior is broken. Compare changed expectations with requirements so a rewritten assertion does not hide a regression. A missing test alone is not proof of a bug.

### Code quality

A code quality finding is a place where the change breaks a rule in the standard without a demonstrated failure, such as a comment that restates a signature or justifies the change, an implicit or half-explicit state machine, a test pinned to internals, or a guard no boundary requires. Cite the rule and the line. Report only what the change introduced or extended, only rules written in the standard, and nothing the repository's type checker or lint already enforces. Comments are the one scope exception: existing ones in the functions or blocks the change touches also count.

- **Comments (including JSDoc):** inspect every `//`, `/* */`, and `/** */` block in added code and in functions or blocks the change touches, or every production comment in a whole-repository audit. Existing comment density never exempts one. Before sparing any comment, apply the rewrite test: if renaming a symbol, extracting a helper, constant, or error class, or naming a test expresses the same fact, flag it as a `Comment` finding and show the concrete code-only replacement in the diff. Spare only the two categories [Comments](../implement/SKILL.md#comments) allows: required directives and headers, and one-line notes citing a concrete external system bug or undocumented third-party quirk that no code name can express. Reject these four false reasons to keep a comment:
  1. It states a standard platform, browser, CSS, React, or language fact, such as `<img>` SVG isolation, `preventDefault`, `ResizeObserver`, or remounting through a React `key`.
  2. It narrates local state or control flow, such as why a branch resets, aborts, or remounts.
  3. It gives a multi-sentence design rationale, tradeoff essay, or history note.
  4. It explains a constant, timer, or guard whose name is generic instead of descriptive.
- **Mutable state inventory:** list every `let`, mutable field, `Map`, `Set`, timer, promise handle, and `AbortController` the diff adds or modifies, including in follow-up repair commits. Check every item against five red flags: parallel booleans beside a union or handle (`closed`, `released`, `loading`), nullable phase sentinels (`closeAt: number | null`, `failed: boolean | null`, `worker: Worker | null`, `cancel: (() => void) | null`), paired maps or sets tracking one lifecycle in two places, cleanup handles held outside the variant that owns them, and unguarded async drains or retries that do not verify the current phase or token on settlement. Flag both fully implicit state machines and half-explicit unions.

## Stage 4: Validate findings and assign severity

For each candidate bug:

1. Establish the trigger, affected execution path, expected behavior, actual consequence, and relevant file locations.
2. Check whether the issue is handled elsewhere, including unchanged middleware, callers, boundary validation, or database constraints.
3. Inspect existing tests and run a focused reproduction or check when it materially improves confidence. For a suspected multi-actor interleaving, follow [model-checking.md](references/model-checking.md) to confirm or rule it out. Use the actual pinned dependency or its source when the claim depends on library behavior.
4. Respect source visibility: when a decisive control lives outside the repository, such as deployment config, proxy policy, provider settings, or production data counts, do not assume it is present or absent. Record the exact missing fact and a safe owner check as a verification gap.
5. Check affected consumers before suggesting the smallest source change that enforces the missing invariant at the last trusted decision point.
6. Search the scope for other instances of the same mistake, such as the same missing check or misuse of one API in sibling handlers. Group every instance under one finding ID, even when each needs its own edit, so one repair round can close the whole class.
7. Discard disproven, unsupported, duplicate, and unrelated findings. Keep unresolved material concerns as verification gaps rather than counting them as confirmed bugs.

For change reviews, distinguish defects introduced or exposed by the changes from unrelated pre-existing issues. For named-file reviews, assess the requested code even when it has no recent diff. Report each root cause once, listing its affected locations.

Run checks proportionate to scope and risk, complete required repository checks, and reuse applicable results. Recheck files or refs that change during review. A passing build or typecheck does not prove browser, interaction, or live-service behavior. Mark the review partial when any scoped file, required behavior, or material concern remains unassessed.

For each candidate code quality finding, confirm the rule applies to this code and that none of its stated exceptions does. Discard preferences the standard does not state.

Assign severity to the consequence you can demonstrate on the reviewed revision. Identify the real entry point, the conditions it takes to fail, and what the user or system loses after recovery. Include the time or work a workaround costs. A caller trace or focused test can establish reachability. Describe narrow conditions directly when their frequency is unknown. Discard unreachable and harmless cases.

| Severity | How to judge it | Example |
| --- | --- | --- |
| Critical | Broad compromise, catastrophic data loss, or failure of a critical system with no reasonable mitigation. | A routine migration permanently deletes every customer's order history. |
| High | A realistic trigger causes serious harm, corrupts important data, exposes protected information, or blocks a core workflow with no practical workaround. Even a rare trigger qualifies when the evidence shows that harm. | Retrying checkout after a timeout charges the customer twice. |
| Medium | A supported case produces a materially wrong result, blocks a task for some users, or costs meaningful work to recover. | Retrying checkout empties the cart, forcing the customer to rebuild the order. |
| Low | A real inconvenience that takes little effort to get past. | A receipt links to the order list. The buyer takes one extra click to reach the order. |

For example, if a test calls the payment helper twice but the supported retry path deduplicates the charge, discard the double-charge claim.

## Stage 5: Report findings and coverage

Open with one verdict sentence: Approve, Request changes, or Partial review, with counts by severity and the reviewed revision or working-tree state.

Report in two sections, Bugs then Code quality, omitting an empty one. Under Bugs, list every confirmed bug once, highest severity first. In each row, give the realistic trigger and consequence that justify its rating:

```text
| ID | Severity | Where | Bug |
| B-01 | High | `top-bar.tsx:128`, `files.ts:145` | Closing a tab can discard typed text |
```

Under Code quality, list each finding once, naming the rule it breaks, with a diff showing proposed fix. No need to include before/after text:

```text
1. Q-01 | Comment | `order-sync.ts:42`

```typescript
// 1s in ms
const transition = 1000;
```
```typescript
const transition = 1000;
```
```

If the issue is a comment, show the comment in context, with a portion of the relevant code, otherwise the block with the fix will be empty if it is removed.

Request changes when any bug is confirmed. With code quality findings only, approve and hand them to the owner to fix without a recheck.

Keep IDs across rechecks and note closure status for prior IDs. List unresolved verification gaps in a separate numbered section without severity, naming the exact missing fact and how to check it safely; omit the section when none exist. Close with one short Coverage summary stating what was reviewed, which checks ran, and any unassessed areas. If no bug is confirmed, say so. Return the findings directly to the requester.
