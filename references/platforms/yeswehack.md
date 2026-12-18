# YesWeHack / YesWeHack Dojo Report Format

Use this reference when the platform is YesWeHack (including YesWeHack Dojo challenges). Use only the taxonomy values listed below — YWH rejects or downgrades reports that use labels outside these lists.

## Output format

Always output two top-level blocks, in this order, then a short paste-ready field table if useful:

```markdown
# Bug details

**Bug type :** <exact taxonomy entry, including CWE>
**Scope :** <program / asset scope>
**Endpoint :** <METHOD https://host/path>
**Vulnerable part :** <one of the 13 allowed values>
**Part name :** <exact parameter / field / header name>
**Payload :** `<exact payload>`
**Technical environment :** <OS, browser, tools, versions>
**Application fingerprint :** <server, framework, language, notable headers>
**CVE :** <CVE-YYYY-NNNN or "N/A — no known CVE">
**Impact :** <one or more of the 16 allowed impacts>
**IPs used :** <user's IPs, comma-separated; never invent>
**CVSS vector :** `CVSS:3.1/AV:.../AC:.../PR:.../UI:.../S:.../C:.../I:.../A:...` — **X.X Severity**

# Bug description

**Report title :** <one-line specific title>

## Description
## Exploitation
## PoC
## Risk
## Remediation
```

Rules:
- Use the exact section headings `## Description`, `## Exploitation`, `## PoC`, `## Risk`, `## Remediation` — the YWH Dojo form template expects them.
- Report title must be specific (vuln class + affected component + concrete effect), not generic.
- Keep the report to what was actually observed. Excerpt real requests/responses; redact JWTs, cookies, and secrets not needed to prove the bug (keep the flag/evidence itself).
- Markdown supported in the description: `#`–`####` headings, lists, bold/italic, links, code fences. Supported fence languages: `burp`, `bash`, `css`, `html`, `http`, `java`, `javascript`, `json`, `php`, `python`, `shell`, `xml`, `graphql`, `ruby`.
- Attachments can be referenced as `YWH-RXXX`; images inserted as `{YWH-RXXX}`.
- If any field (scope, IPs used, exact endpoint, environment) is unknown, ask for it or write a clearly marked placeholder — never fabricate.
- The report is submitted as the user's own work: phrase in first person, do not mention AI tools.
- Apply `references/report-quality.md` and, before submission, `references/validation.md`.

---

## 1. Bug type (allowed values only)

Pick ONE primary entry (exact label + CWE). If a secondary applies, name it in the description, not as the primary bug type.

### Access Control issues (12)
1. Brute Force (CWE-307)
2. Direct Request (CWE-425)
3. Improper Access Control - Generic (CWE-284)
4. Improper Authentication - Generic (CWE-287)
5. Insecure Direct Object Reference (IDOR) (CWE-639)
6. Path Traversal (CWE-22)
7. Clickjacking (CWE-1021)
8. Use of Weak Credentials (CWE-1391)
9. Use of Default Credentials (CWE-1392)
10. Permissive Cross-domain Policy with Untrusted Domains (CORS) (CWE-942)
11. Server Misconfiguration - Subdomain Takeover (CWE-16)
12. Server Misconfiguration - DNS Zone Takeover (CWE-16)

### Cryptographic issues (13)
1. Key Exchange without Entity Authentication (CWE-322)
2. Cryptographic Issues - Generic (CWE-310)
3. Improper Certificate Validation (CWE-295)
4. Improper Following of a Certificate's Chain of Trust (CWE-296)
5. Inadequate Encryption Strength (CWE-326)
6. Missing Required Cryptographic Step (CWE-325)
7. Reusing a Nonce, Key Pair in Encryption (CWE-323)
8. Reversible One-Way Hash (CWE-328)
9. Use of Cryptographically Weak PRNG (CWE-338)
10. Use of Hard-coded Cryptographic Key (CWE-321)
11. Use of Insufficiently Random Values (CWE-330)
12. Use of a Broken or Risky Cryptographic Algorithm (CWE-327)
13. Use of a Key Past its Expiration Date (CWE-324)

### Memory corruption issues (20)
1. Array Index Underflow (CWE-129)
2. Buffer Over-read (CWE-126)
3. Buffer Under-read (CWE-127)
4. Buffer Underflow (CWE-124)
5. Classic Buffer Overflow (CWE-120)
6. Double Free (CWE-415)
7. Heap Overflow (CWE-122)
8. Improper Null Termination (CWE-170)
9. Incorrect Calculation of Buffer Size (CWE-131)
10. Integer Overflow (CWE-190)
11. Integer Underflow (CWE-191)
12. NULL Pointer Dereference (CWE-476)
13. Off-by-one Error (CWE-193)
14. Out-of-bounds Read (CWE-125)
15. Stack Overflow (CWE-121)
16. Type Confusion (CWE-843)
17. Use After Free (CWE-416)
18. Use of Externally-Controlled Format String (CWE-134)
19. Wrap-around Error (CWE-128)
20. Write-what-where Condition (CWE-123)

