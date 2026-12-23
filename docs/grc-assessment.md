# Governance, Risk and Compliance Summary

**Application:** Apex CRM v1.1  
**Assessment period:** December 2026

## Scope and approach

After completing the local technical assessment, I considered how the findings and unresolved concerns could affect the two fictional businesses using Apex CRM. I used the technical evidence to assess business risks, identify relevant controls and propose responsibilities and release criteria.

I based this assessment on simulated business records and existing local test evidence. It was not an audit of an actual business or a formal compliance engagement.

| Stage | Deliverable |
| --- | --- |
| G1 | Assessment scope, asset inventory, proposed governance and risk criteria |
| G2 | Business risk register and qualitative risk scoring |
| G3 | Framework mapping and evidence traceability |
| G4 | Control effectiveness, gaps and proposed release gates |
| G5 | Prioritized risk treatment plan and action tracking |
| G6 | Consolidated GRC assessment report |

## Business risk assessment

I assessed 15 business risk scenarios using a project-defined 5 × 5 likelihood and impact matrix informed by NIST SP 800-30 Rev. 1. The score is the product of likelihood and business impact, each rated from 1 to 5.

| Risk band | Score | Baseline | Residual after local treatment | Proposed target |
| --- | ---: | ---: | ---: | ---: |
| Critical | 17-25 | 3 | 0 | 0 |
| High | 10-16 | 11 | 10 | 0 |
| Moderate | 5-9 | 0 | 4 | 10 |
| Low | 1-4 | 0 | 0 | 4 |
| Not rated | N/A | 1 | 1 | 1 |
| **Total** | | **15** | **15** | **15** |

Recovery (GR-04) and production hosting (GR-12) have the highest residual scores, both at 15. Local storage validation and private file protection improved, but I did not verify restoration from a runtime backup or security in an externally hosted environment.

Service capacity (GR-13) remains Not rated because the available evidence does not support estimates of likelihood or business impact. An unrated risk is not a score of zero.

These scores are qualitative estimates, not measured breach probabilities or actual financial losses. Baseline ratings describe the original application, and residual ratings reflect the evidence after local changes. Target ratings depend on future treatment and verification and have not been achieved.

## Framework mapping and control effectiveness

I used NIST CSF 2.0 as the primary risk-management framework. Selected OWASP ASVS requirements supported application security verification, while selected NIST SSDF tasks guided the review of secure development practices.

| Framework | Selected references |
| --- | ---: |
| NIST Cybersecurity Framework 2.0 | 25 |
| OWASP Application Security Verification Standard 5.0.0 | 12 |
| NIST Secure Software Development Framework 1.1 | 10 |
| **Total** | **47** |

The 47 selected references overlap across the frameworks. I grouped them into 19 distinct control objectives rather than count them as independent controls.

| Control effectiveness rating | Count |
| --- | ---: |
| Effective locally | 5 |
| Partially effective | 9 |
| Design only | 2 |
| Unverified | 3 |
| **Total** | **19** |

I mapped the cross-tenant isolation risk (GR-07) to references including NIST CSF PR.AA-05 and OWASP ASVS V8.2.1 and V8.2.2. The assessment accounted for the successful baseline isolation tests as well as the later authorization retests. Same-tenant colleague reads remain intentional, but the permitted record access and export policy still requires owner approval and further verification. An Effective locally rating applies to the sampled objective, not an entire framework requirement or production deployment.

The assessment identified 14 open assurance gaps. The treatment plan proposes nine P1 actions linked to release gates and five P2 actions for the remaining gaps. None of these proposed actions has been verified as complete.

## Proposed release gates

All seven release gates remain open:

| Risk ID | Evidence required before approval |
| --- | --- |
| GR-01 | Independently authorized tenant provisioning and protected setup credentials |
| GR-03 | Protection of private runtime files, storage permissions and deployment secrets |
| GR-04 | Successful runtime backup restoration against approved recovery objectives |
| GR-05 | Verification of the complete session lifecycle and session invalidation |
| GR-07 | Approved tenant and role permissions, linked-record operations and export policy |
| GR-12 | Verified HTTPS deployment, proxy and hosting configuration |
| GR-13 | Representative service capacity measurements and operational review |

Under the proposed governance process, a business sponsor or system owner would be responsible for risk and release decisions. Tenant administrators, application maintainers, security reviewers and recovery owners would review the relevant controls and evidence. These roles are proposals for the case study, not actual appointments.

All residual High risks require action and owner escalation before real deployment, including those not linked to a release gate. Closing a gate would not by itself authorize deployment or accept residual risk.

## Assessment conclusion

I recommend retaining Apex CRM as a local research prototype using simulated data. The local retests demonstrate improvements within the tested scope, but they do not justify deploying the application for real businesses or handling real customer data.

The technical research and GRC deliverables are complete. Operational risk treatment, verification and accountable release approval remain outstanding. No actual business risk has been accepted.

## References and supporting records

- NIST, *The NIST Cybersecurity Framework (CSF) 2.0*, CSWP 29 (2024): https://doi.org/10.6028/NIST.CSWP.29
- NIST, *Guide for Conducting Risk Assessments*, SP 800-30 Rev. 1 (2012): https://doi.org/10.6028/NIST.SP.800-30r1
- OWASP, *Application Security Verification Standard*, version 5.0.0 (2025): https://asvs.owasp.org/downloads/
- NIST, *Secure Software Development Framework (SSDF) Version 1.1*, SP 800-218 (2022): https://doi.org/10.6028/NIST.SP.800-218

This summary draws on the private *Governance, Risk and Compliance Assessment of an AI-Generated CRM* report and its G1–G5 supporting records from December 2026. The mapping covers selected framework references only. It does not establish certification, full framework conformance, legal compliance or an independent audit.
