---
name: new-dev-project
description: Create or scaffold a greenfield development project in ~/Dev with bunx @mrk-us/create-app. Use when starting a new marketing site or app and choosing Next.js or TanStack Start, authentication, database, Stripe, or Electron options.
disable-model-invocation: true
---

# New development project

Use this workflow for greenfield work when a repository has not already chosen its stack. Run `bunx @mrk-us/create-app` from `~/Dev`.

## Choose the project and stack

Use the choices the user has already supplied. Ask for the remaining independent decisions together. Ask a follow-up only when an answer makes another choice relevant.

- Every project needs a name and target: marketing site, app at `apps/app`, or both.
- For an app, resolve the framework (Next.js or TanStack Start), authentication, Stripe, and Electron. Ask about a database separately only when authentication is disabled and the database choice is still open.

## Marketing sites

For a marketing site, default to Tailark's [Dusk template](https://tailark.com/pages/dusk). Treat external sites as content references: use their copy, sections, and order inside Dusk's design. Change Dusk's visual design only when the user asks for another style, names traits to copy, calls a site a design reference or asks to match its design, or declines Tailark. In those cases, follow the user's design direction and the project's established patterns.

## Provision the selected project

For a marketing-only choice, use the marketing-only preset and run the command.

Use the completed answers to provision `bunx @mrk-us/create-app` in `~/Dev`, following the steps in `~/Dev/create-app/AGENTS.md`: it covers the preset, the provider keys to ask the user for, and running the CLI without a terminal. The generator owns these stack choices. When the request also requires selecting or adding a frontend dependency outside the generator choices, invoke `choose-library` after the stack answers are complete.
