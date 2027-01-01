# Project Development Plan

**Version 0.13 — 2027-01-01**

## Accepted methodology (DEC-012)

| Phase | Development stage | Status | Intended outputs |
|---|---|---|---|
| 1 | Business requirements and conceptual design | Conceptual review complete; audit and formal closure approval pending | Proposal, BRR, ADR, ODR, stakeholder/candidate workflow review |
| 2 | Detailed functional design | Pending | Business rules, matching and equivalency models, scoring definitions, workflows, acceptance criteria |
| 3 | Technical architecture | Pending | Data models, agent contracts, APIs, security design, deployment choices |
| 4 | Implementation | Pending | Code, integration, unit and integration tests |
| 5 | Testing and validation | Pending | Acceptance tests, factual and scoring validation, calibration |
| 6 | Pilot deployment | Pending | Real-world jobs, candidate experience, operational monitoring |
| 7 | Continuous improvement | Pending | Improvements informed by observed outcomes |

The phases are accepted. Output descriptions are planning elaborations. No dates, staffing, cost or sprint commitments have been made. Resolve the rules for each component before coding; refine after testing with documented changes.

## Phase 1 section review matrix

| Original section | Review status |
|---|---|
| 1 Vision | Accepted |
| 2 Architecture | Accepted as working baseline; detailed revisions proposed |
| 3 Candidate profile | Reviewed; detailed proposals remain open; clearance, technology and responsibility requirements added |
| 4 Discovery and ingestion | Reviewed; detailed proposals remain open |
| 5 Relevance and competitiveness | Reviewed; accepted principles DEC-031–036; proposed principles and detailed decisions remain in ODR |
| 6 Employment barriers | Reviewed; detailed proposals remain open; DEC-037–040 proposed and DEC-041 accepted |
| 7 Résumé intelligence | Reviewed; detailed proposals remain open; DEC-042–046 proposed and DEC-047 accepted |
| 8 Cover letter | Reviewed; detailed proposals remain open; DEC-048–052 proposed and DEC-053 accepted |
| 9 Dashboard | Reviewed; detailed proposals remain open; DEC-054–057 proposed and DEC-058–059 accepted |
| 10 Technology stack | Reviewed and accepted; DEC-060–071 accepted; implementation details remain open |
| 11 Roadmap | Reviewed and accepted; DEC-072–079 accepted; schedules and thresholds remain open |
| 12 Success metrics | Reviewed and accepted; DEC-080–090 accepted; numerical targets remain provisional |
| 13 Project establishment | Reviewed and accepted; DEC-091–100 accepted; Phase 1 audit and closure approval pending |

All 13 original proposal sections have been reviewed. Conceptual review is complete. Documentation audit and formal project-owner closure approval remain pending.

The accepted development environment is EC2 with a Mac using VS Code Remote SSH (DEC-013). Section 4's accepted shared-repository and analysis-reuse principles (DEC-017) and reevaluation outcomes (DEC-018) are Phase 1 requirements; their implementation details remain deferred.

Version 0.12 records acceptance of Section 13 and DEC-091–100. The seven-phase methodology remains authoritative; implementation uses nine functional milestones, a bounded MVP and an incremental multi-candidate pilot. Security and isolation begin in Milestone 1, administrative configuration precedes qualification analysis and automated discovery follows validated core analysis. Success measurement, independent evaluation, document factual integrity and mandatory quality gates are required before pilot release. Numerical targets remain provisional pending detailed design, calibration and testing. Phase 1 conceptual review is complete; its audit and formal owner closure approval are pending. No schedules or deadlines are approved.

## Proposed Phase 2 functional design workstreams

Phase 2 is proposed planning only. This documentation does not commence Phase 2 design or implementation.

| Workstream | Scope |
|---|---|
| FD-01 Authentication, authorization and account lifecycle | Authentication, roles, account lifecycle, session and authorization rules |
| FD-02 Master candidate profile | Candidate profile schema, evidence, lifecycle and validation |
| FD-03 Technology and professional skill catalog | Catalog structure, taxonomy, proficiency and evidence |
| FD-04 Equivalency models and transferability calculations | Directional equivalencies, factors, calculations and uncertainty |
| FD-05 Job discovery, ingestion and structured analysis | Discovery authorization, ingestion, provenance, deduplication and analysis |
| FD-06 Mandatory eligibility and employment barriers | Mandatory criteria, barriers, uncertainty, evidence and release gates |
| FD-07 Experience, proficiency and responsibility assessment | Independent experience dimensions and responsibility evaluation |
| FD-08 Candidate relevance and competitiveness scoring | Relevance, competitiveness and recommendation rules |
| FD-09 Career improvement analysis | Independent recurring-gap and development analysis |
| FD-10 Resume intelligence | Resume selection, tailoring, evidence, validation and versioning |
| FD-11 Cover letter generation | Evidence-backed generation, quality, review and traceability |
| FD-12 Candidate dashboard and application lifecycle | Dashboard actions, pipeline, outcomes and reporting |
| FD-13 Administration and configuration management | Administrator configuration, audit, governance and permissions |
| FD-14 Agent workflows and reevaluation behavior | Agent contracts, orchestration, triggers, retries and reevaluation |
| FD-15 Success metrics, evaluation and acceptance criteria | Metric definitions, datasets, scoring, gates and traceability |
| FD-16 Usage Metering, Cost Attribution and Billing | Usage event definitions, cost-attribution rules, pricing configuration, aggregation, candidate/administrator reporting, billing export, reconciliation, usage limits and thresholds, authorization rules and acceptance criteria |

