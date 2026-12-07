---
name: microcopy
description: Draft or revise interface wording, such as button labels, error messages, empty states, and tone across every state. Use clean-copy to decide which existing text to cut.
---

# Microcopy

Treat the interface as a conversation. Give people the information they need at the moment they need it, in language that fits the product and helps them act with confidence. Draws on Kinneret Yifrah's *Microcopy: The Complete Guide*.

## Work from context

Before drafting, inspect the requested flow and nearby interface copy. Establish:

- what the person is trying to achieve;
- what action the product needs from them;
- what they may not know, trust, understand, or remember at this point;
- what changes after the action, including cost, commitment, privacy, timing, and reversibility;
- which product terms, voice rules, localization conventions, and interaction patterns already exist.

Use product research, support language, and users' own words when available. Never invent research, benefits, social proof, policies, or product behavior. When evidence is thin, preserve established terminology and use a clear, neutral voice.

For voice, tone, conversational style, audience, persuasion, or a product without an established content system, read [references/voice-and-motivation.md](references/voice-and-motivation.md).

## Shape the interaction

Map the relevant moment before polishing individual strings:

1. **Before:** Set expectations, explain value, answer likely concerns, and prevent foreseeable mistakes.
2. **During:** Use clear labels and nearby guidance so the person can complete the task without remembering hidden instructions.
3. **After:** Confirm what happened, explain what comes next, and provide recovery when the outcome differs from what they expected.

Prefer an interface change when copy is compensating for a confusing control or avoidable constraint. Use [clean-copy](../clean-copy/SKILL.md) to decide whether a string should exist. During focused tasks, clarity and completion take priority over personality.

Write for the person, not the system, with concrete verbs and the fewest words that preserve meaning.

For component and state-specific guidance, read [references/interface-patterns.md](references/interface-patterns.md) only for the patterns in scope.

## Put copy where the decision happens

- Place essential guidance beside the control, field, or decision it affects.
- Keep labels, rules, and other information required for success visible while the person enters or reviews a value. A disappearing placeholder cannot carry a label, requirement, or format rule.
- State consequences before consequential actions. Name the exact action on its control.
- Explain unfamiliar terms, controls, and requested information where the question arises.
- Use progressive disclosure for secondary detail.
- Let routine controls use familiar labels. Spend richer copy on uncertain, high-value, or high-risk moments.

For a button that deletes a project:

**BAD**

> Continue

**GOOD**

> Delete project

For friction analysis, preventive copy, complex systems, and implementation checks, read [references/friction-and-systems.md](references/friction-and-systems.md).

## Preserve agency and trust

Motivate with relevant value and honest reassurance. Invite action instead of pressuring it. Make refusal, cancellation, and reversal understandable. Humor earns a place only when it fits the product, the meaning remains immediate, and the person is not under stress.

Never shame refusal, play on fear, hide a consequence, disguise an ad, create false scarcity or urgency, or make the unwanted choice harder to understand. In errors, security, payments, privacy, data loss, health, and urgent situations, be calm, literal, and free of wit.

## Verify and hand off

When implementing, keep microcopy changes within the requested UI scope. Preserve the product's source of truth for terminology and translations. Cover every state in the [state model](references/friction-and-systems.md#cover-the-state-model) that the component can enter, rather than treating the happy path as the whole interaction.

Before finishing, confirm that every changed string:

- tells the truth about the product and the resulting state;
- answers the question a person is likely to have there;
- uses the same terms as the rest of the flow;
- is understandable without internal or technical context;
- appears early enough to guide the decision or prevent the error;
- passes the [implemented-copy checks](references/friction-and-systems.md#verify-implemented-copy) in every changed state you can inspect.

When drafting, provide final, implementation-ready strings grouped by screen, component, or state. Include placement or trigger notes only when needed to make the copy unambiguous. Offer variants only when they represent a real tone or product decision.

When reviewing, report each actionable issue with its location, current copy, proposed replacement, and the user consequence. Consolidate repeated issues. Separate verified behavior from checks that were not run.
