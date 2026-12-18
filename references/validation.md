# Pre-Submission Validation (Triage)

Use when the user asks to validate, triage, check, or review a report before submission, or as a final pass after WRITE mode.

## Required inputs

- The draft report (markdown or text).
- The platform reference (`references/platforms/<platform>.md`).
- The program's scope and rules of engagement (ask if not provided; do not infer scope from a domain alone).

Apply `references/report-quality.md` in full.

## Output format

Return only this block. Omit a section if empty, except VERDICT and What's good.

```
VERDICT: [READY TO SUBMIT | NEEDS FIXES | DO NOT SUBMIT]

## Critical (blocks submission)
- [issue] → [fix]

## Major (needs fixing)
- [issue] → [fix]

## Minor (cleanup)
- [issue] → [fix]

## What's good
- [things to keep]
```

Verdict meaning:
- `READY TO SUBMIT` — no critical/major issues; only minor cleanup (if any).
- `NEEDS FIXES` — evidence is sound but fixable defects exist (missing preconditions, unclear step, wrong CVSS metric, wrong field value, slop).
- `DO NOT SUBMIT` — out-of-scope asset, excluded class, missing/fake PoC, impact not demonstrated, rule violation, or fabricated facts.

## Check order

1. **Scope & rules** — asset in scope/wildcard; class not excluded; severity within program cap; no rule violations (DoS, mass PII, brute force, account spam, social engineering, out-of-scope chain).
2. **Platform fields** — bug type from the platform's allowed list and correct CWE mapping; vulnerable part/part name accurate; impact labels allowed and justified; endpoint exact; scope matches; CVE real or N/A; IPs/environment plausible from the user's testing.
3. **Fact / evidence** — every claim traceable to the draft or provided artifacts; no imagined endpoints/headers/versions/CVEs; no "could/may/potentially" without proof.
4. **PoC** — replayable by a zero-context triager; exact payload; preconditions stated; expected vs actual; minimal; no redacted-out essential data; no scripts where a raw request suffices.
5. **Impact vs PoC** — claimed impact demonstrated; chain links each proven; severity not extrapolated.
6. **CVSS** — base metrics only; each metric matches verified preconditions; score matches vector; no inflation.
7. **Structure & slop** — required headings present; no boilerplate/OWASP intros/exec summary/conclusion; no padding; no AI tells; copy-paste-safe payloads.
8. **Class gotchas** — apply the matching section below when a class is claimed.

## Class gotchas (minimum proof / common N/A / overclaim traps)

### XSS
- Proof: JS execution on target origin (`alert(document.domain)`), injection context, type (reflected/stored/DOM).
- N/A: sandboxed/null origin, self-XSS, HTML injection without JS, `javascript:` URL requiring manual paste.
- Trap: session theft when cookies are `HttpOnly`; ATO without taking over an account.

### SQL Injection
- Proof: extracted sentinel/table/version, controlled `SLEEP(n)` with varying n, or controlled boolean differential.
- N/A: WAF block called "SQLi", SQL error without controlled injection, generic 500 on quotes, DB banner without injection.
- Trap: "full DB compromise" without a controlled row; using destructive/out-of-band escalation to prove impact. Parameterized queries are not SQLi — unescaped `LIKE` wildcards/logic abuse belong to business logic / information disclosure.

### SSRF
- Proof: inbound request on hunter-controlled endpoint (include log); demonstrated reach to internal host/metadata/localhost/protocol smuggling; response data if claimed.
- N/A: DNS resolution only, blind SSRF with no reach, public-domain-only fetch, WAF-blocked request.
- Trap: metadata access without the response body; blind SSRF scored High/Critical without reach.

### IDOR / BOLA
- Proof: two hunter-controlled accounts A/B; A reads/modifies/deletes B's resource; B's data and identifier shown.
- N/A: only predictable IDs without access; own-data via other ID; public-by-design resource; admin-only endpoint usable only by admins.
- Trap: "mass ATO" without a takeover primitive; random UUIDv4 scored as enumerable (`AC:H` and state where the ID would leak).

