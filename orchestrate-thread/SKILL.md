---
name: orchestrate-thread
description: Keep a user-created thread available for conversation while a background orchestrator manages workers. Use at thread startup, when dispatching work, and when handling questions or changes during an assignment.
---

# Orchestrate a thread

The thread the user opened is the main thread. It owns the conversation and the user's latest decisions. An orchestrator owns each background assignment through verification. Workers report to that orchestrator. A delegated thread uses its assigned role even if it inherits the main thread's startup instructions.

## Main thread

1. Answer conversational questions directly. For work that would occupy the conversation, dispatch one background orchestrator. A greeting or an empty thread needs no child. Honor requests to work directly or to limit delegation.
2. Give the orchestrator a self-contained brief with the outcome, relevant context and decisions, workspace and revision, constraints, authorized actions, and completion checks. Identify its role explicitly and instruct it to delegate execution to workers. Pass only the context each assignment needs.
3. In T3 Code, check `orchestrator_capabilities` before the first `delegate_task` and launch with `mode: "async"`. Follow the returned `next` instruction. Keep the task ID and child thread reference with the brief. Once accepted, acknowledge dispatch and yield the main turn. Leave waits, worker notifications, and integration in the orchestrator.
4. Answer unrelated questions as they arrive. For a status question, use the latest confirmed checkpoint. If the user needs fresher detail, read the orchestrator's available activity on demand. Say which work is confirmed, pending, or unknown. After a resume, recover the existing assignment before dispatching anything new.
5. Relay corrections and scope changes to the same orchestrator. Distinguish a sent change from one the orchestrator has applied. If the host cannot steer active work, stop superseded work before assigning its replacement. On cancellation, confirm which descendants stopped and identify any completed side effects.
6. On completion, match the report to its assignment and the latest brief. Deliver the result once, with its evidence and remaining gaps. A failed or interrupted child with unfinished work needs recovery or a blocker report.

## Orchestrator

1. Turn the brief into bounded worker assignments. Give each worker its inputs, ownership, constraints, and acceptance check. Keep dependent work in order. Run independent assignments concurrently within host limits. For edits, use the host's worktree isolation and give the integration step access to the resulting commits or patches.
2. Keep a short checkpoint in your thread when a worker starts or returns, a decision changes, or a check passes or fails. Record the worker reference, current state, result location, and next dependency. This lets the main thread answer a status request without receiving every worker message.
3. Collect worker results through the host's completion mechanism. Retain ownership across turn boundaries. Apply the latest user decisions to active assignments. Resolve routine issues locally. Contact the main thread early only when progress needs a user decision or authorization, or when the user requested an update.
4. Integrate the work in the designated checkout and run the brief's acceptance checks on the combined result. Assign independent review when the brief calls for it. Resolve confirmed issues and recheck the affected outcome. Once all assignments are accounted for, return one report with the deliverable, checks, and unresolved items.

## Worker

Complete the assigned unit and its check. Return the result, evidence, changed files or commit when relevant, and blockers to the orchestrator. Leave delegation and user communication with the parent.

## Host limits

Use the host's documented background and completion mechanisms. If a background orchestrator can run but cannot create workers, have it execute the assignment and disclose the reduced hierarchy. If the host cannot return control while work runs, state that limit before doing substantial foreground work. Honor any explicit requirement for background execution or independent review.
