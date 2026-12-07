# Measurement and operations

## Tools and ownership

| Need | Access or tools | Evidence |
| --- | --- | --- |
| API testing | OpenAI, Anthropic, and Google API access, plus Perplexity API where in scope | Raw response, model identifier, search or grounding mode, date, cost, errors |
| Consumer and regional testing | ChatGPT, Claude, Gemini, Perplexity, and Google Search AI surfaces through permitted consumer sessions and location-specific infrastructure | Exact user-visible answer, links, screenshot or export, effective location, session context |
| SERP and crawl evidence | DataForSEO or SerpAPI, Screaming Frog or equivalent, raw and rendered fetches | Query and locale, URL, status, response HTML, directives, canonical |
| Authority and indexing | Ahrefs or Semrush, Google Search Console, Bing Webmaster Tools, verified CDN or origin logs | Referring domains, index and crawl observations, timestamp |
| Business outcomes | GA4 or PostHog and CRM when available | Referrers, landing pages, signups, demos, pipeline, attribution method |
| Evidence store | Database or versioned JSONL for thousands of prompts and answers with linked object storage for larger evidence | Reproducible inputs, responses, citations, labels, revisions |
| Delivery | Program owner, editorial or product marketing owner, engineering owner, and analytics owner | Review and ship responsibilities, acceptance checks, next run |

Use existing connectors, exports, and scripts. Keep provider credentials in authorized secret storage. Keep customer evidence access-controlled and use redacted or synthesized prompts that preserve buyer intent when calling third-party services. Verify supported surfaces, modes, and crawler details against current provider documentation during execution.

## Design a comparable run

1. Start with a small pilot in the priority market and every available surface. Verify that answers, UI citations, grounding annotations, and geo signals can be captured. Resolve labeling disagreements before scaling.
2. Choose a stable, representative set of hundreds of distinct questions for a full audit. Cover priority segments and wording pairs without multiplying every segment by every other segment. Declare primary and secondary cells and set a run budget and concurrency based on available access. Publish the planned and observed sample sizes.
3. Test exact prompt text in fresh sessions with personalization controlled where possible. Record search mode, plus membership tier, sign-in state, and personalization controls where observable. If the workflow needs a conversation, version and replay the exact turns. Pair API and consumer observations by prompt, market, language, and collection window. Record the underlying model and search capability when exposed. Keep each surface and mode visible in results.
4. Observe priority prompts across relevant country environments. Record how each location was established and distinguish prompt-specified country, account or UI locale, and observed egress region. Flag simulations based on wording alone. For missing AI Overviews, record the SERP as observed and whether the feature appeared.
5. Run independent repeats on important cells and randomize prompt order or interleave comparable surfaces over the same window. Back off and retry transient failures within the run budget. Use an idempotent run key for each planned replicate and track attempts so retries never inflate the sample. Store unavailable surfaces, failed attempts, no-feature SERPs, and answered prompts as distinct statuses.
6. Match the original cohort and settings for follow-ups. Keep surfaces or markets introduced later in their own cohort. Compare matched prompt-level summaries when replicate counts differ. Report incidence changes with counts and distributions, and include uncertainty estimates for large enough samples. When bootstrapping, resample prompt IDs to preserve repeat clusters.

## Evidence records

| Record | Minimum fields |
| --- | --- |
| Prompt | ID, revision, exact text or turns, source type and protected pointer, evidence status, intent, persona, budget and currency, use case, requested country and language, wording pair ID, named brands and branded flag |
| Run | Run and cohort IDs, prompt revision, surface and mode, exposed model or version, API or consumer channel, locale and observed region evidence, session configuration, replicate ID, timestamp, collection status, raw answer or artifact pointer, collection cost where available |
| Entity observation | Run ID, resolved product and company IDs, detected alias, mention and recommendation flags, exact supporting span, display position, recommendation position or tier, ambiguity and review status |
| Citation | Run ID, original URL, normalized URL, resolved URL if checked, domain, placement or citation index, retrieval time, and claim or entity linkage when supported |
| Claim | Run ID, exact statement, entity, claim class, verification verdict, authoritative URL and effective date, cited source span or unresolved attribution |
| Change | Issue ID, priority, owner, evidence, affected prompt IDs, changed URL or commit, ship time, verification and retest status |

Preserve each URL as surfaced, including links from citation cards and structured metadata. Keep normalized and resolved forms alongside the original. Strip known tracking parameters for grouping while retaining parameters that identify the content. Keep page, subdomain, and registrable-domain groupings available. Retain citation placement and exact excerpts so a reviewer can reproduce the coding.

## Score each segment

Use successful substantive answers to eligible prompts as the denominator for answer visibility metrics. Count a product once per run for each binary metric. Treat a clear ranked, conditional, or use-case-specific endorsement as a recommendation and capture its scope. Treat neutral comparisons and incidental appearances as mentions. Preserve explicit ordered rank, tied or unranked groups, and first visible placement in prose, table, list, or card. Preserve the relationship between recommendation and citation without assuming that a source card endorses the linked product.

| Metric | Definition |
| --- | --- |
| Mention rate | Answers naming the resolved product / eligible answers |
| Owned citation rate | Answers citing at least one verified product-owned URL / eligible answers |
| Recommendation rate | Answers explicitly recommending the product / eligible answers |
| First recommendation rate | Answers explicitly placing the product first / eligible answers |
| Position | Distribution of ordered recommendation rank, unranked appearances, and first visible placement |
| Mention share of voice | Product's one-per-answer mentions / total one-per-answer mentions across resolved in-category products |
| Recommendation share of voice | Product's one-per-answer recommendations / total one-per-answer recommendations across resolved in-category products |
| Domain citation share | Unique answer-and-domain pairs for that domain / all unique answer-and-domain pairs |
| No-recommendation rate | Eligible answers with zero explicit in-category recommendations / eligible answers |
| Cited without recommendation | Eligible answers citing an owned URL and omitting an explicit product recommendation / eligible answers |
| Branded factual accuracy | Verified correct claims / verified claims, shown with incorrect, mixed, unverifiable, and omitted expected facts |
| Feature appearance rate | Search observations with the targeted AI feature present / successful search observations |

Report zero denominators as unavailable. Keep missing runs and feature absence visible in a coverage report. Define product eligibility before scoring, add newly observed in-category competitors during entity review, and apply the resulting inventory consistently to both compared cohorts. Before relying on automated labels, audit a sample of positive, negative, and ambiguous recommendations, identities, and claims against raw answers. Show per-surface, market, and priority-intent results. For a combined score, state its weights and keep them fixed across waves. Keep branded, unbranded, API, and consumer results independently identifiable.

Track observed sessions and conversions by known referrer and landing page, with a separate source field for voluntary self-reported discovery. Record attribution windows and deduplicate conversions. Report uncaptured and unknown traffic as such. Treat referral and conversion metrics as observed attribution with gaps where the client does not pass a referrer.
