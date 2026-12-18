# <Platform Name> Report Format

> Scaffold for adding a new platform (HackerOne, Intigriti, Bugcrowd, etc.).
> Copy this file to `references/platforms/<lowercase-platform>.md` and replace every placeholder with the platform's real submission form values.
> Do not invent dropdown values or field labels — copy them from the live form/schema.

## Output format

Write the exact structure the platform expects (form fields + report body). Example skeleton:

```markdown
# Bug details

**Bug type :** <allowed value from the platform list, including CWE if shown>
**Scope :** <program / asset>
**Endpoint :** <METHOD https://host/path>
**Vulnerable part :** <allowed value>
**Part name :** <exact parameter / field / header>
**Payload :** `<exact payload>`
**Technical environment :** <OS, browser, tools, versions>
**Application fingerprint :** <server, framework, language, headers>
**CVE :** <CVE-YYYY-NNNN or N/A>
**Impact :** <allowed value(s)>
**IPs used :** <user's IPs>
**CVSS vector :** `CVSS:3.1/AV:.../AC:.../PR:.../UI:.../S:.../C:.../I:.../A:...` — **X.X Severity**

# Bug description

**Report title :** <title>

## Description
## Exploitation
## PoC
## Risk
## Remediation
```

## Platform fields

- **Bug type / weakness:** <allowed list with exact labels and CWE mapping>
- **Vulnerable part:** <allowed list>
- **Part name:** <what to enter>
- **Impact / severity:** <allowed list or severity scale>
- **CVE:** <format or N/A>
- **Scope / asset:** <how the platform represents assets>
- **CVSS:** <whether 3.1 base metrics are required; any platform-specific scoring rules>
- **Title rules:** <length/format rules>
- **Body headings:** <exact required headings and order>
- **Markdown / attachments:** <supported syntax, code fence languages, attachment/image reference format>

## Classification guardrails

- <platform-specific pitfalls and mappings>

## Notes

- <anything else: rate limits, mandatory fields, submission URL patterns>
