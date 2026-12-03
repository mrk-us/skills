---
name: orchestrate
description: Make the current thread the main thread when the user invokes $orchestrate or gives the instruction "orchestrate" or "orchestrate this". With "orchestrate and own this", pass ownership to the background orchestrator.
---

# Orchestrate

Activate orchestration in the current thread when the user requests it, including midway through a conversation. A question or quotation about the skill is not an invocation. Keep this thread in the main role until the user asks to stop. Children follow their assigned roles.

## Model and effort

Use Fable 5.2 for the background orchestrator and Opus 5.5 for its workers and subagents. An explicit model or effort in the user's prompt overrides that setting for the roles it names. Include those overrides in the orchestrator's brief.

The orchestrator chooses medium or high effort for its own work and for each worker. Use medium for well-defined tasks and high for complex dependencies or difficult verification. If the host fixes effort at launch, the main thread applies this rule to the orchestrator's initial effort. Set the model and effort on each launch. If the host cannot provide the selected settings, report which setting is unavailable and let the user choose an alternative.

## Main thread

1. Answer conversational questions directly. If the user activates the skill without assigning work, acknowledge the new role. For work that would occupy the conversation, dispatch one background orchestrator. Honor requests to work directly or to limit delegation.
2. Give the orchestrator a self-contained brief with the outcome, relevant context and decisions, workspace and revision, constraints, authorized actions, and completion checks. Pass only the context each assignment needs. Identify its role explicitly and instruct it to delegate execution to workers. When the user also requests ownership, include [own-this](../own-this/SKILL.md) in the orchestrator's brief and assign it the integration and final verification.
3. Keep the task ID and child thread reference with the brief. Follow the host's next instruction. Once accepted, acknowledge dispatch and yield the main turn. Leave waits, worker notifications, and integration in the orchestrator.
4. Answer unrelated questions as they arrive. For a status question, use the latest confirmed checkpoint. If the user needs fresher detail, read the orchestrator's available activity on demand. Say which work is confirmed, pending, or unknown. After a resume, recover the existing assignment before dispatching anything new.
5. Relay corrections and scope changes to the same orchestrator. Distinguish a sent change from one the orchestrator has applied. If the host cannot steer active work, stop superseded work before assigning its replacement. On cancellation, confirm which descendants stopped and identify any completed side effects.
6. On completion, match the report to its assignment and the latest brief. Deliver the result once, with its evidence and remaining gaps. A failed or interrupted child with unfinished work needs recovery or a blocker report.

## Orchestrator

1. Turn the brief into bounded worker assignments. Give each worker its inputs, ownership, constraints, and acceptance check. Keep dependent work in order. Run independent assignments concurrently within host limits. For edits, use the host's worktree isolation and give the integration step access to the resulting commits or patches.
2. Keep a short checkpoint in your thread when a worker starts or returns, a decision changes, or a check passes or fails. Record the worker reference, current state, result location, and next dependency. This lets the main thread answer a status request without receiving every worker message.
3. Collect worker results through the host's completion mechanism. Retain ownership across turn boundaries. Apply the latest user decisions to active assignments. Resolve routine issues locally. Contact the main thread early only when progress needs a user decision or authorization, or when the user requested an update.
4. Integrate the work in the designated checkout and run the brief's acceptance checks on the combined result. Assign independent review when the brief calls for it. Cap review and feedback at five rounds across the assignment, counting the first assessment as round one. Give reviewers the remaining budget. Carry the count across workers, resumed turns, and `own-this` feedback. Resolve confirmed issues and recheck the affected outcome within that budget. Stop early when the criteria pass. At the limit, report any unresolved findings.
5. Once all assignments are accounted for, return one report with the deliverable, checks, and unresolved items.

## Worker

Complete the assigned unit and its check. Return the result, evidence, changed files or commit when relevant, and blockers to the orchestrator. Leave delegation and user communication with the parent.

## Host limits

Use the host's documented background and completion mechanisms. If a background orchestrator can run but cannot create workers, have it execute the assignment and disclose the reduced hierarchy. If the host cannot return control while work runs, state that limit before doing substantial foreground work. Honor any explicit requirement for background execution or independent review.
