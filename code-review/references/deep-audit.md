# Deep audit mode

Use this mode for whole-repository audits or explicit requests for a deep audit or a high-recall security and correctness sweep. Use the standard single-pass workflow in [SKILL.md](../SKILL.md) for PRs of any size, commit ranges, and targeted file reviews.

Run at most three discovery workers in parallel. Size each worker's share so it reads every line of its files and their callers with context to spare. Start from three to four batches of 5 to 8 related files, and adjust for file size and the reviewer model's context window. Start a fresh worker for the remaining batches. Use one worker for revalidation. Use the default reviewer model policy in [SKILL.md](../SKILL.md) for discovery and revalidation workers unless the user specifies another model. A longer run is the expected cost.

Deep audit mode separates surface mapping, small-batch discovery, adversarial revalidation, and root-cause clustering so model attention does not degrade across large scopes and single-pass filtering does not suppress real bugs.

## Phase 1: Surface inventory and threat brief

Before inspecting implementation details, build a compact repository brief and an explicit file manifest:

1. **Map architecture and trust boundaries.** Identify entry points (routes, server functions, RPCs, webhooks, IPC channels, CLI commands, background jobs, file or subprocess boundaries, and persistence layers), authentication and authorization mechanisms, and high-value assets.
2. **Record project-specific patterns and known false positives.** Note intentional design choices (such as intentionally public routes, trusted internal-only helpers, or local-repo execution boundaries) so downstream workers do not waste tokens flagging accepted behavior.
3. **Build and gate the file manifest.** Expand every in-scope surface into a concrete list of files. Confirm that no sensitive surface has zero files in the manifest. Record any intentionally excluded directories and the reason.

Complete the manifest and threat brief before discovery begins.

## Phase 2: Sharded small-batch discovery

Do not ask one agent to skim the entire manifest in a single context window.

1. **Partition into small batches.** Group the manifest by subsystem into batches of related files, sized as above, so every line and nearby caller gets careful inspection.
2. **Assign batches to bounded read-only workers.** Split the batches across discovery workers by subsystem, within the limits above. Give every worker the shared threat brief, its batches, and the standard and proof rules from Stage 3 of [SKILL.md](../SKILL.md). Each worker takes its batches one at a time and records findings and coverage after each batch before starting the next.
3. **Optimize discovery for recall with evidence.** Require each candidate finding to include the exact `file:line` range, trigger, affected execution path, and concrete impact. Require each worker to return a coverage row for every file in its batches (`issue found`, `checked`, `not applicable`, or `unverified`).
4. **Run a second-lens or second-model pass only on request.** When the user asks for one, reuse the same workers with a focused lens (such as security and trust boundaries, async lifecycle and concurrency, or data integrity) or a different model. For the async lifecycle and concurrency lens, use TLA-ts model checking per [model-checking.md](model-checking.md) with one worker per subsystem. Merge candidates additively without discarding earlier passes.

## Phase 3: Adversarial revalidation

Run a fresh read-only revalidation pass over all candidate findings in one worker, working through them by subsystem, to eliminate false positives and overstated severities:

1. **Re-read the source and callers.** Verify the candidate against the actual files on disk, including unchanged middleware, wrappers, boundary validators, database constraints, and recent git history. For model-checking traces, confirm every action step and environment assumption in source before marking `true-positive`.
2. **Apply the threat-model gate.** Discard or downgrade theoretical edge cases (such as polynomial ReDoS on tiny local inputs) and issues already accepted by the project's threat brief.
3. **Assign a verdict to every candidate:**
   - `true-positive`: confirmed bug on the reviewed snapshot with reachable trigger and concrete impact.
   - `false-positive`: disproven by code, middleware, callers, or threat model.
   - `fixed`: already resolved on the target revision or commit history.
   - `verification-gap`: decisive control lives outside the repository (deployment config, proxy policy, provider settings, or production data).

## Phase 4: Root-cause clustering and handoff

Small-batch discovery frequently reports the same underlying defect at multiple entry points along a call chain (for example, once in a route, once in a client form, and once in a backend action).

1. **Cluster by root cause.** Merge confirmed `true-positive` findings that share one underlying fix. Report each root cause once, listing the authoritative fix location first and the affected callers or entry points beneath it.
2. **Assign severity and format the report.** Apply the Stage 4 severity rubric and Stage 5 output format from [SKILL.md](../SKILL.md).
3. **Attach the manifest coverage ledger.** Summarize total files in the manifest, files checked, candidates generated versus confirmed, duplicate clusters collapsed, and any unassessed files or verification gaps.
