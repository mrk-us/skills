---
name: clean-copy
description: Prune redundant or distracting interface text when writing UI copy, deciding which labels, hints, or messages to cut or tighten, or when the user says "clean copy" or "cleanup copy". Use microcopy when explicitly drafting new product wording.
---

# Clean copy

Cut interface text that does not earn its place on screen. Most bad UI copy is not badly written; it should not exist at all. Ask **should this exist** before editing wording for tone.

## Inspect copy in context

Read every candidate string alongside the surrounding label, value, control, and state. Redundancy is invisible in isolation. Preserve product terminology, accessibility labels, and required legal or safety notices.

## Apply the four-rung ladder

Walk each string down these rungs in order. Stop at the first rung that fires and cut or rewrite.

### 1. Does this need to surface at all?

Cut copy that answers a question the user would never have asked unprompted. Answering an unasked question plants doubt instead of helping.

**BAD**

> The preview is rendered at the exact size used on your profile.

**GOOD**

> Cut the caption; let the preview speak for itself.

### 2. Does the label or caption add meaning?

Keep a caption only when the control or value is meaningless without it. Cut hints that restate the field label or button text.

**BAD**

> Retry limit: how many times we retry

**GOOD**

> Retry limit (keep bare units such as "30 seconds" when the value needs a unit)

### 3. Does it pre-empt a fixed bug or defend a design choice?

Cut copy that rules out an old bug, apologizes for normal behavior, or hedges about something that works. The fix for a bug is the fix, not a caption about the fix.

**BAD**

> Cancel upload: Always keeps the files already transferred; never wipes the folder like the old cancel did.

**GOOD**

> Cancel upload

### 4. Cut whole clauses, then delete empty shells

Cut whole clauses rather than polishing filler words. If nothing load-bearing remains, remove the prop or element (`hint`, `<p>`, tooltip) instead of leaving a stub. If a string only matters in a rare state, move it into that state rather than rendering it permanently.

## Keep load-bearing copy

Preserve copy when the user genuinely cannot act without it:

- A real consequence at the moment of choosing (under a destructive button: "Anything not yet synced is lost."). Keep the consequence; cut instructions telling the user when they are allowed to click.
- A compatibility or scope fact the UI does not otherwise show ("Works with keys issued after March; older keys need rotating first.").
- What an empty state means and the next action ("No projects yet. Create one and it will appear here.").
- Units, scale, or format on a bare value.

## Verify and hand off

When reviewing a batch without editing, list only failing strings in a flat numbered list (no horizontal dividers):

```text
1. settings-form.tsx:42, Rung 2
   Current: "Leave this blank to use the default setting for your account."
   Change: cut
```

Do not rewrite copy that passes. When editing UI directly, verify affected components still build and read cleanly in context, and summarize what was cut or rewritten.
