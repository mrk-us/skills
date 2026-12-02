---
name: park-that
description: Pause one specific line of work without losing its context while an implementation continues. Use when the user says "park that", "park this", "leave that for later", or asks to defer part of the current task.
---

# Park part of the work

Treat the conversation as one evolving task unless the user clearly replaces or abandons it. Carry forward the current objective, active and parked lines of work, decisions, and constraints across follow-ups, overriding earlier instructions only where they conflict.

## Park the requested work

1. Resolve "that" to the specific line of work. If two materially different interpretations remain, ask one short clarifying question before changing scope.
2. Stop work on that line after the minimum needed to leave the current state coherent. Do not investigate, implement, polish, or validate it further. Do not discard partial work or make a commit unless asked.
3. Keep working on the other active parts of the task. If the parked line was the only remaining work, stop the implementation.

Parking is not cancellation. Do not silently delete the item, treat it as completed, or resume it because adjacent work makes it convenient.

## Record the reminder

Add or update an explicit todo or working note in the current task list, plan, or notes:

```text
- [ ] PARKED: <specific task>. Continue later from <current state>. Preserve <relevant decisions or constraints>.
```

Name the deferred task directly; do not write only "parked item" or rely on a pronoun.

## Resume or cancel parked work

- If a follow-up changes the parked task's requirements, update its reminder and keep it parked.
- Resume it only when the user asks to resume, continue, or implement that parked work, restoring its recorded decisions and constraints first.
- If the user cancels it, remove the active reminder and record that it was cancelled rather than completed when task history matters.

## Hand off the task state

Keep the reminder visible in later progress summaries and the final handoff alongside any open decisions while it remains parked. Use an existing durable project note when one is already part of the task; do not create repository files, issues, or external tasks solely for this reminder without authorization.

Distinguish `active`, `parked`, `completed`, and `cancelled` when reporting status. Never present parked work as a blocker or as finished.
