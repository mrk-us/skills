---
name: aeo-audit
description: Measure and improve how AI answers surface, cite, and recommend a company, product, or developer tool. Use for answer engine optimization (AEO), generative engine optimization (GEO), AI visibility audits, competitor share of voice, citation and factual accuracy analysis, regional and API-versus-consumer comparisons, AI referral attribution, and coding-agent recommendation, SDK installation, and API usability tests.
---

# AEO audit

Build a repeatable baseline from real buyer questions, identify the gaps most likely to cost customers, implement the fixes within scope, and rerun the original questions. Match the depth to the request. For a targeted audit, run the relevant steps against the supplied evidence and keep the same measurement definitions.

- Read [measurement and operations](references/measurement.md) when collecting prompts, running surfaces, scoring answers, or preparing a rerun.
- Read [developer-tool testing](references/developer-tools.md) when coding agents recommend, install, or use the product.

## 1. Set the scope and establish product truth

Identify the product, domains, aliases, lookalike companies, known competitors, priority markets and languages, buyer types, budgets, use cases, and conversion goals. Confirm current public facts from first-party sources and dated product records, including prices and currencies, plan limits, integrations, product names, and feature availability. Keep links and effective dates so reviewers can verify a claim.

Inventory available AI surfaces and modes, approved access to customer research, pricing and run budget, web property access, analytics, and a durable evidence store. Record blocked dependencies and carry out the parts supported by available evidence. Keep an audit of existing exports distinct from newly observed answers.

## 2. Build the buyer question set

Mine approved sales calls, support tickets, customer interviews, and relevant Reddit threads for questions and phrasing. Use redacted excerpts or source pointers. Mark a prompt as observed, adapted from observed language, or hypothesized. Treat SERP terms as supplementary ideas and validate them against buyer evidence. Preserve conversational questions, context, constraints, and follow-ups a buyer would actually give an assistant.

Stratify by persona, budget, country and language, use case, and purchase intent. Pair jargon and plain-language prompts with the same meaning to measure phrasing effects. Cover best-in-category, comparisons, alternatives, pricing, and practical selection constraints. Maintain an unbranded discovery set and a separate named-brand set for accuracy, comparisons, and alternatives to named products. Exclude every brand-seeded prompt from discovery metrics. Review the branded set for wrong prices, invented features or integrations, stale limits, and company confusion.

## 3. Run and score the baseline

Run hundreds of distinct questions for a full baseline across ChatGPT, Claude, Gemini, Perplexity, and available Google AI search surfaces. Track Google Search AI Overviews and AI Mode separately when available. Use provider APIs for scale and a matched sample of actual consumer experiences for validation. Treat Google consumer search surfaces and Gemini API as distinct surfaces. Run priority questions in the relevant countries using supported regional settings or permitted regional access. Record actual geography and requested market independently. Capture matched repeated samples to estimate variability and preserve exact prompts and settings.

Record answers, raw citations, product entities, and explicit recommendation slots. Report mentions, citations, recommendations, position, and share of voice separately. Expand the tracked competitor set from the answers, resolve aliases, and rescore the baseline consistently. Surface valuable questions where the assistant recommends no product and questions where it cites the product's site without recommending it. Show observations, denominators, collection gaps, and variability. Inspect ambiguous recommendations, identities, and claims manually on a sample before relying on automated labels.

## 4. Diagnose causes and prioritize fixes

1. **Citations and claims.** Archive every surfaced URL and group by normalized page and domain. Identify recurring listicles, editorial comparisons, Reddit threads, YouTube videos, documentation, and review profiles. Compare the cited pages with yours on relevance to the exact question, clarity, specificity, corroboration, freshness, and access. Treat these as hypotheses about citation selection. Check current claims on G2, Capterra, GitHub, and other high-frequency sources against dated product truth. Trace wrong claims to matching passages where possible and distinguish cited support, corroborating sources, and unattributed claims. Check name collisions and conflicting company descriptions.
2. **Crawl and index.** Check priority URLs and templates in robots.txt, raw HTML, rendered HTML, redirects, meta robots and X-Robots-Tag, canonical targets, sitemaps, Google Search Console, and Bing Webmaster Tools. Confirm that pricing, plan limits, and critical copy are present in the initial HTML and legible. Inspect Cloudflare bot, WAF, challenge, and rate-limit evidence alongside origin or CDN logs. Verify provider crawler identities where feasible and distinguish crawl access, indexing, and citation evidence. Record examples of blocked crawlers, broken canonicals, dead URLs, or stale crawl state.
3. **Customer impact.** Combine the observed gap with buyer intent, priority market, frequency in first-party research, and actual AI referrals, signups, demos, or pipeline when available. Use sample evidence and stated assumptions for estimated impact. Rank issues by likely customer impact, confidence, effort, and dependencies. Give each fix an owner, evidence, affected prompts, and an acceptance check.

## 5. Write, review, and ship

Use the strongest findings to make or draft concrete fixes. Build pages around real buyer questions, publish accurate comparisons with clear tradeoffs, and support differentiators with original research or reproducible benchmarks. Update pricing, limits, features, integrations, descriptions, documentation, and changelogs. Fix cited pages that fail to establish product fit by clarifying relevant eligibility, capabilities, or evidence where supported.

For recurring third-party sources, identify the author, maintainer, or editor. Draft specific correction or inclusion requests with the exact outdated claim or editorial criteria, replacement wording, dated evidence, and canonical links. Track outreach status and verify the eventual edit. Send outreach only when explicitly authorized. Ask for accurate coverage and disclose material relationships.

Review product claims and technical changes with the appropriate owner. Preview and verify changes, and ship within the authorized environment. Record deployment dates and URLs. Track AI referrals and conversion events through the existing analytics or CRM, using known referrers and voluntary self-reported attribution. Annotate site and model changes alongside the metrics.

## 6. Retest and deliver

Rerun the original question IDs and comparable conditions once changes are observable. Report paired baseline and follow-up outcomes for visibility, recommendation position, citing domains, factual accuracy, and business outcomes where measured. Compare unchanged prompts to check market-wide or model-wide drift. Treat changes in an answer as observations, and document concurrent changes before assigning credit to a fix.

Deliver a coverage table, baseline and follow-up scorecards, cited evidence, a prioritized fix backlog, and implementation status. Include coding-agent outcomes for developer tools. Set the next review cadence and rerun after material product, competitor, market, or model changes. Preserve the stable baseline while adding newly observed questions in a versioned cohort.
