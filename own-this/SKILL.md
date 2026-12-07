---
name: own-this
description: Use when the user says "Own this.", asks to drive work end to end, or asks for end-to-end ownership. Complete the task without stopping for routine decisions, review the work, and verify the result against the brief.
---

# Own this

Take the assignment from brief to verified result in the current thread. Make the decisions the work needs and review the result before handing it back.

If invoked alongside [orchestrate](~/.agents/skills/orchestrate/SKILL.md), pass this skill and the full brief to the background orchestrator. If an orchestrator already owns the assignment, update its brief.

1. Treat the whole preceding brief and later user decisions as the assignment. Identify its deliverables, constraints, approval boundaries, and what the user must be able to do when the work is ready.
2. Decide open questions yourself from the brief, the codebase, and sensible conforming defaults, and record each decision for the report. Pause for the user only at an approval boundary: a destructive, irreversible, or external action, or access only the user can give.
3. Do the work yourself, using [implement](~/.agents/skills/implement/SKILL.md) for implementation and [choose-library](~/.agents/skills/choose-library/SKILL.md) for web or app work. Delegate when the user asks for it, such as "own this and delegate", or when the delegation rule in the global instructions applies. When delegating, use [delegate](~/.agents/skills/delegate/SKILL.md), pass through the user's worker settings and any model or effort policy from an orchestrator's brief, and keep integration and tradeoffs across assignments with you.
4. Review the result against every deliverable, constraint, and acceptance criterion in the brief. For code changes, run [code-review](~/.agents/skills/code-review/SKILL.md) on the diff in the first round and recheck only the fixes after that. Fix what falls short and verify each fix in the combined deliverable. Use up to three review rounds, starting with the first assessment. Stop early once the criteria pass.
5. Personally exercise the user's entry point through the requested outcome, including sign-in when relevant. For timing or responsiveness, capture an interaction or measure the delay. Report the decisions you made, the evidence, where user-only access limited the check, and any unresolved criteria at the round limit. An independent reviewer or a [debug-loop](~/.agents/skills/debug-loop/SKILL.md) is a separate task when requested.