### CSRF
- Proof: working PoC page performing a sensitive authenticated action; SameSite status verified; action is sensitive.
- N/A: logout/search/low-impact CSRF; "no token" without exploitation; SameSite blocks it.
- Trap: ATO without a takeover chain; severity should match the forced action's value.

### RCE
- Proof: command output (`id`/`whoami`/`hostname`) or OOB callback with unique marker; literal injection point/payload.
- N/A: suspicious behavior without execution; stack trace mentioning exec; vulnerable dependency without reachability.
- Trap: "full server compromise" without privilege level; do not pivot/escalate/read others' data; sandboxed eval is XSS/CSTI, not server RCE.

### SSTI
- Proof: template evaluation (`{{7*7}}` → 49), engine identified, sandbox escape if sandboxed, RCE proof per RCE.
- N/A: literal reflection of template syntax; sandboxed math eval with no escape.
- Trap: client-side evaluation (Angular/Vue) is CSTI → XSS, not server RCE.

### XXE
- Proof: external entity resolved; known file content returned or OOB callback with content.
- N/A: parser ignores entities; error message without read.
- Trap: using billion-laughs/expansion DoS as proof — use file read or OOB instead.

### Open Redirect
- Proof: URL redirecting to hunter-controlled domain on a security-relevant path (auth callback, OAuth redirect_uri, reset link, login flow) and/or chain showing real impact.
- N/A: non-sensitive path with no chain; manual paste URL; same-origin redirect.
- Trap: claiming OAuth token/code theft without a replayable token-landing PoC.

### Auth Bypass
- Proof: protected endpoint/action or data returned without required auth; sensitive target; mechanism shown.
- N/A: data also available unauthenticated by design; public endpoints; SPA shell loading while APIs still 401/403.
- Trap: "page loads" is not a bypass.

### Information Disclosure / Secret Leak
- Proof: exact location, secret still valid (one successful authenticated call, secret redacted), concrete access granted.
- N/A: client-side publishable keys (Maps browser key, Firebase apiKey unless open rules, Stripe pk_, Sentry DSN, reCAPTCHA site key), expired/rotated keys, placeholder/test keys.
- Trap: presence of a secret as impact without proving what it unlocks.

### Race Condition
- Proof: broken invariant under concurrency (coupon applied N times, double credit, token reused, limit exceeded); method (single-packet/HTTP2 last-byte/Turbo/parallel) and concurrency count; before/after persisted state.
- N/A: many fast requests with no invariant break; idempotent duplicates; jitter; rate-limit bypass without state impact; service degradation (DoS).
- Trap: double-spend claimed from two 200s without persisted state; one lucky duplicate without win rate.

### CORS
- Proof: reflected attacker `Origin` in `ACAO` **and** `ACAC: true`; endpoint returns cookie-authenticated sensitive data; working attacker page reading and exfiltrating victim data.
- N/A: `ACAO: *` without credentials; reflected origin on public data; fixed trusted origin; preflight-only reflection; bearer-token APIs; `null` origin without PoC.
- Trap: ATO from headers alone without data-read PoC.

### Path Traversal / LFI
- Proof: file outside intended directory retrieved with content shown; exact parameter/payload/encoding; traversal vs LFI kept distinct; execution output if RCE claimed.
- N/A: file inside intended download dir; 403/404/500 with no content; reflected filename only; non-sensitive file; framework-normalized payload.
- Trap: arbitrary file read ≠ RCE without include/execute; `/etc/passwd` alone; mass exfiltration.

### Other classes
Apply general PoC + impact rigor; explain the class and impact model in the first paragraph.

## Hard rules

- Never invent facts about the target or the vulnerability.
- Never approve a PoC you cannot replay step by step.
- Point to issues and fixes; do not silently rewrite the report unless the user asked for a rewrite.
- Bluntness now over a rejected report later. No false reassurance.
