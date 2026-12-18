# bugreport

Platform-agnostic Agent Skill for writing and validating submission-ready bug bounty / vulnerability reports.

Supports **YesWeHack / YesWeHack Dojo** out of the box, with a pluggable per-platform format so HackerOne, Intigriti, Bugcrowd, and others can be added without changing the core workflow.

## Features

- **WRITE mode** — produces a paste-ready report in the exact platform format (fields, allowed taxonomies, body headings).
- **VALIDATE mode** — pre-submission triage returning `READY TO SUBMIT` / `NEEDS FIXES` / `DO NOT SUBMIT` with Critical / Major / Minor fixes.
- **Universal quality rules** — evidence-only reporting, replayable PoC bar, CVSS 3.1 base-metric guidance, anti-slop checklist, scope/rules-of-engagement checks.
- **Per-platform references** — YesWeHack form fields, 105 bug types with CWEs, 13 vulnerable-part values, 16 impact labels, CVSS examples, and a worked example.
- **Class gotchas** — minimum proof, common N/A patterns, and overclaim traps for XSS, SQLi, SSRF, IDOR, CSRF, RCE, SSTI, XXE, open redirect, auth bypass, info disclosure, race conditions, CORS, and path traversal.

## Layout

```
bugreport/
├── SKILL.md
└── references/
    ├── report-quality.md          # universal evidence / PoC / CVSS / anti-slop rules
    ├── validation.md              # pre-submission triage and class gotchas
    └── platforms/
        ├── yeswehack.md           # YesWeHack / Dojo format + taxonomies
        └── _template.md           # scaffold for adding new platforms
```

## Install (OpenCode)

```sh
git clone https://github.com/4m3rr0r/bugreport.git ~/.agents/skills/bugreport
```

The skill is discovered automatically from `~/.agents/skills/<name>/SKILL.md`.

## Usage

Invoke with:

```
use the bugreport skill to write a report for <finding>
```

or ask to validate/triage an existing draft:

```
use the bugreport skill to validate this report: <draft>
```

## Adding a platform

1. Copy `references/platforms/_template.md` to `references/platforms/<platform>.md`.
2. Fill in the platform's real form fields, allowed values, and body headings.
3. Add the platform to the mapping in `SKILL.md`.

## License

MIT
