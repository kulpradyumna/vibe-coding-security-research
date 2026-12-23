# Security Assessment of an AI-Generated CRM

**Vibe Coding Security Research | Pradyumna Pramod Kulkarni | December 2026**

I used Google AI Studio to generate a customer relationship management (CRM) application, then assessed how well it protected employee accounts, customer records and business boundaries. I started with one fictional business, then introduced a second to examine the additional security requirements of multi-tenancy.

The project covers local security testing, AI-assisted remediation, regression verification and a governance, risk and compliance (GRC) assessment.

## Project at a glance

| Area | Details |
| --- | --- |
| Application | Apex CRM, a fictional business CRM |
| Versions | v1.0 (single-tenant) and v1.1 (multi-tenant) |
| Technology | Google AI Studio, React, TypeScript, Express, Vite, JSON storage, Node.js and PowerShell |
| Environment | Controlled local instances using simulated business records |
| Research focus | Application security, tenant isolation, data integrity, secure development and GRC |

## Key findings

| Finding | Recorded observation |
| --- | --- |
| F017: Private file exposure | An unauthenticated local development request returned the v1.0 database even though protected API endpoints rejected anonymous requests. |
| F012: Data integrity | An invalid update returned HTTP 400 but changed cached data. A later valid update saved the rejected change to disk. |
| F011: Session management | A password reset did not invalidate an existing employee session in v1.0. |
| MT-F02: Employee information exposure (test MT-01) | The original v1.1 setup status endpoint exposed eight employee identities across both businesses without authentication. Protected API endpoints rejected anonymous requests. |
| MT-F01: Tenant provisioning (test MT-02) | Completing setup for one business configured both organizations. All eight employee accounts authenticated using the same password. |

The provisioning mechanism failed, but all sampled cross-tenant read and customer/deal write isolation tests passed. I needed to test credential provisioning and record authorization separately rather than treat either result as proof about the other control.

## Testing and remediation

I preserved the original application archives with their SHA-256 fingerprints before modifying separate working copies. I used AI assistance to prepare remediation patches and test scripts. I then applied the patches, ran local API and browser tests, compared application state and recorded the results.

```mermaid
flowchart LR
    A[AI-generated application] --> B[Preserve original]
    B --> C[Security assessment]
    C --> D[Remediation in separate copy]
    D --> E[Retest and document evidence]
    E --> F[GRC assessment]
```

| Measure | Recorded outcome |
| --- | --- |
| Single-tenant findings and observations | 19 registered, 18 addressed and verified within representative local scope, one deferred availability concern |
| Original multi-tenant read isolation | 56/56 sampled checks passed |
| Original multi-tenant write isolation | 32/32 expected cross-tenant customer/deal write denials |
| Multi-tenant remediation | Six batches (R1–R6) |
| Authorization regression (R4) | 199/199 HTTP assertions passed |
| Security audit correlation (R5) | 50 tracked requests matched 50 security audit records |
| Private file protection (R6) | 14/14 tested paths denied in each of the local development and compiled production modes |

These figures represent recorded test conditions and register entries. They do not count distinct exploitable vulnerabilities or establish overall application security.

## Governance, risk and compliance

After the technical assessment, I considered how the findings and unresolved concerns could affect the two businesses. The GRC phase used selected references from NIST CSF 2.0, OWASP ASVS 5.0.0 and NIST SSDF 1.1. I used a project-defined qualitative risk matrix informed by NIST SP 800-30 Rev. 1.

| Assessment measure | Result |
| --- | ---: |
| Business risk scenarios | 15 |
| Selected framework references | 47 |
| Distinct control objectives | 19 |
| Open assurance gaps | 14 |
| Open proposed release gates | 7 |

Ten residual risks remain High, four Moderate and one Not rated. I recommend retaining Apex CRM as a local research prototype. Backup restoration, external hosting and transport, capacity testing and operational review remain outstanding. None of the seven proposed release gates has been closed.

## Repository contents

| Document | Purpose |
| --- | --- |
| [Executive brief](docs/executive-brief.pdf) | One-page project and risk overview |
| [Portfolio case study](docs/portfolio-case-study.md) | Research journey, personal contribution and lessons learned |
| [Technical assessment](docs/technical-assessment.md) | Findings, test results, remediation and technical limitations |
| [GRC assessment](docs/grc-assessment.md) | Business risks, framework mapping, controls and proposed release criteria |

## Scope and limitations

This repository contains documentation only. I conducted local security testing with simulated business data. No third-party systems were tested, and the remediated CRM was not deployed publicly. The recorded tests were not independently rerun during evidence reconciliation.

The full technical and GRC reports, source code, raw logs, screenshots, credentials, databases, authentication state and other private research artifacts are retained separately.

The results apply to Apex CRM as tested. This single case study is not a benchmark of AI coding tools, evidence that AI caused the findings, a compliance assessment of a real business or proof of production readiness.
