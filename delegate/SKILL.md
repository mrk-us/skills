---
name: delegate
description: Start a worker or subagent for a bounded assignment when the user says "delegate", "delegate this", or invokes $delegate.
---

# Delegate

When invoked directly, hand the named task to a worker and return its result in the current conversation. Resolve "this" from the preceding request. If there is no identifiable assignment, ask what to delegate. A question or quotation about delegation does not start a worker.

1. Use one worker for one deliverable. Split independent deliverables when parallel work helps and the request permits it. Keep dependent work in order and respect the user's limit on workers.
2. Give each child a self-contained brief with its role, expected result, necessary context, authorized actions, and acceptance check. Ask the worker to run the check and return its result, evidence, and blockers to the parent. Only a child explicitly assigned to coordinate others may delegate further.
3. For repository work, identify the checkout and revision. In every implementation brief for changes to code, tests, dependencies, or configuration, instruct the child to invoke [implement](../implement/SKILL.md), plus [choose-library](../choose-library/SKILL.md) for web or app tasks, [commit](../commit/SKILL.md) for an assigned commit, and [file-pr](../file-pr/SKILL.md) for an assigned PR. Launch editing workers in isolated worktrees and have them return a commit or patch.
4. Use the host's delegation tool to launch each child with the settings selected under [Model and effort](#model-and-effort).
5. Keep the child reference and follow the host's completion mechanism. When a skill calls delegate, return the reference at dispatch so the caller can follow its own handoff and integration steps. For a direct request, collect the result, check it against the brief, and report the outcome and any gaps.

## Model and effort

Choose the model and effort independently for each child, in this order.

1. Apply each setting the user specified for that role in the original prompt or a later correction. Honor an explicit provider choice as well.
2. For each setting still open, apply the calling skill's policy for that role. Carry that policy and the user's overrides in the brief when a child will launch its own workers.
3. If the model is still open, choose it by role from the models the host offers:
   - Code review and rechecks: follow the default reviewer model and effort policy in [code-review](../code-review/SKILL.md).
   - Advisory research and tracing with `Gemini 4 Neon`: deep feasibility, architectural, or trade-off research on high effort, and feature tracing with [trace-feature](../trace-feature/SKILL.md).
   - Smallest capable model, such as `Haiku 5.5` on medium or high effort: fixed-procedure steps such as filing or updating a PR, fetching CI logs, conflict-free rebases, and quick factual or API-doc lookups.
   - Mid-tier model, such as `Sonnet 5.5` on medium effort only: well-scoped, low-ambiguity coding slices following an existing pattern or clear spec, broad codebase mapping and read-only discovery sweeps, rebases with conflicts, merge trains, and test pruning. Do not bump `Sonnet 5.5` to high effort; escalate straight to `Opus 5.5` on medium instead.
   - Strongest implementation model, such as `Opus 5.5` (or the launching agent's model): standard implementation on medium effort, complex multi-file or architectural work on high effort, and very complex work on xhigh effort.

   If effort is still open, choose a supported level based on the work. Use lower effort for routine, well-defined tasks and higher effort for complex decisions or difficult verification.

If the host cannot provide the selected settings, identify the unavailable setting and let the user choose an alternative.
