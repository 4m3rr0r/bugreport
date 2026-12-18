# Universal Report Quality Rules

Apply to every platform. Platform-specific field names and templates override layout only; these rules still hold.

## Evidence discipline

- **Only observed facts.** If it was not in a request/response, a tool output, or directly observed behavior, it does not go in the report.
- Never invent: endpoints, parameters, headers, cookies, versions, CVEs, status codes, response bodies, stack traces, function names.
- If a required fact is missing, ask the user. Do not write around the gap and do not fill it with "plausible" detail.
- Keep the user's real observations as the evidence base. The hunter must be able to defend every sentence to a triager.
- Redact session tokens, cookies, JWTs, API keys, and third-party PII. Use `[REDACTED]` where possible so payloads remain copy-pasteable. Keep the flag/proof itself when it is the finding.

## Scope & rules pre-check

Before writing or validating, confirm with the user if any of these are unclear:

- The asset/domain/IP/app ID is in the program's in-scope list or matches an in-scope wildcard.
- The vulnerability class is not on the program's excluded list (common exclusions: missing security headers, SPF/DKIM/DMARC, self-XSS, low-impact CSRF, clickjacking on non-sensitive pages, rate-limit-only issues, raw scanner output).
- The claimed severity does not exceed the program's cap for that class.
- Testing did not violate rules (no DoS/load testing, no mass PII download, no credential brute force, no account spam, no social engineering, no touching out-of-scope assets to chain in).

If scope is unknown, ask for the scope page. Do not guess from the domain name.

## Report title

- Format: `<vuln class> in <location> via <parameter/field>` (or equivalent), under 100 characters.
- Specific and factual. No marketing words ("Critical vulnerability found in…").
- Prefer the concrete effect when the class is genuinely a logic/design issue:
  `Merry Miscount — Unescaped LIKE wildcards in the product lookup disclose the 101-credit flag product`.

## Body section rules (generic)

Platform references may rename or reorder these; the content rules stay.

- **Description** — 1–3 sentences: what the bug is, where the input enters, what happens. No CWE ID in the body when the platform renders CWE from a form field. No multi-paragraph OWASP/definitions boilerplate.
- **Discovery / Exploitation** — numbered, atomic steps (one observable action per step). State preconditions first (anonymous vs authenticated, role, victim interaction, browser/environment). Include expected vs actual where the bug manifests. Include short negative/baseline tests when they prove the analysis (e.g., quote payload showing a query is parameterized → not SQLi). Dead ends are credible; keep them brief.
- **PoC** — raw HTTP request/response is preferred. `curl` is acceptable if complete (headers, cookies, body). On YWH, use fenced `http`, `bash`, etc. Include only the minimal requests needed to reproduce; cut recon noise and duplicate attempts. Don't wrap a one-request PoC in a script unless the chain/timing genuinely needs one. Strip tokens; keep exact payload and exact response excerpt.
- **Impact / Risk** — only what the PoC demonstrated, bottom-up ("I did X, observed Y at Z"). No "could", "may", "potentially". If only a primitive was proven, claim only that; if chain steps are unproven, say so or leave them out. Tie impact labels back to what was actually shown.
- **Remediation** — optional unless the platform requires it. Only concrete, stack-specific fixes (escape LIKE metacharacters with `ESCAPE '\'`, exact-match instead of LIKE, server-side balance check, output encoding, etc.). Omit generic "validate user input" / "follow OWASP" advice.
- **References** — usually omit. Add only for a specific vendor advisory, exact technique write-up, or one-line external pointer; never to restate a CWE/CVE the platform already renders.

## PoC validity bar

- A triager with no prior context can replay it from scratch using only the report.
- Preconditions stated (auth state, role, browser, external setup, victim interaction).
- Exact payload present, literally copy-pasteable (no smart quotes or unicode arrows inside code blocks).
- Expected vs actual response shown.
- Claimed impact demonstrated by the PoC (claims RCE → command output; claims ATO → account taken over; claims SSRF → inbound request log; claims flag disclosure → flag shown).
- Stateful PoCs: cleanup notes if artifacts were created (stored payload, account, uploaded file).

## CVSS 3.1

- Use **Base metrics only**; leave Temporal and Environmental untouched (they are the program's call and setting them inflates the score).
- Score each metric against what was actually verified:
  - `AV:N` for network-reachable; `AC:H` for non-trivial preconditions (race, non-guessable IDs, specific config); `PR:N` only when no auth/pre-registration gate exists; `UI:R` when the victim must click/open/load; `S:U` unless a real trust boundary is crossed; `C/I/A` only as high as the demonstrated effect.
- Do not default to `9.8` / `S:C/C:H/I:H/A:H`. Conservative `C:L` is preferred unless the full secret/dataset is exposed.
- Always output the vector and its computed score consistently with the narrative.

## Anti-slop checklist

Reject/flag in your own output:

- Theoretical or unproven impact; "could potentially", "may lead to", "with the right conditions".
- Confidence without evidence; severity claimed above what the PoC shows.
- Hallucinated CVE, endpoint, header, version, or library claim not backed by output.
- Multi-paragraph OWASP/CWE definitions, executive summary, introduction/background, conclusion, acknowledgements.
- Generic mitigation paragraphs; padding sections that exist only because a template has a slot.
- Steps that say "trigger the vulnerability", "…", or "as shown above" instead of being atomic.
- Impact section longer than the PoC; repro steps that reference a screenshot instead of giving the URL/request.
- CVSS mismatch with preconditions (e.g. `PR:N` when auth is gated, `AC:L` when IDs are random UUIDv4, `UI:N` when the victim must click, `S:C` without a boundary crossing).
- Smart quotes/unicode punctuation inside payload blocks; literal unrendered markdown markers in submitted text.
- Any mention of AI assistance.

## Style

- Lab-notes tone: factual, specific, not textbook-polished.
- Offer 2–3 phrasing alternatives when the user is drafting and wants choices; the hunter remains the author.
- Keep sections tight. If a section is empty and optional, omit it; if required, ask for the missing fact.
