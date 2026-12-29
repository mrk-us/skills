---
name: delegate
description: Start a worker or subagent for a bounded assignment when the user says "delegate", "delegate this", or invokes $delegate.
---

# Delegate

When acting as the [project orchestrator](../orchestrate/SKILL.md), route the request to its task thread and pass along the request for workers. Only the task owner launches and collects those workers.

When invoked directly, hand the named task to a worker and return its result in the current conversation. Resolve "this" from the preceding request. If there is no identifiable assignment, ask what to delegate. A question or quotation about delegation does not start a worker.

1. Use one worker for one deliverable. Split independent deliverables when parallel work helps and the request permits it. Keep dependent work in order and respect the user's limit on workers.
2. Give each child a self-contained brief with its role, expected result, necessary context, authorized actions, and acceptance check. Ask the worker to run the check and return its result, evidence, and blockers to the parent. State that the parent reviews the combined result once, so the worker finishes at its acceptance check. Only a child explicitly assigned to coordinate others may delegate further.
3. For repository work, identify the checkout and revision. In every implementation brief for changes to code, tests, dependencies, or configuration, instruct the child to invoke [implement](../implement/SKILL.md), [commit](../commit/SKILL.md) for an assigned commit, and [file-pr](../file-pr/SKILL.md) for an assigned PR. Launch editing workers in isolated worktrees and have them return a commit or patch.
4. Use the host's delegation tool to launch each child with the settings selected under `Model and effort`.
5. Keep the child reference and follow the host's completion mechanism. When a skill calls delegate, return the reference at dispatch so the caller can follow its own handoff and integration steps. For a direct request, collect the result, check it against the brief, and report the outcome and any gaps.

## Model and effort

Choose the model and effort independently for each child, in this order.

1. Apply each setting the user specified for that role in the original prompt or a later correction. Honor an explicit provider choice as well.
2. For each setting still open, apply the calling skill's policy for that role. Carry that policy and the user's overrides in the brief when a child will launch its own workers.
3. For each setting still open, use the role's row in the [model table](references/model-tiers.md). Set the model and effort on every launch: a worker launched without them inherits yours.

If the host cannot provide the selected settings, identify the unavailable setting and let the user choose an alternative.