FD-16 depends on FD-01 Authentication, authorization and account lifecycle; FD-13 Administration and configuration management; FD-14 Agent workflows and reevaluation behavior; and FD-15 Success metrics, evaluation and acceptance criteria.

Each workstream shall produce detailed functional requirements, business rules, workflow definitions, decision tables where applicable, input/output definitions, validation rules, exception handling, representative scenarios and edge cases, requirements and architectural-decision traceability, and testable acceptance criteria.

Usage metering remains proposed Phase 2 planning only. Phase 1 remains open pending audit review and formal project-owner closure approval. No Phase 2 design or implementation is commenced.

## Accepted nine-milestone functional roadmap

| Milestone | Deliverables and completion criteria |
|---|---|
| 1 — Application Foundation | Backend, frontend, database/migrations, Cognito authentication/authorization, self-registration, administrator management, isolation, foundational usage metering, Docker, logging, error handling and automated testing; end-to-end foundational behavior and traceability |
| 2 — Candidate Profile Management | Master profile, history, technologies, skills, industry/domain experience, education, certifications, clearances, restrictions/preferences, independent experience dimensions and resume management; isolated, tested workflows |
| 3 — Administrative Configuration | Catalogs, directional equivalencies, qualification/substitution rules, history/auditability, reevaluation, usage/pricing configuration and administrator changes without source changes; enforceable, traceable configuration |
| 4 — Job Requisition Ingestion | Shared repository, manual entry/uploads/supported URLs, deduplication, versioning, Job Analysis Agent, structured outputs, source attribution/history and reuse; validated requisition capture and reuse |
| 5 — Candidate Qualification and Barrier Analysis | Eligibility, relevance, competitiveness, equivalencies, responsibilities, barriers, career improvement, evidence-backed recommendations and independent profile/resume analysis; accurate, isolated, evidenced and reevaluable outputs |
| 6 — Resume and Cover Letter Intelligence | Existing-resume tailoring, master-profile generation, candidate comparison/selection, hybrid letters, clarification questions, editing/approval/versioning/export and fabrication prevention; factual, approved and traceable documents |
| 7 — Candidate Dashboard and Application Tracking | Action-first dashboard, sorting, integrated analyses, preparation/submission/interviews/offers/employment tracking, outside-CareerIntel employment and candidate usage reporting; usable, isolated candidate workflow |
| 8 — Automated Job Discovery | Configured authorized sources/APIs/web ingestion/email, scheduling, deduplication, freshness, background processing and relevant evaluation; authorized, reusable and failure-aware discovery |
| 9 — Pilot Readiness | End-to-end integration and testing, independently reviewed AI evaluation, authorization/isolation, equivalency/barrier/factual/deduplication/failure validation, operational/cost measurement and mandatory quality gates; approved readiness criteria and provisional numerical calibration |

Each milestone requires defined deliverables, completion criteria, test coverage and requirement traceability.

## Minimum viable product and incremental pilot

The MVP includes authentication, profiles/resumes, administrator equivalencies, shared requisitions, manual and limited automated ingestion, qualification/competitiveness/barrier/career improvement analysis, resume/cover-letter intelligence, dashboard and application/employment tracking, usage metering, shared/candidate cost attribution, historical usage records, usage reporting and billing-data export. Large-scale crawling, advanced employer research, automated submission, automated invoicing, subscriptions, payment processing, commercial billing-platform integration, mobile applications and large-scale production infrastructure are deferred.

Pilot stages are one candidate, approximately 3–5 candidates and approximately 10–25 candidates. Stage 2 and Stage 3 counts are proposed planning targets. Multi-user authorization and isolation must be tested before live pilot use. Progression requires demonstrated quality, security, usefulness and operational readiness.

## Historical original functional delivery roadmap

The following eight-step roadmap was originally proposed. It is preserved for historical context and is superseded by the accepted nine-milestone roadmap above; it is not the current implementation commitment.

This eight-step feature roadmap is not the seven-phase methodology and does not override DEC-072–079. Candidate-initiated discovery may contribute jobs to the shared repository before automated discovery is built; step 5 describes a potential later automated-discovery feature, not a prerequisite for JD-024.

| Step | Feature deliverable |
|---|---|
| 1 | Candidate profile and master résumé management |
| 2 | Requisition ingestion and structured extraction |
| 3 | Eligibility, relevance and barrier analysis |
| 4 | Targeted résumé and cover letter |
| 5 | Automated web discovery and email ingestion |
| 6 | Application tracking and employer research |
| 7 | Feedback-based optimization |
| 8 | Multi-user deployment, security and scalability |

Security/privacy foundations need design before personal data collection even if multi-user rollout occurs later. Authentication and role requirements are now accepted; their detailed enforcement and broader privacy design remain to be resolved. This clarification is a planning note, not a change to the roadmap.

## Proposed phase checks

- Phase 1: review scope and distinguish accepted, proposed and open items.
- Phase 2: resolve relevant ODR entries; establish testable requirements and representative edge cases.
- Phase 3: agree data/agent/security boundaries and implementation approach.
- Phase 4: integrate and test against agreed contracts.
- Phase 5: verify mandatory eligibility, transferability, factual accuracy, deterministic rules, security, adversarial behavior and candidate review flows; run the approved separate acceptance suites.
- Phase 6: measure qualified and overall application-to-interview conversion, independent accuracy categories, productivity, career improvement, operational performance and costs; require all mandatory quality gates before pilot release.
- Phase 7: retain evaluation metrics, methodology versions and results; revalidate refinements and do not silently change scoring or metric methodology.

The proposed checks defer numerical calibration and detailed acceptance-test design to subsequent phases. Numerical performance targets remain provisional and do not override mandatory quality gates. Maintain the three project registers and change log throughout.
