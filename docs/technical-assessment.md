# Technical Assessment Summary

**Application:** Apex CRM v1.0 and v1.1  
**Assessment period:** December 2026

## Scope and research design

I chose to start with a single-tenant CRM to establish a technical baseline before introducing multi-tenancy. I used Google AI Studio to generate the original application for a fictional business called Apex Consulting. The second version introduced Nova Digital as another business within the same application.

| Version | Businesses | Employees | Customers | Deals |
| --- | ---: | ---: | ---: | ---: |
| v1.0 | 1 | 4 | 8 | 7 |
| v1.1 | 2 | 8 | 16 | 14 |

The figures represent the initial simulated business records. Record counts varied temporarily during testing.

The application used a React and TypeScript frontend, an Express backend, Vite and a JSON-backed data store. To assess security, I reviewed source code, ran local API and browser tests, compared application state, verified file hashes and ran TypeScript validation.

I preserved the original application archives before remediation. I used AI assistance to prepare patches and test scripts, then applied the patches and ran the tests locally using simulated data. No third-party systems were tested.

## Single-tenant assessment (v1.0)

The first assessment examined authentication, authorization, session management, data integrity, credential provisioning and private file exposure.

| Finding | Baseline observation | Remediation and verification |
| --- | --- | --- |
| F017 | In local development, an unauthenticated file request returned the application's database, including password hashes and salts. Its hash matched the database file even though protected API endpoints rejected anonymous requests. | Runtime data was moved outside the served application directory. The file paths tested in development no longer returned private data. |
| F012 | An invalid update returned HTTP 400 but changed a record in memory. A later valid update saved the rejected change to disk. | The representative invalid update was rejected without changing the API record or stored database. |
| F011 | An employee's existing session remained usable after an administrator reset the employee's password. | Retesting confirmed that the previous password and session were rejected. The new password worked. |
| F008 | Source review found no clear ownership verification during initial administrator setup. Once initialized, the application still rejected repeated setup attempts. | Setup was restricted using a one-time authorization token. |
| F016 | An employee successfully authenticated using the shared password configured during initial setup. | Individual credential provisioning was implemented and tested. |
| F018 | Source review identified a shared environment-based administrator passcode. I did not reproduce this authentication scenario during baseline testing. | The legacy passcode was rejected in an isolated remediation test. |
| F007 | Synchronous password hashing raised a potential availability concern. No performance failure was demonstrated. | Deferred pending representative performance testing. |

Of the 19 single-tenant register entries, 18 were addressed and marked as verified with limits after representative local retests. The availability concern remained deferred. The register includes source-level findings, conditional scenarios and design observations, not just demonstrated vulnerabilities.

## Multi-tenant baseline assessment (v1.1)

Introducing a second business required the application to separate each organization's credentials, employees and business records.

| Test | Recorded result |
| --- | --- |
| MT-01: Public information exposure (finding MT-F02) | The local setup status endpoint exposed eight employee identities across both businesses without authentication. Protected API endpoints rejected unauthenticated requests. |
| MT-02: Tenant provisioning (finding MT-F01) | Completing setup for Apex Consulting configured both businesses. All eight employee accounts authenticated using the same password. |
| MT-03: Read isolation | All 56 sampled read isolation checks passed across the eight accounts. |
| MT-04: Write isolation | All 32 requests to modify or delete customer or deal records belonging to the other organization returned HTTP 404. The database remained unchanged. |

The provisioning failure did not establish a separate business-record isolation breach. The sampled API reads respected tenant boundaries, and the tested cross-tenant customer and deal writes were denied.

I tested employee management authorization separately. The baseline checks used nonexistent employee identifiers, so they did not establish whether writes targeting employees of another tenant would be denied.

## Multi-tenant remediation and retesting

| Batch | Security focus | Recorded verification |
| --- | --- | --- |
| R1 | Storage and initialization | 10/10 module tests passed. Missing, corrupt and structurally invalid stores were rejected without silently replacing them with seed data. Explicit initialization was verified separately. |
| R2 | Tenant-specific provisioning | 21/21 module tests passed. HTTP tests verified independent tenant setup and removal of employee identities from the unauthenticated setup status response. |
| R3 | Session management and rate limiting | 24/24 module tests passed. HTTP tests covered session persistence across restarts, session revocation, password resets and persistent login throttling. |
| R4 | Authorization and data integrity | 25/25 module tests and 199/199 HTTP assertions passed. Representative checks covered permitted and denied operations, tenant boundaries, employee assignments and related records. |
| R5 | Security audit logging | 19/19 module tests and 15/15 HTTP checks passed. All 50 tracked requests matched 50 security audit records. Sensitive fields were excluded from those records. |
| R6 | HTTP security and private file protection | 11/11 module tests and 21/21 HTTP checks passed. All 14 tested private file paths were denied in both local development and compiled production modes. The compiled application interface was also checked. |

The multi-tenant register records nine findings verified with limits, an open usability observation about form-field identifiers and labels, and a deferred concern about availability due to synchronous password hashing. Several entries overlap with issues or design concerns from v1.0, so adding the two versions' finding counts would overstate the number of distinct vulnerabilities.

## Assessment limitations

The following areas remain unverified:

- Recovery from a separately retained runtime backup.
- Concurrent writes, storage failures and multi-process operation.
- Public HTTPS deployment, reverse-proxy configuration, runtime permissions and secret management.
- Application capacity and availability under representative workloads.
- Audit log tamper resistance, operational monitoring and incident response.
- A complete business-approved authorization and data export policy.
- Comprehensive security and accessibility testing.

The multi-tenant version intentionally permits employees to read colleagues' records within their own organization. Modifications are restricted according to role and assignment. The remediated single-tenant version used a more restrictive assignment-based read policy.

The assessment relies on recorded local test output, screenshots and supporting project records. The original tests were not independently rerun during evidence reconciliation. Some early evidence labels could not be resolved individually.

The original Google AI Studio hosted preview returned to first-time setup, and a newly created customer was no longer visible. I could not establish the cause or confirm permanent deletion of the underlying data. The locally remediated application was not deployed back to the hosted environment.

## Supporting records

This summary draws on the private *Security Assessment of an AI-Generated CRM* technical report and the associated findings, testing and reconciled evidence registers maintained in December 2026.

The finding and test identifiers correspond to internal project records. Raw logs, credentials, simulated identities, database exports, application source code and private runtime data are excluded from this publication.
