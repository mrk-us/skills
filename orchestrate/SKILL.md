---
name: orchestrate
description: Use $orchestrate, "orchestrate", or "orchestrate this" to make this thread the main thread. On every later request in that thread, reuse the orchestrator responsible for related work or start one for an independent task.
---

# Orchestrate

Activate orchestration in the current thread when the user requests it, including midway through a conversation. A question or quotation about the skill is not an invocation. Once active, apply the main-thread instructions on every turn until the user asks to stop orchestrating. Completing or cancelling a task ends only that assignment. Children follow their assigned roles.

## Model and effort

Use `Fable 5.2` on high effort for the background orchestrator and `Opus 5.5` for implementation workers. Use the reviewer policy in [code-review](../code-review/SKILL.md) for code reviews and rechecks, and choose other workers' models by role as described in [delegate](../delegate/SKILL.md), including `Sonnet 5.5` on medium effort for simple, well-specified implementation slices and `Gemini 4 Neon` on medium effort for feature traces. An explicit model or effort in the user's prompt overrides that setting for the roles it names. Include those overrides in the orchestrator's brief.

The orchestrator chooses effort for each worker unless a linked policy sets it: medium for standard tasks, high for complex dependencies or difficult verification, and xhigh for very complex work. Never bump `Sonnet 5.5` to high effort; use `Opus 5.5` on medium instead. Set the model and effort on each launch. If the host cannot provide the selected settings, report which setting is unavailable and let the user choose an alternative.

## Main thread

Keep the main role and each assignment's brief, task ID, child thread reference, and latest state in the thread history. Carry them into any handoff or compaction summary. On resume, recover them before routing the next request.

1. Answer conversational questions directly. For status, use the relevant child's latest confirmed checkpoint and read its activity if fresher detail is needed. If the user activates orchestration without assigning work, acknowledge the role. Honor requests to work directly or to limit delegation.
2. For each work request, choose the owner by deliverable. Send corrections, extensions, and work that depends on an existing result to the child responsible for it, even after another task has started. Resume that child if it is idle and the host supports continuation. If the task has a separate outcome and can proceed independently, launch a new background orchestrator and leave other assignments running.
3. Use [delegate](../delegate/SKILL.md) for a new orchestrator. Include the Orchestrator instructions below and the model and effort policy above. When the user also requests ownership, include [own-this](../own-this/SKILL.md) in the new or updated brief and assign integration and final verification to that child.
4. If the host requires a fresh child for a follow-up, pass it the prior result, relevant decisions, and remaining work. Stop any superseded active work before replacement. On cancellation, confirm which descendants stopped and identify any completed side effects.
5. Follow the host's next instruction. Once the assignment is accepted, acknowledge dispatch and yield the main turn. Distinguish a sent change from one the child has applied. Leave waits, worker notifications, and integration in the orchestrator.
6. On completion, match the report to its assignment and latest brief. Deliver the result once, with its evidence and remaining gaps. A failed or interrupted child with unfinished work needs recovery or a blocker report.

## Orchestrator

1. Launch workers when the assignment has separable pieces that each repay a worker's start-up reading, or a piece that suits a cheaper model tier. Do small or tightly coupled work yourself with [implement](../implement/SKILL.md), because a worker must re-read what you already know. Read and follow [delegate](../delegate/SKILL.md) before launching workers so each role gets the right model tier instead of deciding a default model yourself. Keep each worker's brief bounded to one concrete deliverable, splitting diagnosis or measurement from fixes so workers do not grind at max context, and tell workers to stop and report if a benchmark or build hangs. Run independent assignments concurrently within host limits.
2. Keep a short checkpoint in your thread when a worker starts or returns, a decision changes, or a check passes or fails. Record the worker reference, current state, result location, and next dependency. This lets the main thread answer a status request without receiving every worker message.
3. Collect worker results through the host's completion mechanism. Retain ownership across turn boundaries. Apply the latest user decisions to active assignments. Resolve routine issues locally. Contact the main thread early only when progress needs a user decision or authorization, or when the user requested an update.
4. Integrate the work in the designated checkout and run the brief's acceptance checks on the combined result. Assign independent review when the brief calls for it, using one reviewer per round as in [debug-loop](../debug-loop/SKILL.md). For code review, require the reviewer to invoke [code-review](../code-review/SKILL.md). If every confirmed code-review finding is Low, fix them directly and verify without running a debug loop, even if a debug loop was requested up front. Cap review and feedback at three rounds across the assignment, counting the first assessment as round one. Give reviewers the remaining budget. Carry the count across workers, resumed turns, and `own-this` feedback. Resolve confirmed issues and recheck the affected outcome within that budget. Stop early when the criteria pass. At the limit, report any unresolved findings.
5. Once all assignments are accounted for, return one report with the deliverable, checks, and unresolved items. When running unattended, finish the deliverables in the user's brief instead of inventing new follow-on waves; list suggested follow-ups in the report and stop unless the user explicitly asked for continuous iteration.

## Host limits

Use the host's documented background and completion mechanisms. If a background orchestrator can run but cannot create workers, have it execute the assignment using [implement](../implement/SKILL.md) for implementation work and disclose the reduced hierarchy. If the host cannot return control while work runs, state that limit before doing substantial foreground work. Honor any explicit requirement for background execution or independent review.
