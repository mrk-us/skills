# Model checking with TLA-ts

Use TLA-ts as a targeted proof tool, not a default step. Reach for it when multiple actors interleave across `await` boundaries or when you suspect a race and need to prove it or rule it out.

## When to trigger

Consider modeling the affected slice when a change adds or modifies any of these:

- Locks, leases, or mutual-exclusion queues
- Auth or session token rotation and revocation
- Retries or timeouts whose effect lands on a server or shared store
- Multi-window, multi-tab, or multi-process sync
- Apply, draft, and undo pipelines
- Startup, reload, update, and quit lifecycles

If the repository maintains committed TLA-ts models beside core protocols, flag any change to a modeled protocol that does not update and rerun its model.

## Rules

1. **Model only the suspicious slice.** Use one action per `await` or atomic step, and cite `path:line` on every action so the model stays tied to the implementation.
2. **Keep ad-hoc models out of the reviewed tree.** Write review models in the scratchpad, never in the repository under review.
3. **Verify traces against source.** A counterexample trace counts as a confirmed bug only after every step and environment assumption is confirmed in the actual code. Until then, report it as a verification gap.
4. **Never weaken an invariant to pass.** If an invariant fails, either the code has a bug or the model's action does not match the code.
5. **Report bounds honestly.** Record a passing model in the Coverage summary with its bounds and state count, never as unbounded proof.

## Repair verification

When fixing a race, write or update a model of the fixed design, require it to pass with no weakened invariants, and verify that a deliberately broken variant (such as reverting the fix) fails with a counterexample.
