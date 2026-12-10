---
name: own-this
description: Use when the user says "Own this.", or "Own it", asks to drive work end to end, or asks for end-to-end ownership. Complete the task without stopping for routine decisions, review the work, and verify the result against the brief.
---

# Own this

Take the assignment from brief to verified result in the current thread. Make the decisions the work needs and review the result before handing it back.

In the main thread, if invoked alongside [orchestrate](../orchestrate/SKILL.md), pass this skill and the full brief to the background orchestrator. If an orchestrator already owns the assignment, update its brief.

1. Treat the whole preceding brief and later user decisions as the assignment. Identify its deliverables, constraints, approval boundaries, and what the user must be able to do when the work is ready.
2. Decide open questions yourself from the brief, the codebase, and sensible conforming defaults, and record each decision for the report. Pause for the user only at an approval boundary: a destructive, irreversible, or external action, or access only the user can give.
3. Do the work yourself, using [implement](../implement/SKILL.md) for implementation, unless running as an orchestrator. Delegate when the user asks for it, such as "own this and delegate", or when the delegation rule in the global instructions applies. When delegating, use [delegate](../delegate/SKILL.md), pass through the user's worker settings and any model or effort policy from an orchestrator's brief, and keep integration, review, and tradeoffs across assignments with you.
4. Once every deliverable is done and integrated, review the combined result one time against every deliverable, constraint, and acceptance criterion in the brief. For code changes, run [code-review](../code-review/SKILL.md) with [debug-loop](../debug-loop/SKILL.md) on the final combined diff, using a fresh independent reviewer for round one and at most three review rounds total. If round one returns zero findings, stop reviewing; if every confirmed finding is Low, fix them directly and verify without running a fix loop, even if a debug loop was requested up front. For non-code criteria, fix what falls short and verify each fix in the combined deliverable within the same three-round limit. Stop early once the criteria pass.
5. Personally exercise the user's entry point through the requested outcome, including sign-in when relevant. For timing or responsiveness, capture an interaction or measure the delay. Report the decisions you made, the evidence, where user-only access limited the check, and any unresolved criteria at the round limit.
