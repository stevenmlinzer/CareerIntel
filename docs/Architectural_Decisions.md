# Architectural Decision Register (ADR)

**Version 0.2 — 2026-12-30**

IDs are CareerIntel-local and do not refer to any other project's ADRs. Acceptance follows the conversation, including partially accepted principles. This register preserves unresolved details rather than treating related agreements as blanket approval.

## DEC-001 — Mandatory Eligibility Before Relevance Scoring

**Status:** Proposed.

Evaluate strict eligibility and candidate-defined hard exclusions before comprehensive relevance and competitiveness scoring. Pass continues; uncertain investigates; fail documents reason and excludes, subject to unresolved review rules. Rationale: a high technical match must not mask a mandatory clearance or other hard requirement; reduces wasted effort and computation. Final exclusion approval and treatment of uncertainty remain open.

## DEC-002 — Granular Technology Matching

**Status:** Proposed as ADR; underlying requirement accepted.

Perform individual technology assessments before calculating an aggregate technical match. User explicitly requested technical matching broken down into specific technologies. Exact aggregation, weighting and taxonomy implementation remain open.

## DEC-003 — Independent Responsibility Assessment

**Status:** Proposed as ADR; underlying requirement accepted.

Assess nature, level, scope and complexity of responsibilities independently of technical proficiency, years and titles. The user explicitly requested comparison of candidate responsibilities with those required by the job. Level scale, dimensional scoring and aggregation remain open.

## DEC-004 — Demonstrated Capability Versus Career Preference

**Status:** Proposed.

Distinguish capability from desired future responsibilities. Avoid treating a deliberate change in scope or career direction as automatic mismatch. Proposed historical/current/desired/willing/avoid profile fields require review.

## DEC-005 — Persistent Directional Technology Equivalency Repository

**Status:** Accepted — directional relationship principle; some safeguards proposed.

Maintain independently directional source-to-target technology relationships, where source is candidate experience and target is job requirement. Forward and reverse percentages may differ and administrators can define either/both. Do not infer the reverse automatically. Persistence and administrator control also follow DEC-009. Non-transitivity was explicitly introduced as a proposed safeguard and remains open; example percentages are not validated. Rationale: learning difficulty, shared concepts, functionality, specialized skills and ecosystems can differ between directions.

## DEC-006 — Requisition-Specific Technology Transferability

**Status:** Proposed as ADR; underlying business rules accepted.

Distinguish intrinsic equivalency from effective transferability based on the requisition. Specific technology requested uses baseline; preferred technology with explicitly acceptable alternative is above baseline and below 100%; equally acceptable alternatives are 100%; strict exclusive technology requirement is not satisfied by the alternative. The four-class structured output is accepted under DEC-008. Wording ambiguity, contextual baselines and edge cases remain open.

## DEC-007 — Agentic Assessment and Deterministic Calculation

**Status:** Proposed.

Agent interprets employer wording and assesses relationships/adjustments; deterministic layer calculates and validates bounded results. The formula T = E + (1 − E) × A is proposed, not approved. A separate logical Technology Equivalency Agent was proposed, but DEC-008 assigns classification output to the Job Analysis Agent. Deployment and division of responsibility remain open.

## DEC-008 — Agentic Technology Requirement Classification

**Status:** Accepted.

The Job Analysis Agent shall classify individual technology requirements into the four established classifications as structured output: TR-01 exclusive, TR-02 requested, TR-03 preferred with acceptable substitution, TR-04 equally acceptable alternatives. Human review and override capabilities are available; routine manual classification of every technology is not required. Final confidence thresholds and HITL policy remain open.

## DEC-009 — Administrator-Controlled Technology Equivalency Repository

**Status:** Accepted.

Provide administrator-facing capability to create and maintain technology equivalency relationships. Maintain persistent relationships independent of application code, candidate profiles and individual requisitions. Administrator can define directional values. Proposed versioning, review queues, provisional usage and fine-grained permissions remain open.

## DEC-010 — Separation of Baseline Equivalency and Job-Specific Transferability

**Status:** Proposed.

Master baseline values remain separate from agent-determined requisition-specific assessments. Individual overrides do not automatically change master records. The baseline/effective distinction itself is accepted (TE-004); the governance mechanics and permissions remain proposed.

## DEC-011 — Multidimensional Technology Equivalency Assessment

**Status:** Accepted.

