# Skills

Reusable agent skills for development, code review, writing, and interface design.

## Installation

```bash
bunx skills add https://github.com/mrk-us/skills
```

## Available skills

| Skill | Description |
| --- | --- |
| [add-component-reference](add-component-reference/SKILL.md) | Add self-contained UI or animation examples to the components-reference gallery, including registration and reusable agent prompts. |
| [aeo-audit](aeo-audit/SKILL.md) | Explicitly invoke to audit and improve how AI answers and coding agents surface, cite, and recommend a company, product, or developer tool. |
| [blast-radius](blast-radius/SKILL.md) | Trace what a change could break beyond the diff and verify the key safety assumption by running real code. |
| [choose-library](choose-library/SKILL.md) | Choose preferred libraries for web and app development, including UI, state, data fetching, animation, and AI. |
| [clean-copy](clean-copy/SKILL.md) | Cut redundant labels, unnecessary hints, and fixed-bug warnings when writing or reviewing interface copy. |
| [code-review](code-review/SKILL.md) | Review code, PRs, or whole repositories for actionable bugs, regressions, security issues, type-safety defects, and error-handling failures, with a deep audit mode for whole-repository or requested audits. Report all substantiated findings without editing. |
| [commit](commit/SKILL.md) | Review, group, and commit local Git changes with clear messages and relevant checks. |
| [debug-loop](debug-loop/SKILL.md) | Fix confirmed bugs and have an independent reviewer recheck the changes in a bounded loop. |
| [debug-motion](debug-motion/SKILL.md) | Diagnose and fix animations that replay, reset, jump, flash, or stutter after rerenders, polling, navigation, or tab changes, while preserving intended motion and layout. |
| [delegate](delegate/SKILL.md) | Say "delegate this" to send a task to a worker and get the result in the current conversation. |
| [distill](distill/SKILL.md) | Explicitly invoke to condense any referenced text or a new answer to what the reader needs. |
| [file-pr](file-pr/SKILL.md) | Create or update concise pull requests that explain the problem, resulting behavior, and validation. |
| [file-structure](file-structure/SKILL.md) | Organize TypeScript projects around features and actual ownership, keeping local logic nearby and sharing only where justified. |
| [find-problems](find-problems/SKILL.md) | Explicitly invoke to find repeated work and recurring problems in local and exported AI chats, then pitch distinct products with evidence and a first test. |
| [frontend-design](frontend-design/SKILL.md) | Design and build polished websites and web apps tailored to the brief, covering layout, color, typography, custom imagery, and motion. |
| [implement](implement/SKILL.md) | Complete features, bug fixes, refactors, and maintenance changes through relevant verification. |
| [laws-of-ux](laws-of-ux/SKILL.md) | Apply Laws of UX and behavioral psychology when designing, building, or reviewing interface flows and choices. |
| [microcopy](microcopy/SKILL.md) | Draft or revise interface wording and tone for buttons, errors, empty states, and every other state. |
| [new-dev-project](new-dev-project/SKILL.md) | Scaffold new apps and marketing sites in `~/Dev` with `bunx @mrk-us/create-app` and guide stack choices. |
| [orchestrate](orchestrate/SKILL.md) | Say "orchestrate" or "orchestrate this" once per main thread. Later requests reuse the orchestrator for related work or start a new one for an independent task. |
| [own-this](own-this/SKILL.md) | Finish a task end to end in one agent, deciding routine questions and reviewing the result. Say "own this and delegate" to allow workers, or "orchestrate and own this" to assign ownership to the background orchestrator. |
| [park-that](park-that/SKILL.md) | Defer a specific line of work with a clear continuation reminder while preserving the active task. |
| [playtest](playtest/SKILL.md) | Explicitly invoke to set up, exercise, and hand back a repeatable gameplay scenario. |
| [trace-feature](trace-feature/SKILL.md) | Trace one feature to its implementation and identify reusable pieces with source evidence. |
| [unslop](unslop/SKILL.md) | Remove AI-generated slop from comments, UI copy, naming, types, errors, logging, and tests when explicitly invoked or called from implement. |
| [wrap-up](wrap-up/SKILL.md) | Clean up task worktrees, branches, and local servers, and synchronize the local checkout. |
| [write-better](write-better/SKILL.md) | Draft or revise prose in a grounded narrative nonfiction style when explicitly invoked. |
