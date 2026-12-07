---
name: laws-of-ux
description: >-
  Apply Laws of UX and behavioral psychology when designing, building, or reviewing interface flows and choices. Use for choice complexity, cognitive load, grouping and hierarchy, interaction targets, feedback and loading states, progress, error recovery, or named laws such as Hick's, Fitts's, Miller's, Jakob's, or Gestalt. Not for backend-only work or visual assets with no interface behavior.
---

# Apply the Laws of UX

Use the laws as diagnostic lenses that explain likely user behavior. User research, accessibility requirements, product constraints, and direct evidence override them.

## Choose useful principles

1. Identify the user's goal, the decisions they must make, and the controls or content involved in the requested work.
2. Read the relevant sections of [the laws reference](references/laws.md). Use only the laws that explain a concrete issue or support a concrete design choice.
3. Prefer the smallest change that reduces effort, uncertainty, delay, or error while preserving required behavior and the project's existing patterns.

For ordinary implementation, one to three strong principles are usually enough.

This skill owns the behavioral rationale for an interface decision. Let narrower skills own their implementation details, including accessibility, layout, typography, color, copy, animation, and component mechanics. When another skill supplies a stricter requirement, follow it and use the relevant UX law only to explain the user impact.

## Resolve competing principles

Laws can point in different directions. More visible choices may improve discoverability while increasing cognitive load. Familiar patterns may reduce learning time while limiting a specialized workflow. Resolve those tensions in this order:

1. Preserve accessibility, safety, and task completion.
2. Follow observed user behavior and product evidence.
3. Preserve the project's established component library, design system, terminology, and interaction patterns.
4. Reduce cognitive effort and unnecessary decisions.
5. Improve salience, momentum, and memorability without manipulation.

Do not use psychological principles to hide material information, manufacture urgency, obstruct cancellation, or steer users into an option against their interests.

## Treat thresholds as prompts

Values such as `7 +/- 2` items or a `400ms` response are memorable heuristics, not universal acceptance criteria. Consider task complexity, user expertise, device, input method, frequency of use, and measured behavior before turning a reference value into a requirement.

## Verify and explain the result

Verify the affected path at the level the task authorizes, keeping a focused implementation from growing into a broad UX audit.

Explain the user effect in plain language. Name a law only when the name improves the decision.
