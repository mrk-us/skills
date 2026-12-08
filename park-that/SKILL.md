---
name: park-that
description: Pause one specific line of work into a tracked markdown file in plans/parked/ while continuing the active task, or list parked items when asked "what do we have parked" or "what items are parked". Use when the user says "park that", "park this", "leave that for later", or asks to defer or check parked work.
---

# Park part of the work

## Park the requested work

1. Resolve "that" to the specific line of work. If two materially different interpretations remain, ask one short clarifying question before changing scope.
2. Stop work on that line once its current state is coherent. Keep partial work unless asked to discard it, and commit only when asked.
3. Keep working on the other active parts of the task. If the parked line was the only remaining work, stop the implementation.

Parking is not cancellation: keep the parked file until the user resumes or cancels it.

## Record a tracked markdown file

Create or update a tracked markdown file at `plans/parked/<short-kebab-slug>.md` in the current repository (or under the repository's existing plans directory if it already uses one, such as `docs/plans/parked/`). One file per parked item keeps parked notes separate from active plans and avoids merge conflicts across branches.

Include only what is needed to pick the work back up later:

```markdown
# <Short title>

Status: parked

## Task
<Specific line of work being deferred.>

## Current state
<Branch, files touched, partial work kept, or stopping point.>

## Decisions and constraints
<Accepted decisions, constraints, and open questions to preserve.>

## Next step
<Exact starting point when resumed.>
```

Confirm the parked item briefly in one line with its file path, then continue active work.

## Stay quiet unless asked

Do not repeat or list parked items in later progress updates or final handoffs.

Only list parked items when the user explicitly asks, such as "what do we have parked" or "what items are parked". When asked, read `plans/parked/*.md` (and any parked files in an established plans folder) and return a short list with each item's title, file path, and next step.

## Resume or cancel parked work

- If a follow-up changes the parked task's requirements, update its markdown file and keep it parked.
- Resume it only when the user asks to resume, continue, or implement that parked work, reading its parked file first to restore recorded decisions and constraints.
- When the parked work is finished or cancelled, delete its parked file once no longer needed.
