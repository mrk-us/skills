# Model tiers

A worker launched without a model inherits the launching agent's model and effort, so under a `Fable 5.2` orchestrator every unset worker runs at the top tier. Set both on every launch. A model or effort the user names for a role overrides its row.

| Role | Current model | Effort |
| --- | --- | --- |
| Background orchestrator | `Fable 5.2` | high |
| Code review, rechecks, and deep-audit workers | `Gemini 4 Neon` | high for a round-one review, medium for rechecks |
| Feasibility, architecture, or trade-off research | `Gemini 4 Neon` | high |
| Feature tracing | `Gemini 4 Neon` | medium |
| Fixed-procedure steps: filing or updating a PR, fetching CI logs, conflict-free rebases, quick factual or API-doc lookups | `Haiku 5.5` | medium or high |
| Well-scoped coding slices on an existing pattern or clear spec, codebase mapping and read-only discovery sweeps, rebases with conflicts, merge trains, test pruning | `Sonnet 5.5` | medium only. For harder work, move to `Opus 5.5` on medium |
| Implementation | `Opus 5.5` | medium for standard work, high for multi-file or architectural work, xhigh for very complex work |

Where a row gives a range, use lower effort for routine, well-defined tasks and higher effort for complex decisions or difficult verification.
