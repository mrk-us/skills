---
name: park-that
description: Pause one specific line of work without losing its context while an implementation continues. Use when the user says "park that", "park this", "leave that for later", or asks to defer part of the current task.
---

# Park part of the work

## Park the requested work

1. Resolve "that" to the specific line of work. If two materially different interpretations remain, ask one short clarifying question before changing scope.
2. Stop work on that line once its current state is coherent. Keep partial work unless asked to discard it, and commit only when asked.
3. Keep working on the other active parts of the task. If the parked line was the only remaining work, stop the implementation.

Parking is not cancellation: keep the item until the user cancels it.

## Record the reminder

Add or update an explicit todo or working note in the current task list, plan, or notes:

```text
- [ ] PARKED: <specific task>. Continue later from <current state>. Preserve <relevant decisions or constraints>.
```

## Resume or cancel parked work

- If a follow-up changes the parked task's requirements, update its reminder and keep it parked.
- Resume it only when the user asks to resume, continue, or implement that parked work, restoring its recorded decisions and constraints first.
- If the user cancels it, remove the active reminder and record that it was cancelled rather than completed when task history matters.

## Hand off the task state

Keep the reminder visible in later progress summaries and the final handoff alongside any open decisions while it remains parked. Use an existing durable project note when one is already part of the task; create repository files, issues, or external tasks for this reminder only with authorization.

Distinguish `active`, `parked`, `completed`, and `cancelled` when reporting status. Never present parked work as a blocker or as finished.
