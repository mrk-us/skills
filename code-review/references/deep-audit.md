# Deep audit mode

Use this mode for whole-repository audits, large subsystem sweeps (roughly 20 or more files), or explicit requests for a high-recall security and correctness sweep. Use the standard single-pass workflow in [SKILL.md](../SKILL.md) for ordinary PRs, small commit ranges, and targeted file reviews.

Deep audit mode separates surface mapping, small-batch discovery, adversarial revalidation, and root-cause clustering so model attention does not degrade across large scopes and single-pass filtering does not suppress real bugs. Keep all reviewed files unchanged.

## Phase 1: Surface inventory and threat brief

Before inspecting implementation details, build a compact repository brief and an explicit file manifest:

1. **Map architecture and trust boundaries.** Identify entry points (routes, server functions, RPCs, webhooks, IPC channels, CLI commands, background jobs, file or subprocess boundaries, and persistence layers), authentication and authorization mechanisms, and high-value assets.
2. **Record project-specific patterns and known false positives.** Note intentional design choices (such as intentionally public routes, trusted internal-only helpers, or local-repo execution boundaries) so downstream workers do not waste tokens flagging accepted behavior.
3. **Build and gate the file manifest.** Expand every in-scope surface into a concrete list of files. Confirm that no sensitive surface has zero files in the manifest. Record any intentionally excluded directories and the reason.

Do not begin discovery until the manifest and threat brief are complete.

## Phase 2: Sharded small-batch discovery

Do not ask one agent to skim the entire manifest in a single context window.

1. **Partition into small batches.** Group the manifest by subsystem into batches of roughly 5 to 8 related files so each worker can inspect every line and nearby caller carefully.
2. **Fan out parallel read-only workers.** Give every worker the shared threat brief, its assigned file batch, and the defect categories from [SKILL.md](../SKILL.md).
3. **Optimize discovery for recall with evidence.** Require each candidate finding to include the exact `file:line` range, trigger, affected execution path, and concrete impact. Require each worker to return a coverage row for every file in its batch (`issue found`, `checked`, `not applicable`, or `unverified`).
4. **Run optional second-lens or second-model passes.** For high-stakes audits, run an additional pass with a focused lens (such as security and trust boundaries, async lifecycle and concurrency, or data integrity) or a different model. Merge candidates additively without discarding earlier passes.

## Phase 3: Adversarial revalidation

Never rely on the discovery pass alone. Run a fresh read-only revalidation pass over all candidate findings (sharded if the candidate count is large) to eliminate false positives and overstated severities:

1. **Re-read the source and callers.** Verify the candidate against the actual files on disk, including unchanged middleware, wrappers, boundary validators, database constraints, and recent git history.
2. **Apply the threat-model gate.** Discard or downgrade theoretical edge cases (such as polynomial ReDoS on tiny local inputs) and issues already accepted by the project's threat brief.
3. **Assign a verdict to every candidate:**
   - `true-positive`: confirmed bug on the reviewed snapshot with reachable trigger and concrete impact.
   - `false-positive`: disproven by code, middleware, callers, or threat model.
   - `fixed`: already resolved on the target revision or commit history.
   - `verification-gap`: decisive control lives outside the repository (deployment config, proxy policy, provider settings, or production data). Never assign severity to a verification gap.

## Phase 4: Root-cause clustering and handoff

Small-batch discovery frequently reports the same underlying defect at multiple entry points along a call chain (for example, once in a route, once in a client form, and once in a backend action).

1. **Cluster by root cause.** Merge confirmed `true-positive` findings that share one underlying fix. Report each root cause once, listing the authoritative fix location first and the affected callers or entry points beneath it.
2. **Assign severity and format the report.** Apply the Stage 4 severity rubric and Stage 5 output format from [SKILL.md](../SKILL.md).
3. **Attach the manifest coverage ledger.** Summarize total files in the manifest, files checked, candidates generated versus confirmed, duplicate clusters collapsed, and any unassessed files or verification gaps.
