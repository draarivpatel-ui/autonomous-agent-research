# Security policy

## Reporting a vulnerability

Use the private GitHub Security Advisory form at [Report a vulnerability](https://github.com/draarivpatel-ui/autonomous-agent-research/security/advisories/new). Do not open a public issue, pull request or discussion with exploit details.

Never include a live secret, token, cookie, private key, victim hostname or proprietary payload in a report. Use synthetic values and redacted transcripts.

## Supported versions

| Version | Status |
| --- | --- |
| latest `main` | Supported |

Security fixes are applied to the latest state of the default branch.

## Scope

This policy covers the local research pipeline, including data download and verification, benchmark scripts, notebook execution, publication building, output generation, verified source snapshots and public release audit checks.

In scope:

- A path traversal, archive extraction or output-writing flaw that writes outside the intended research or results directories.
- A notebook, HTML, SVG, CSV or JSON output flaw that executes attacker-controlled code when a generated artifact is opened.
- A benchmark input, source snapshot or verification flaw that discloses undisclosed local files or bypasses the public-source integrity checks.
- A command injection or dependency-installation flaw in the reproducible research workflow.

Out of scope:

- Vulnerabilities in upstream datasets, Kaggle, operating systems, Python, Node.js or third-party libraries that do not have a specific exploit path through this repository.
- The accuracy or scientific limits of the published experiments unless a report shows a specific integrity, validation or output flaw.
- Damage caused by modified copies of the research pipeline that do not come from this repository.

## Coordinated disclosure

- Acknowledgment: within 3 business days.
- Initial triage: within 14 calendar days.
- Fix or mitigation target: within 90 calendar days for confirmed reports.
- Coordinated public disclosure: up to 90 days by default, adjusted by mutual agreement when exploitation or user risk requires a different date.