### Secure design issues (32)
1. Information Disclosure (CWE-200)
2. Unrestricted Upload of File with Dangerous Type (CWE-434)
3. Information Exposure Through Debug Information (CWE-215)
4. Information Exposure Through Directory Listing (CWE-548)
5. Information Exposure Through an Error Message (CWE-209)
6. Insufficient Session Expiration (CWE-613)
7. Storing Passwords in a Recoverable Format (CWE-257)
8. Weak Cryptography for Passwords (CWE-261)
9. Business Logic Errors (CWE-840)
10. Cleartext Storage of Sensitive Information (CWE-312)
11. Cleartext Transmission of Sensitive Information (CWE-319)
12. Denial of Service (CWE-400)
13. Insecure Storage of Sensitive Information (CWE-922)
14. Insufficiently Protected Credentials (CWE-522)
15. Man-in-the-Middle (CWE-300)
16. Missing Encryption of Sensitive Data (CWE-311)
17. Open Redirect (CWE-601)
18. Password in Configuration File (CWE-260)
19. Plaintext Storage of a Password (CWE-256)
20. Privacy Violation (CWE-359)
21. Unprotected Transport of Credentials (CWE-523)
22. Unverified Password Change (CWE-620)
23. Use of Hard-coded Credentials (CWE-798)
24. Use of Hard-coded Password (CWE-259)
25. Violation of Secure Design Principles (CWE-657)
26. Weak Password Mechanism for Forgotten Password (CWE-640)
27. Cross-Site Request Forgery (CSRF) (CWE-352)
28. Use of Web Link to Untrusted Target with window.opener Access (CWE-1022)
29. Dependency on Vulnerable Third-Party Component (CWE-1395)
30. Insertion of Sensitive Information into Log File (CWE-532)
31. Race Condition (CWE-364)
32. Use of Unmaintained Third Party Components (CWE-1104)

### Input issues (28)
1. Deserialization of Untrusted Data (CWE-502)
2. CRLF Injection (CWE-93)
3. Code Injection (CWE-94)
4. Command Injection - Generic (CWE-77)
5. Cross-site Scripting (XSS) - DOM (CWE-79)
6. Cross-site Scripting (XSS) - Generic (CWE-79)
7. Cross-site Scripting (XSS) - Reflected (CWE-79)
8. Cross-site Scripting (XSS) - Stored (CWE-79)
9. HTTP Request Smuggling (CWE-444)
10. HTTP Response Splitting (CWE-113)
11. Improper Neutralization of HTTP Headers for Scripting Syntax (CWE-644)
12. LDAP Injection (CWE-90)
13. OS Command Injection (CWE-78)
14. Remote File Inclusion (CWE-98)
15. Resource Injection (CWE-99)
16. SQL Injection (CWE-89)
17. Server-Side Request Forgery (SSRF) (CWE-918)
18. XML Entity Expansion (CWE-776)
19. XML External Entities (XXE) (CWE-611)
20. XML Injection (CWE-91)
21. HTML Injection (CWE-79)
22. SSTI (CWE-1336)
23. CSTI (CWE-1336)
24. Improper Handling of Extra Parameters (CWE-235)
25. CSV Injection (CWE-1236)
26. Cache Deception (CWE-524)
27. Cache Poisoning (CWE-349)
28. LLM Prompt Injection (CWE-1427)

### Classification guardrails

- **Do not call it SQL Injection unless input breaks out of the SQL syntax.** A parameterized query with unescaped `LIKE` wildcards (`%`, `_`), type confusion, or logic abuse is `Business Logic Errors (CWE-840)` and/or `Information Disclosure (CWE-200)`.
- Extra/ignored/duplicated parameters altering logic → `Improper Handling of Extra Parameters (CWE-235)`.
- Exposed config, secrets, stack traces, directory listings, sensitive responses → `Information Disclosure (CWE-200)` (or the more specific info-exposure entry).
- Server-side template evaluation → `SSTI (CWE-1336)`; client-side template evaluation → `CSTI (CWE-1336)`.
- Logic flaws (discount/price/quantity/balance/coupon/state machine/workflow bypass) → `Business Logic Errors (CWE-840)`.
- Missing or broken authorization checks → `Improper Access Control - Generic (CWE-284)`; missing auth → `Improper Authentication - Generic (CWE-287)`.

