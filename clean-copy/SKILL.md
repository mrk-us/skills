---
name: clean-copy
description: Cut or tighten interface text that does not earn its place. Use when writing UI copy, deciding which labels, hints, or messages to cut, or when the user says "clean copy" or "cleanup copy"; use microcopy to draft new wording.
---

# Clean copy

Cut interface text that does not earn its place on screen. Ask **should this exist** before editing wording for tone. [Microcopy](../microcopy/SKILL.md) owns drafting, state coverage, voice, and ethics.

## Inspect copy in context

Read every candidate string alongside the surrounding label, value, control, and state. Redundancy is invisible in isolation.

## Apply the four-rung ladder

Test each string against rungs 1 to 3 in order and stop at the first that fires. Then make the cut or rewrite as rung 4 describes.

### 1. Does this need to surface at all?

Cut copy that answers a question the user would never have asked unprompted, and let the UI speak for itself. Answering an unasked question plants doubt instead of helping.

**BAD**

> The preview is rendered at the exact size used on your profile.

**GOOD**

> (no caption)

### 2. Does the label or caption add meaning?

Keep a caption only when the control or value is meaningless without it. Cut hints that restate the field label or button text.

**BAD**

> Retry limit: how many times we retry

**GOOD**

> Retry limit

### 3. Does it pre-empt a fixed bug or defend a design choice?

Cut copy that rules out an old bug, apologizes for normal behavior, or hedges about something that works.

**BAD**

> Cancel upload: Always keeps the files already transferred; never wipes the folder like the old cancel did.

**GOOD**

> Cancel upload

### 4. Cut whole clauses, then delete empty shells

Cut whole clauses rather than polishing filler words. If nothing load-bearing remains, remove the prop or element (`hint`, `<p>`, tooltip) instead of leaving a stub. If a string only matters in a rare state, move it into that state rather than rendering it permanently.

## Keep load-bearing copy

Preserve product terminology, accessibility labels, and required legal or safety notices. Also preserve copy the user genuinely cannot act without:

- State copy that microcopy's [state model](../microcopy/references/friction-and-systems.md#cover-the-state-model) requires, such as a destructive consequence ("Anything not yet synced is lost.") or an empty state's next action ("No projects yet. Create one and it will appear here."). Cut instructions telling the user when they are allowed to click.
- A compatibility or scope fact the UI does not otherwise show ("Works with keys issued after March; older keys need rotating first.").
- Units, scale, or format on a bare value, such as "30 seconds".

## Verify and hand off

When reviewing a batch without editing, list only failing strings in a flat numbered list:

```text
1. settings-form.tsx:42, Rung 2
   Current: "Leave this blank to use the default setting for your account."
   Change: cut
```

Leave passing copy unchanged. When editing UI directly, verify affected components still build and read cleanly in context, and summarize what was cut or rewritten.
