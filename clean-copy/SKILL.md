---
name: clean-copy
description: Prune redundant or distracting interface text when deciding which labels, hints, or messages to cut or tighten. Use for cutting unnecessary UI copy; use microcopy when explicitly drafting new product wording.
---

# Clean copy

Most bad copy is not badly written; it is copy that should not be on the screen. Editing it for tone just makes the wrong thing read better. The first question is never "how should this be phrased", it is **should this exist**.

## The ladder

Walk a string down these rungs in order. Stop at the first one that fires and delete.

### 1. Does this need to surface at all?

Is the thing being described something the user would ever have wondered about unprompted? If they would never have thought to ask, you are not answering a question; you are planting one. Nobody opens an avatar cropper wondering whether the circle is a true circle. A caption reading "the preview is rendered at the exact size used on your profile" makes them wonder whether it might not be.

### 2. Does the label need to exist?

A caption earns its place only when the value is meaningless without it. If the label, field, or value beside it already says the thing, the caption is noise. A field labeled "Retry limit" does not need "how many times we retry" beneath it. A bare "30" does need "seconds" beside it, so that one stays.

### 3. Is it pre-empting something the user would never have had to consider?

The tell is copy that rules out a failure rather than describing behavior:

> Cancel upload
> _Always keeps the files already transferred; never wipes the folder like the old cancel did._

That second clause exists because of a bug. The user does not know about the bug, does not share your memory of fixing it, and now has a worry they arrived without. **The fix for a fixed bug is the fix, not a caption about the fix.** The same applies to copy defending a design decision or hedging about something that simply works, such as "this may look slow but it is not" or "don't worry if the count seems off for a moment".

### 4. Rewrite to remove the offending part, or delete the element

Do not preserve a hint just because there was a hint there. Remove an empty `hint` prop from the component; delete an explanatory `<p>` rather than shortening it to a stub.

## What survives

Copy stays when the user genuinely cannot act without it:

- A real consequence at the moment of choosing. Under a destructive button: _"Anything not yet synced is lost."_ They need it before they click, and they cannot infer it.
- A compatibility or scope fact they cannot see. _"Works with keys issued after March; older keys need rotating first."_ The checkbox alone does not tell them whether it applies to them.
- What a blank state means and what to do next. _"No projects yet. Create one and it will appear here."_
- Units, scale, or format on a bare value.

Keep the first example to one sentence. Had it continued _"only use this when a sync is stuck"_, that half would go: it instructs the user on when they are allowed to press a button they can already see. Keep the consequence and cut the permission slip.

## Working style and handoff

- Read the string next to what is actually on screen around it: the label, value, and button. Redundancy is invisible when you read the string alone.
- Cut whole clauses, not words. Tightening "Leave this blank to use the default setting for your account" into "Leave blank for the default" is a smaller win than noticing which half of a two-sentence hint is doing no work.
- If a string is load-bearing only in a rare state, move it into that state rather than keeping it permanently on the page.
- When reviewing a batch, report each failing string as `file:line`, current string, `cut` or rewrite, and which rung it failed. Do not rewrite copy that passes.
- When editing UI directly, verify the affected components still build and read cleanly in context, and summarize what was cut or rewritten.
