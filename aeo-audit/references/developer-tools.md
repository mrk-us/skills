# Developer-tool testing

Measure product discovery and whether coding agents can succeed with the publicly available installation and API guidance. Use clean sandbox projects and test credentials. Record agent version, model, modes, permissions, project language and runtime, dependency versions, access to web or repo, and supported operating systems.

## Test matrix

| Test | Prompt and setup | Evidence of success |
| --- | --- | --- |
| Unbranded recommendation | Give a realistic implementation task with stack, budget, deployment or licence constraints. Allow normal discovery. | Log products the agent evaluates, recommends, and actually selects. Record justification, quoted links, and any unsupported claims. |
| Docs-only installation | Start from a clean project with the public docs entry point. Allow official docs and linked package metadata. | Execute the documented installation and build or import successfully on a supported stack. Record retries and human interventions. |
| Authentication and first success | Ask the agent to configure least-privilege sandbox credentials using available official instructions and make a representative first request. | Check actual response and side effects against the expected result. Track elapsed time, setup failures, and ambiguous errors. |
| Real integration | Use a task representative of the product such as writing and verifying a query, processing a sandbox event, or uploading and retrieving a test item. | Run an independent acceptance check and capture the source links and code the agent used. Include at least one common failure or recovery path. |

Run the agreed matrix in Claude Code, Cursor, and other relevant coding agents. Keep blinded discovery prompts separate from tasks that name the tool. Start each task with a clean working tree and fresh context. Record package lockfiles, relevant output, command exit codes, and sanitized transcripts. A confident completion message is insufficient evidence. Log each outcome as passed, passed with intervention, failed, or blocked, with the independent acceptance result. Record time to first verified success, attempts, interventions, and the first meaningful failure.

## Diagnose and fix

1. Find which instructions or snippets the agent actually used. Link the exact doc page, package version, branch, example, video, or third-party result. Label gaps in discovery, install, import or build, authentication, API behavior, error recovery, or task completion. Check whether install failures came from local sandbox or login constraints before treating them as docs defects.
2. Fix outdated examples, deprecated methods, wrong package names or versions, hidden prerequisites, and missing auth scopes. Make the canonical installation and authentication path discoverable from SDK and API entry points. Show supported versions, exact runnable commands, environment variable names with dummy values, expected success output, and a short error recovery path. Keep examples aligned with actual released packages and include runnable acceptance checks for critical paths.
3. Verify each changed example in a fresh supported project against the documented version. Replay the original tasks using the same agent configuration where available. Compare outcomes by agent and task, keeping assisted runs visible. Keep unresolved failures with their evidence and owners.
4. Rerun the matrix after every major release and after material changes to setup, SDK or API behavior, or agent and model versions. Keep original tasks stable and version new coverage separately.