Establish equivalency using five factors: learning curve, breadth of functionality, shared concepts, specialized skills and ecosystem differences. Consider independently in each direction, document rationale, expose criteria in admin interface, and apply them to agent and administrator assessments. Relative weights, scoring, aggregation, override behavior and validation are deferred to detailed design, before component implementation.

## DEC-012 — Project Development Sequence

**Status:** Accepted. **Date:** 2026-12-30.

Seven formal phases: business requirements and conceptual design; detailed functional design; technical architecture; implementation; testing/validation; pilot deployment; continuous improvement. Resolve component business rules before coding; document unresolved decisions and defer to the proper phase; validate against requirements and acceptance criteria; refine after pilot. Maintain separate BRR, ADR and ODR. Phase 1 is in progress. The original eight-item feature roadmap is separate and proposed.

## DEC-013 — CareerIntel Development Environment and Repository

**Status:** Accepted. **Date:** 2026-12-30.

EC2 is the primary development environment. A Mac is used as the VS Code Remote SSH client. The GitHub repository is `stevenmlinzer/CareerIntel`; the verified project root is `/home/ubuntu/CareerIntel`. These identify the working environment and source repository; deployment architecture beyond this development setup remains open.

## DEC-014 — Separation of Discovery, Ingestion and Analysis

**Status:** Proposed.

Treat finding potential job postings, capturing/preserving their content, and analyzing requisitions as distinct responsibilities. This is a conceptual separation and does not by itself require separate agents, services or deployment boundaries. Detailed workflow and agent ownership remain open.

## DEC-015 — Canonical Requisition Repository

**Status:** Proposed.

Maintain a canonical repository of requisitions, source provenance and requisition versions to support deduplication and shared analysis. The existence of a shared job repository is accepted separately by DEC-017; canonical identity, version representation, retention and repository implementation remain proposed/open.

## DEC-016 — Administrator-Managed Discovery Sources

**Status:** Proposed.

Provide administrator management of the catalog/configuration of discovery sources, including source status and relevant access or operational metadata. The details of authorization, source onboarding, permissions and monitoring remain open. This proposal is distinct from the accepted shared job repository principle in DEC-017.

## DEC-017 — Shared Job Repository and Candidate-Independent Job Analysis

**Status:** Accepted. **Date:** 2026-12-30.

Maintain a shared job repository. Objectively analyze each unique requisition version once and reuse that job analysis across candidates. The Job Analysis Agent produces candidate-independent technology classifications. The Candidate Matching Agent applies each candidate's individual experience and directional technology equivalencies. Eligibility, relevance, competitiveness, technology transferability, barriers and application recommendations remain candidate-specific. Candidate-initiated discovery may contribute a job to the shared repository (JD-024). This decision does not establish source permissions, canonical identity/version algorithms, concurrency design, privacy controls or implementation details.

## DEC-018 — Reuse and Reevaluation Triggers

**Status:** Accepted. **Date:** 2026-12-30.

Apply the following behavior:

| Change/event | Required response |
|---|---|
| A new candidate discovers an existing job | Reuse the existing job analysis and evaluate the new candidate. |
| Candidate résumé, certification or clearance changes | Reuse job analysis and reevaluate that candidate. |
| Administrator changes a technology equivalency | Reuse job analysis and reevaluate affected candidates. |
| Employer changes requisition requirements | Reanalyze the job and reevaluate affected candidates. |
| Duplicate discovery | Neither reanalyze the job nor reevaluate candidates solely due to the duplicate. |
| Employer withdraws a job | Update posting status and the candidate recommendation; retain the analysis/history as appropriate. |
| Analysis methodology changes | Potentially reanalyze and reevaluate; determine affected scope during design. |

This specifies required outcomes, not scheduling, material-change detection, invalidation, concurrency, notification or implementation mechanics.

## Status summary

| Decision | Register status |
|---|---|
| DEC-001 | Proposed |
| DEC-002 | Proposed ADR; accepted requirement |
| DEC-003 | Proposed ADR; accepted requirement |
| DEC-004 | Proposed |
| DEC-005 | Accepted directional principle; non-transitivity proposed |
| DEC-006 | Proposed ADR; accepted user rules |
| DEC-007 | Proposed |
| DEC-008 | Accepted |
| DEC-009 | Accepted |
| DEC-010 | Proposed |
| DEC-011 | Accepted |
| DEC-012 | Accepted |
| DEC-013 | Accepted |
| DEC-014 | Proposed |
| DEC-015 | Proposed |
| DEC-016 | Proposed |
| DEC-017 | Accepted |
| DEC-018 | Accepted |
