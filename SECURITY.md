# Security Policy

## About This Repository

This repository contains the **OWASP Model Card Security Standard (MCSS)** — a proposed community standard and supporting documentation. It does not contain executable software distributed for production use. There are no versioned software releases, no compiled binaries, and no package distributions to patch.

Security concerns relevant to this repository fall into two categories:

1. **Errors in the standard itself** — inaccurate regulatory mappings, missing risk categories, incorrect field definitions, or guidance that could lead adopters to a false sense of security.
2. **Security issues in reference tooling** — vulnerabilities in any reference implementation or tooling published in this repository.

Both are taken seriously. An incorrect mapping to the EU AI Act or a missed risk category in a security standard has real-world consequences for the organisations and individuals relying on it.

---

## Supported Versions

As a living community standard, the MCSS is maintained as a single current draft. There are no legacy versions receiving security updates.

| Version | Status |
|---|---|
| Current draft (v0.1+) | :white_check_mark: Actively maintained |
| Superseded drafts | :x: Not maintained — always refer to the current version |

When material changes are made to the standard — whether in response to a reported issue, a regulatory update, or community feedback — the version number and changelog in the document will be updated accordingly.

---

## Reporting an Issue

### What to report

Please report any of the following:

- **Regulatory mapping errors** — an MCSS field incorrectly mapped to an EU AI Act article, GDPR provision, or other framework; a regulatory citation that is inaccurate, outdated, or missing
- **Missing risk categories** — a meaningful security, safety, legal, or provenance risk not covered by the current standard
- **Standard guidance that creates false assurance** — any field definition, scoring guidance, or template that, if followed, could lead an adopter to believe they are compliant when they are not
- **Security vulnerabilities in reference tooling** — if any code or tooling published in this repository contains a security vulnerability

### What not to report here

- Disagreements with the standard's approach or scope — these are best raised as a GitHub Discussion or Issue for community input
- Requests for new features or fields — please open a GitHub Issue
- Regulatory changes that may require the standard to be updated — please open a GitHub Issue with a link to the relevant change

---

## How to Report

**For sensitive issues** — particularly regulatory mapping errors that could cause adopters to believe they are compliant when they are not, or vulnerabilities in reference tooling — please report privately before raising a public issue:

👉 **[Contact via LinkedIn](https://www.linkedin.com/in/checkteamleader/)**

Please include:

- A clear description of the issue
- The specific section, field ID, or OWASP-MCSS reference tag affected (e.g. `[LLM03-B1]`, Section C, DC7)
- The correct information or mapping where known
- Any relevant regulatory source, CVE, or reference material

**For non-sensitive issues** — inaccuracies, missing mappings, outdated citations, or suggested additions that do not create immediate compliance risk — please open a GitHub Issue directly in this repository using the appropriate issue template.

---

## Response Commitment

| Stage | Target timeframe |
|---|---|
| Acknowledgement of report | Within 5 business days |
| Initial assessment | Within 14 days |
| Resolution or workaround published | Within 30 days for confirmed issues |
| Standard updated and changelog entry added | At next version increment |

For issues that could cause adopters to rely on incorrect compliance guidance, we will aim to publish a correction notice as quickly as possible, clearly marked in the document and announced in the community discussion thread.

---

## Disclosure Policy

This project follows **coordinated disclosure**. If you report an issue privately:

- We will acknowledge receipt and work with you to understand and validate the issue
- We will not publish details of the issue until a correction is in place, unless you request otherwise
- You will be credited in the changelog and acknowledgements section of the standard when the correction is published, unless you prefer to remain anonymous
- We ask that you allow a reasonable period for correction before any public disclosure

---

## Scope

The following are **in scope** for security reporting:

- All content in `OWASP-ModelCard-Standard-Proposal.md`
- All content in any companion standard documents (DCSS and others)
- Any regulatory mappings, reference tags, or field definitions in the standard
- Any reference tooling, scripts, or templates published in this repository

The following are **out of scope**:

- Third-party repositories or tools referenced in the standard
- HuggingFace platform security issues (report these to HuggingFace directly)
- Security issues in models assessed using this standard (report these to the relevant model author)
- General AI safety concerns not directly related to the standard's content

---

## Attribution

Responsible reporters who identify genuine errors or vulnerabilities in this standard will be acknowledged in the document's Authors and Acknowledgements section (Section 13), unless they prefer to remain anonymous. We consider accurate, well-founded security reporting to be a valuable contribution to the project.

---

*This security policy is itself subject to revision. If you believe this policy is missing something important, please raise it as a GitHub Issue.*
