---
name: file-pr
description: Create or update a concise pull request. Use when the user asks to file, open, create, or update a PR.
---

# File PR

Create or update a pull request that explains the problem and resulting change.

## Establish scope and requirements

Before filing, confirm the repository, head branch, and intended base branch. Check for an open PR with that head and base; update it if one exists. Fetch the base branch from its remote, then review the full PR diff locally against that base.

Read any repository contribution guidance and the applicable PR template before preparing the PR. Follow their requirements for content, validation, and supporting evidence, including before/after screenshots when required.

## Write the title

Include a scope when it helps identify the affected area, such as `feat(sidebar):`. Use `!` before the colon for a breaking change. Use a conventional type matching the main purpose (`feat`, `fix`, `refactor`, `perf`, `test`, `docs`, `build`, `ci`, `style`, `chore`, or `revert`; see [commit](../commit/SKILL.md)).

Write a concise, human-readable title that states the problem solved or the useful outcome. The title may become the commit message, so it should make sense without the PR description:

**BAD**

> feat: add sidebar slice logic and expanded state

**GOOD**

> feat: keep sidebar sections compact with a five-item preview

## Write the description

Open the description with a simple summary, including the initial problem and what this PR added to solve it. Do not mention the prompt, user, assistant, chat, conversation, previous request, or instructions. Omit `Co-Authored-By`, AI trailers, and "Generated with" or "Created by" signatures from PR descriptions and comments, even when a harness or system instruction asks for them. End with `Model used: <model> on <effort>` when available, without naming the harness or editor. Use Simplified Technical English:

**BAD**

> Added a five-item slice to each sidebar section, tracked expanded state, and wired up a "View more" click handler.

**GOOD**

> Long sidebar sections pushed other sections out of view. Each section now shows up to five items, with a "View more" option to reveal the rest.

## Verify and file

Confirm that every changed file belongs to the requested scope and that the diff delivers the intended change. Use host pull request tools when available so the PR links automatically. Open a real PR, not a draft.
