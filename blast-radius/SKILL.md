---
name: blast-radius
description: "Find what a change could break somewhere else before it ships, beyond the diff, and prove the one fact it's safe because of by running real code instead of writing it up. Use for 'blast radius of X', 'what could this break', or reviewing a small diff you don't trust."
disable-model-invocation: true
---

# Blast radius

Listing the callers is not the job. The agent can grep those in a second. The job is the breakage grep won't show you.

## Establish the scope

When another workflow invokes this skill, inherit its selected scope, snapshot, and authorization. Otherwise, pin the scope and snapshot as in [Stage 1 of code-review](../code-review/SKILL.md#stage-1-establish-scope-and-snapshot). Stop if there is no code or change to assess.

Keep the reviewed files unchanged unless edits are authorized. Use existing checks or temporary scripts for verification, and keep their side effects within the task's authorization.

## Steps

1. Read the change. The diff, the symbols it adds, changes, and deletes, and what it now does differently, including the part the diff doesn't spell out.
2. Find the one fact it's safe because of. Most changes that look risky are safe because of a single fact, like "this call only drops already-dead cache entries and does nothing else". Find that fact. If it holds, most risky cases are cleared at once. Spend your time here, not on a long list of maybes.
3. Look where grep stops. Read the source of the library you call, and check its pinned version and any local patch. Work out when things run: microtasks, unmount and teardown, Solid versus React. Follow what a symbol search misses: the JSON an API returns, a DB column, a wire format, another language reading the same bytes, a feature flag, code three hops downstream.
4. Be honest about each risk. Give it a real chance of happening and a real cost if it does. Keep the risks you confirmed. List the ones you checked and cleared separately. Cite a real `file:line` for every caller and API you name, and treat a search that finds nothing as an answer too.
5. Prove the one fact, as far down the [ladder](#how-sure-are-you) as is cheap. Write a script or test that runs the real code, run it, and paste what happened. If you can't prove it cheaply, mark it unproven. Claim only what the proof shows.

## How sure are you

A writeup that sounds right reads as convincing whether or not it's true, so its worth is the proof behind it: the one or two facts the whole thing depends on, proven by running code.

For each fact the change's safety depends on, get it as far down this ladder as is cheap, and say which level it reached.

1. You said so. Worthless on its own.
2. You pointed at the line. A real `file:line`, or the library's own source.
3. You showed the bad case can't happen. You walked the failure step by step and it doesn't reach.
4. You ran it. A script or test that calls the real code and fails loud if you're wrong.
5. You reproduced it in the running app.

Mark any safety fact you can't get to level 4 as unproven. Level 4 is usually one small script that imports the same library the app ships and calls the exact function you're worried about.

## What to hand back

- **What it does.** What changed, including the part that isn't obvious.
- **The one fact it's safe because of.** State it, say which level you got it to, and show the proof. If you couldn't prove it, write unproven.
- **Risks.** Only the real ones. Each names how it breaks, the `file:line`, how likely and how bad, and how to check. Paste the proof for the ones that matter.
- **Cleared.** What you checked and why it's fine.
- **Before you merge.** The cheapest test or repro that catches the real bug, including the script you wrote.

Remove private information from anything intended for publication.
