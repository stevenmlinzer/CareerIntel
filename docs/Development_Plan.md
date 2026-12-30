# Project Development Plan

**Version 0.4 — 2026-12-30**

## Accepted methodology (DEC-012)

| Phase | Development stage | Status | Intended outputs |
|---|---|---|---|
| 1 | Business requirements and conceptual design | In progress | Proposal, BRR, ADR, ODR, stakeholder/candidate workflow review |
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
| 3 Candidate profile | Revised, under review; clearance, technology and responsibility requirements added |
| 4 Discovery and ingestion | Reviewed; detailed proposals remain open |
| 5 Relevance and competitiveness | Reviewed; accepted principles DEC-031–036; proposed principles and detailed decisions remain in ODR |
| 6 Employment barriers | Next for review |
| 7 Résumé intelligence | Pending |
| 8 Cover letter | Pending |
| 9 Dashboard | Pending |
| 10 Technology stack | Pending |
| 11 Roadmap | Pending |
| 12 Success metrics | Pending |
| 13 Project establishment | Working identity; remaining details pending |

Next original section to review: Section 6 — Employment Barrier Analysis. Section 4's detailed source, ingestion, identity, versioning, lifecycle and implementation decisions remain tracked as open; review does not make those proposals accepted. Section 5's scoring and other detailed questions are tracked in the ODR; the section review does not approve the proposed DEC-026–030.

The accepted development environment is EC2 with a Mac using VS Code Remote SSH (DEC-013). Section 4's accepted shared-repository and analysis-reuse principles (DEC-017) and reevaluation outcomes (DEC-018) are Phase 1 requirements; their implementation details remain deferred.

Version 0.4 records the Section 5 review and DEC-026–036. It preserves accepted principles separately from proposed assessment frameworks and unresolved scoring/design choices. Version 0.3's accepted cross-cutting authentication, user management and mutually exclusive role permissions (DEC-019, DEC-023–025), candidate-directed application decisions and employment outcome reporting (DEC-020–022) remain unchanged. These are Phase 1 requirements; Cognito integration, authorization enforcement and related implementation details remain unresolved or proposed as recorded in the BRR/ODR. Phase 1 remains in progress; Section 6 is next for review.

## Original functional delivery roadmap (proposed)

This eight-step feature roadmap is not the seven-phase methodology; it is a potential sequencing of implementation work after applicable design decisions are resolved. Candidate-initiated discovery may contribute jobs to the shared repository before automated discovery is built; step 5 describes a potential later automated-discovery feature, not a prerequisite for JD-024.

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
- Phase 5: verify mandatory eligibility, transferability, factual accuracy and candidate review flows.
- Phase 6: measure qualified application-to-interview conversion and prepare actionable feedback.
- Phase 7: version and revalidate refinements; do not silently change scoring.

The proposed checks do not specify unapproved acceptance thresholds. Maintain the three project registers and change log throughout.