---

## 2. Vulnerable part (allowed values only)

1. GET parameter
2. POST parameter
3. Cookie
4. Header
5. Path
6. HTTP Method
7. HTTP Response
8. Others
9. PUT parameter
10. DNS record
11. PATCH parameter
12. GraphQL Query
13. GraphQL Mutation

**Part name** is the exact identifier, e.g. `input.product`, `id`, `Authorization`, `/api/orders/{id}`, `X-Forwarded-For`.

---

## 3. Impact (allowed values only)

Choose every impact that genuinely applies, using the exact label.

**User Account and Privileges**
1. Account Takeover
2. Privilege Escalation
3. Unauthorized Account Manipulation

**Information Disclosure**
4. Sensitive Data Exposure
5. Source Code Exposure
6. Secret and Credential Leak
7. PII Leak

**Operational Disruption**
8. Application Level Denial of Service (DoS)
9. Access to Unauthorized Resources
10. Payment Manipulation

**System Access**
11. Arbitrary File Read
12. Arbitrary File Write
13. Remote Code Execution (RCE)

**Authentication**
14. Authentication Bypass
15. 2FA authentication Bypass
16. Email Verification Bypass

---

## 4. Bug characteristics — CVSS 3.1

Fill every metric; do not leave `null`. Format: `CVSS:3.1/AV:X/AC:X/PR:X/UI:X/S:X/C:X/I:X/A:X`.

| Metric | Values | Notes |
|---|---|---|
| AV — Attack Vector | N / A / L / P | N = over the network |
| AC — Attack Complexity | L / H | H = race, non-trivial preconditions |
| PR — Privileges Required | N / L / H | N = unauthenticated |
| UI — User Interaction | N / R | R = victim must click/open |
| S — Scope | U / C | C = impacts another security authority |
| C — Confidentiality | N / L / H | H = full secret/system data |
| I — Integrity | N / L / H | H = full data modification |
| A — Availability | N / L / H | H = full outage |

**Do not overestimate.** YesWeHack explicitly warns against inflating scores; prefer `C:L` unless the full sensitive dataset/secret is exposed, and avoid `S:C` for same-component flaws. Use Base metrics only.

Common reference vectors (verify each against the actual bug):
- Unauthenticated secret/flag disclosure: `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` = **7.5 High** (conservative: `C:L` = **5.3 Medium**)
- Reflected XSS: `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N` = **6.1 Medium**
- Stored XSS: `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:C/C:L/I:L/A:N` = **5.4 Medium**
- IDOR read: `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:N/A:N` = **6.5 Medium**
- Auth bypass: `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` = **9.1 Critical** (adjust PR/UI/C/I per case)
- RCE: `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` = **9.8 Critical**
- Business logic / price manipulation with no direct data exposure: `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:L/A:N` = **5.3 Medium** (or C:L if data leaks)

Report the score next to the vector and keep it consistent with the narrative.

---

## 5. Report body content rules

- **`## Description`** — what the vulnerable feature/workflow is, where input enters, what the code/behavior does (only what evidence supports), and the vulnerability class in plain language. Explicitly state what it is NOT when misclassification is tempting (e.g., "the query is parameterized; this is not SQL injection").
- **`## Exploitation`** — numbered steps from initial request to demonstrated effect. Include baseline/negative tests (e.g., quote payload confirming parameterization) where they strengthen the analysis.
- **`## PoC`** — minimal raw HTTP request(s) and exact response excerpt(s), payload, and the recovered secret/flag/evidence. Use ```http or ```bash fences.
- **`## Risk`** — concrete impact on the app, its users, and the company. Tie back to the selected Impact labels without inflating.
- **`## Remediation`** — specific, code-level fixes (escape `LIKE` metacharacters with `ESCAPE '\'`, exact-match instead of LIKE, server-side balance/total enforcement, generic error messages, avoid echoing internal row names).

## 6. Worked example (classification + fields)

For the Dojo challenge "Merry Miscount":

- Bug type: **Business Logic Errors (CWE-840)** — primary; secondary note: Information Disclosure (CWE-200). Not SQL Injection: quote payloads return `Product not found`, confirming a parameterized `LIKE`.
- Vulnerable part: **POST parameter**; Part name: `input.product`
- Payload: `input={"product":"%{%"}` (`input=%7B%22product%22%3A%22%25%7B%25%22%7D`)
- Impact: **Sensitive Data Exposure**, **Secret and Credential Leak**, **Payment Manipulation**, **Access to Unauthorized Resources**
- CVSS: `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` — 7.5 High
- Title: `Merry Miscount — Unescaped LIKE wildcards in the product lookup disclose the 101-credit flag product`
