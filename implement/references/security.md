# Security and trust boundaries

Check each area the change touches. [implement](../SKILL.md) reads this before writing such a change, and [code-review](../../code-review/SKILL.md) reads it on every review.

- **Authentication and entry gates:** every entry path enforces auth before protected work, through a direct wrapper on the handler, Server Action, or RPC procedure, or through a proven shared gate in the right order. Edge middleware, proxy matchers, CDN rules, and WAF rules are not sufficient on their own.
- **Authorization and subtle bypasses:** enforce resource-level ownership and tenant isolation, not only login state. Check for parameter pollution, URL or double-encoding mismatches, spoofable headers such as `X-Forwarded-For`, and inverted permission checks.
- **Injection, XSS, and redirects:** SQL, command, template, and header injection; unsafe HTML or unescaped `JSON.stringify()` inside `<script>` or `dangerouslySetInnerHTML`; SSRF; and open or unsafe redirects.
- **Webhooks, CSRF, sessions, and caches:** webhook signature verification, CSRF on state-changing operations, session fixation, flags, and expiration, and cache keys that mix attacker-controlled input or leak across tenants.
- **Secrets and subprocess isolation:** hardcoded credentials, secrets leaking into client bundles or logs, credentials requested in chat or transcripts, and secrets exposed to unrelated child processes through broad environment inheritance.
- **Abuse, crypto, and business logic:** missing rate limits or bounds on expensive operations and paid APIs, weak cryptography or randomness, timing or error disclosure, state machine violations, and numeric overflow.
