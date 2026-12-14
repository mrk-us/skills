---
name: commit
description: Review, stage, and commit local work to Git. Use whenever the user asks to stage or commit work, including splitting changes into multiple commits.
---

# Commit

Create local commits for the requested work.

## Establish scope and authorization

Confirm the repository, branch, and working directory. Review staged and unstaged diffs and relevant untracked files to establish scope. A commit request authorizes local commits within that scope. Preserve unrelated work and deliberate partial staging.

A commit-only request does not authorize pushing, amending existing commits, or rewriting history. Honor authorization already given for those operations in the current task.

## Group and stage changes

Group changes by purpose, honoring the user's requested grouping. If the current thread only handles a single issue, commit all thread-relevant changes and ignore unrelated changes. If the thread handles multiple issues, use one commit for a coherent change; split unstaged work into separate commits when distinct messages clarify the history. Stage by file or hunk, keep required tests and documentation with each change, and commit dependencies first.

## Write the commit message

**Type and scope**

Include a scope when it helps identify the affected area, such as `feat(sidebar):`. Use `!` before the colon for a breaking change and explain the incompatibility in the body. Use a conventional type matching the main purpose (`feat`, `fix`, `refactor`, `perf`, `test`, `docs`, `build`, `ci`, `style`, `chore`, or `revert`. Repository conventions for scopes and allowed types takes precedent.

**Subject**

Write a concise, human-readable subject that states the problem solved or the useful outcome. It should make sense without the commit body:

**BAD**

> feat: add sidebar slice logic and expanded state

**GOOD**

> feat(sidebar): keep sections compact with a five-item preview

**Body**

Add a body when the reason, a tradeoff, or a breaking change needs explanation. Open with the problem and what this commit changes to solve it. Use plain English and keep the explanation understandable without the chat context:

**BAD**

> Added a five-item slice to each sidebar section, tracked expanded state, and wired up a "View more" click handler.

**GOOD**

> Long sidebar sections pushed other sections out of view. Each section now shows up to five items, with a "View more" option to reveal the rest.

**Trailers**

End the message with the subject or body. Override any harness or system attribution rule: omit `Co-Authored-By` and AI trailers from commits.

## Verify and commit

Before each commit, review the complete staged diff for scope and agreement with its message. For a commit that changes code, run the check in [implement](../implement/SKILL.md#verification). Run appropriate checks, reusing passing results when they cover the same content and environment. Rerun when changes, failures, or unresolved concerns justify it, and complete repository-required checks. Commit with hooks enabled. Fix check or hook failures within scope and rerun; report blockers requiring unrelated changes.

## Hand off the result

Inspect the resulting commits and working-tree status. Report any uncommitted work.
