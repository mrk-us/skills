---
name: delegate
description: Start a worker or subagent for a bounded assignment when the user says "delegate", "delegate this", or invokes $delegate. Orchestrate and own-this also use this skill to dispatch children.
---

# Delegate

When invoked directly, hand the named task to a worker and return its result in the current conversation. Resolve "this" from the preceding request. If there is no identifiable assignment, ask what to delegate. A question or quotation about delegation does not start a worker.

1. Use one worker for one deliverable. Split independent deliverables when parallel work helps and the request permits it. Keep dependent work in order and respect the user's limit on workers.
2. Give each child a self-contained brief with its role, expected result, necessary context, authorized actions, and acceptance check. Ask the worker to run the check and return its result, evidence, and blockers to the parent. Only a child explicitly assigned to coordinate others may delegate further.
3. For repository work, identify the checkout and revision. Include [implement](../implement/SKILL.md) for changes to code, tests, dependencies, or configuration, [commit](../commit/SKILL.md) for an assigned commit, and [file-pr](../file-pr/SKILL.md) for an assigned PR. Launch editing workers in isolated worktrees and have them return a commit or patch.
4. Use the host's delegation tool. Apply the user's provider, model, and effort choices to the roles they name, then any defaults supplied by the calling skill. Otherwise inherit the host defaults. If a requested setting is unavailable, let the user choose an alternative.
5. Keep the child reference and follow the host's completion mechanism. When a skill calls delegate, return the reference at dispatch so the caller can follow its own handoff and integration steps. For a direct request, collect the result, check it against the brief, and report the outcome and any gaps.
