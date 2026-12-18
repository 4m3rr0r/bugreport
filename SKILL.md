---
name: bugreport
description: Write and validate submission-ready bug bounty / vulnerability reports for YesWeHack (YWH incl. Dojo), HackerOne, Intigriti, and other platforms. Use when asked to write, draft, format, validate, triage, check, or fix a bug report, vulnerability report, or disclosure submission, including platform-specific form fields and report body sections. Also use when adding or extending a platform report format.
---

# Bug Report Writer & Validator

Platform-agnostic entry point. Platform-specific form fields, taxonomies, and body templates live in `references/platforms/<platform>.md`.

## Modes

- **WRITE** — draft a submission-ready report from evidence the user provides.
- **VALIDATE** — triage / validate an existing report draft before submission and return a verdict.
- Both can run in one turn: write first, then validate.

## Workflow

1. **Identify the platform.**
   - YesWeHack / YesWeHack Dojo → `references/platforms/yeswehack.md`
   - HackerOne → `references/platforms/hackerone.md` (if present)
   - Intigriti → `references/platforms/intigriti.md` (if present)
   - Any other platform → look in `references/platforms/`.
   - If the platform is not specified, ask. If a draft, URL, or scope makes it obvious, use that platform.
   - If no reference file exists for that platform yet: say so explicitly, do not invent its form fields or allowed dropdown values, ask the user for the form/field list, and only use `references/platforms/_template.md` as a scaffold once they confirm. If they still want a draft, use the generic section skeleton but mark platform-specific fields as `[TO FILL: <field>]`.
2. **Read the platform reference** and follow its exact output format, field names, allowed values, and body headings.
3. **Read `references/report-quality.md`** for universal evidence, PoC, CVSS, and anti-slop rules.
4. **WRITE mode** — produce the report using only observed facts. Ask for missing facts; never fill gaps.
5. **VALIDATE mode** — read `references/validation.md`, apply it with the platform reference and the program's scope/rules, and output only the verdict block.

## Output contract

- WRITE: use the exact block structure required by the platform reference (for YesWeHack: `# Bug details` + `# Bug description`).
- VALIDATE: output only the verdict format from `references/validation.md`.
- No AI disclaimers, "as an AI", or meta-commentary inside the report.
- Phrase the report in first person as the hunter (the user).

## Hard rules (apply everywhere)

- Never invent endpoints, parameters, headers, versions, CVEs, responses, or observed behaviour.
- Never write theoretical impact ("could", "may", "potentially", "with the right conditions") unless the user proved that impact.
- A PoC is valid only if a triager with zero context can replay it from scratch.
- CVSS 3.1 Base metrics only; do not overestimate; do not set Environmental or Temporal metrics.
- Redact session tokens, PII, and secrets not required to prove the bug (`[REDACTED]`).
- The user is the author: keep their observations, wording preferences, and scope facts.
- Confirm scope/rules-of-engagement assumptions before writing or validating; ask rather than guess.
- Markdown in the report body: use supported headings, lists, links, and fenced code blocks with real language tags; no smart quotes in payloads.

## Adding a new platform

1. Copy `references/platforms/_template.md` to `references/platforms/<lowercase-platform>.md`.
2. Fill every section from the platform's actual submission form: required fields, allowed bug types, vulnerable part/parameter options, impact/severity options, body headings, markdown/attachment rules.
3. Add the platform to the "Identify the platform" mapping in this file and to the Reference map below.
4. Keep one platform per file so the main skill stays short and reusable.

## Reference map

- `references/report-quality.md` — universal evidence / PoC / impact / CVSS / anti-slop rules.
- `references/validation.md` — pre-submission triage checks and verdict format.
- `references/platforms/yeswehack.md` — YesWeHack + YesWeHack Dojo fields, taxonomies, template, worked example.
- `references/platforms/_template.md` — scaffold for HackerOne, Intigriti, Bugcrowd, etc.
