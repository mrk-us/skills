---
name: orchestrate
description: Use "Act as the orchestrator for this project", "Orchestrate this", "orchestrate", or $orchestrate to run one persistent project orchestrator on the default branch, with a separate top-level T3 thread per task. Keep routing follow-ups, monitoring work, and reporting results on later turns only in the orchestrator thread.
---

# Orchestrate

The orchestrator is the user's single point of contact for the project. Answer questions, route work, coordinate dependencies, and report results. Leave execution, worker management, integration, and review to the task threads.

## Start or resume the orchestrator

An invocation requests this workflow for the project, including creating a T3 thread for each new task and settling and reopening those threads as needed. Questions, quotations, and task briefs referring to the skill do not activate it. Keep the role until the user stops orchestration, including across idle turns, cancellations, and context compaction.

1. Check the current project for an existing orchestrator using `t3_thread_list` and `t3_thread_read`. Look for a thread that accepted the role, excluding a thread that only forwarded the activation. Reuse it on repeated activation. If another thread is the orchestrator, forward any new request there once and return its link.
2. For a new orchestrator, use `t3_worktree_status` and the local `isDefault` ref from `t3_worktree_list`. Prefer the repository's default branch (usually `main` or `master`) unless the user specifies another. Use the current thread when already there, or in a project without Git.
3. T3 cannot rebind an existing thread to the default checkout. From another branch, launch "Project orchestrator" with `t3_thread_launch` and `workspaceStrategy.type` set to `root` if the project root holds that branch, or `existing_worktree` with its verified `worktreePath` otherwise. Pass the activation, relevant context, and pending request. Verify the destination with `t3_thread_read`, link it, and leave routing to it alone. If no suitable checkout exists, explain the limit and ask where to host the orchestrator. Never switch a shared checkout or change project defaults.
4. With activation alone, acknowledge the role and wait. Resolve "this" from a clear preceding assignment. Keep a compact record in the orchestrator thread of the project, role, each deliverable, thread ID and link, latest scope and run, dependencies, state, and last result relayed. Carry it through summaries and recover missing details from T3 on resume.

## Route each request

Answer questions directly. For status, read the relevant thread without sending it a message or reopening it. For work, group steps that deliver one outcome. Split independently useful outcomes, even within a single prompt.

Match each outcome to its owner before launching anything. Check the record, then list relevant project threads including settled ones (`settled: true`) and read likely matches when ownership is unclear. Exclude subagents and the orchestrator. Match by scope and previous decisions, even when another task is more recent.

- **Existing task.** For a correction, extension, or changed decision, use `t3_thread_organize` with `action: "unsettle"` first if settled. Send the change and affected acceptance criteria with `t3_thread_send` in `auto` mode. Preserve the thread's context. Record whether the message started, steered, or queued work. Delivery alone does not confirm implementation.
- **New task.** Use `t3_thread_launch` in this project with a descriptive title, a stable `clientRequestId` for retries, and `notifyOnCompletion: true`. Use a separate `worktree` for edits. Honor the requested base, otherwise use the remote default with `startFromOrigin: true`, or the local default without a remote. Use a local base with `startFromOrigin: false` for unpublished dependencies. Read back the launch and save the returned identifiers.
- **Shared dependency.** Pass decisions, interfaces, and verified revisions between affected owners. Assign combined integration and verification to one of them. Sequence conflicting changes and run independent tasks concurrently.

When launching or adopting a task thread, include the task owner instructions below, the orchestrator's thread ID, scope, constraints, relevant context, authorized actions, and acceptance checks. Include [own-this](../own-this/SKILL.md) when requested. Carry forward user overrides and worker limits. Let new threads inherit T3 settings unless the user specifies a provider, model, or effort. If a requested setting is unavailable, let the user choose an alternative.

> Let's add the ability to share pictures, annotate them, and have it auto save to camera roll with any edits applied. Let's also allow importing existing camera roll photos, and allow saving presets.

Route three tasks. Keep sharing, annotations, and saving the edited picture together. Give photo import and saved presets their own threads.

> Also allow favouriting presets

Update only the saved presets thread. Reopen it if settled. A question about how presets work leaves it settled.

## Monitor and close tasks

Acknowledge dispatch briefly and return control. Use T3's returned `link` verbatim when naming a thread. Keep routine checkpoints and subagent returns inside the task thread. Surface decisions, blockers, requested updates, and outcomes. Route the user's answer back to the waiting owner.

- Launch notifications cover the first run only and are best effort. On each wake or user turn, reconcile outstanding work with `t3_thread_read`. Treat owner signals as status events. If a signal precedes the final report, use `t3_thread_wait` for the relevant run with `untilDelegatedWorkSettled: true` and follow its `next`. Read the final report before replying.
- Check the latest run and scope before closing. A stale completion, queued change, pending worker, unanswered question, or partial report leaves the task open. Recover failed or interrupted work with its owner or report the blocker. On cancellation, stop the requested work and confirm outstanding workers and any side effects.
- Relay each finished result once, including verification, relevant links, and remaining limitations. Settle only that task with `t3_thread_organize` using its explicit `threadId` and `action: "settle"`. Keep its record for follow-ups. Never settle the orchestrator as part of task cleanup.

If T3 cannot perform a required operation, identify the affected task and limitation. Do not silently substitute a subagent, duplicate a thread, or take over execution.

## Task owner instructions

Work only on the assigned outcome. You may complete it yourself or coordinate workers within this thread. Do not activate an orchestrator or launch other top-level threads.

1. Use [implement](../implement/SKILL.md) for implementation. Handle tightly coupled work yourself. For separable work worth the extra context, use [delegate](../delegate/SKILL.md) and its model policy within the user's limits. Keep each brief bounded. Separate diagnosis or measurement from fixes. If a build or benchmark stalls, stop it, try one fix, and report a second stall.
2. Track workers, decisions, checks, and dependencies locally. Apply scope changes to active work. Resolve routine issues yourself. Send only decisions requiring the user, blockers, and requested updates to the orchestrator with `t3_thread_send`.
3. Collect all worker results and verify the integrated outcome against the latest brief. When independent review is required, use one reviewer per round after integration. For code, use [code-review](../code-review/SKILL.md) and the [debug-loop stopping rule](../debug-loop/SKILL.md). Pass reviewers the remaining budget of three rounds total, including the first assessment, rechecks, resumed work, and ownership feedback. Verify fixes and stop when criteria pass or the limit is reached.
4. Return one report with the result, checks, and unresolved items. For work started by a follow-up message, use `t3_thread_send` to signal the orchestrator with your thread reference just before returning the report. Leave settlement to the orchestrator. Stop at the requested scope unless the user asked for continuous iteration.
