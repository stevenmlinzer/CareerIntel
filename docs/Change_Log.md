# Change Log

**Current version:** v0.11 — 2027-01-01

**Previous baseline:** v0.10 — 2026-12-31

This chronology follows conversational sequence, not individual message timestamps. The initial documentation baseline was v0.1; sequence 13 records v0.2, sequence 14 records v0.3, sequence 15 records v0.4, sequence 16 records v0.5, sequence 17 records v0.6, sequence 18 records v0.7, sequence 19 records v0.8, sequence 20 records v0.9, sequence 21 records v0.10 and sequence 22 records v0.11.

| Sequence | Change | Result / status |
|---|---|---|
| 1 | Put Claims Decision aside; initiate distinct job-search project. | Independent scope |
| 2 | Define 13-section proposal, candidate portal, agents, matching, application support, roadmap and metrics. | Vision and high-level architecture subsequently accepted; details pending |
| 3 | Add candidate clearance constraints, current/expired TS and TS/SCI, hard and soft exclusions. | Core user requirement; CP-001–011 and DEC-001 proposed details |
| 4 | Break technology matching into specific technologies; compare candidate and job responsibility levels independently. | Core requirements accepted; CP-012–017, JM-001–006, DEC-002–004 introduced |
| 5 | Add percentage-based baseline and requisition-specific technology transferability. | User rules accepted; TE-001–013, DEC-005–007 introduced; formula illustrative |
| 6 | Discuss four requirement classifications and HITL interface. | Classifications defined; detailed human-review policy proposed |
| 7 | Agree classification is structured output of Job Analysis Agent; add administrator equivalency maintenance. | DEC-008 and DEC-009 accepted; TE-014–022 and DEC-010 added |
| 8 | Agree source/target direction; learning difficulty, breadth, concepts, specialized skills and ecosystem differences. | DEC-005 directional principle accepted; EF-001–005 and DEC-011 accepted |
| 9 | Clarify five scoring decisions are deferred to detailed functional design, before implementation. | OD-001–005 open |
| 10 | Accept seven-phase development sequence and three project registers. | DEC-012 accepted; Phase 1 in progress |
| 11 | Ask whether proposal is written separately. | Documentation plan proposed; discussion had not been consolidated |
| 12 | Request package with 13 sections, registers, README, plan and change log; ZIP and Word, version 0.1. | This documentation baseline prepared |
| 13 | Update documentation to v0.2; establish the EC2/Remote SSH/GitHub working environment (DEC-013); review Section 4 and record shared job-analysis principles and reevaluation behavior (DEC-017–018, JD-001–024, JM-007–010). | Section 4 reviewed; detailed proposals remain open; Section 5 next; Phase 1 continues |
| 14 | Update documentation to v0.3; add cross-cutting authentication, user management and mutually exclusive Administrator/Candidate access; record DEC-019–025 and accepted Cognito configuration; document candidate-controlled application workflow, separate requisition/application statuses and employment acceptance tracking; extend BRR and ODR. | Phase 1 continues; Section 5 remains next; no application code, AWS resources, ZIP, commit or push |
| 15 | Update documentation to v0.4; review Section 5; add proposed DEC-026–030 and accepted DEC-031–036; extend BRR with JM-011–037, IE-001–005 and EQ-001–015; extend ODR with assessment questions and explicit inconsistencies; update project status and next section. | Section 5 reviewed; Section 6 — Employment Barrier Analysis next; Phase 1 continues; documentation-only, no application code, AWS resources, ZIP, commit or push |
| 16 | Update documentation to v0.5; review Section 6; add proposed DEC-037–040 and accepted DEC-041; extend the BRR with EB-001–018; expand ODR barrier and career-improvement decisions; update architecture and status. | Section 6 reviewed; Section 7 — Resume Intelligence next; Phase 1 continues; documentation-only, no application code, AWS resources, ZIP, commit or push |
| 17 | Update documentation to v0.6; review Section 7; add proposed DEC-042–046 and accepted DEC-047; extend the BRR with RI-001–020; expand ODR resume selection, parsing, templates, validation, workflow, versioning, scoring, ATS and export decisions. | Section 7 reviewed; Section 8 — Cover Letter Generation next; Phase 1 continues; documentation-only, no application code, AWS resources, ZIP, commit or push |
| 18 | Update documentation to v0.7; review Section 8; add proposed DEC-048–052 and accepted DEC-053; extend the BRR with CL-001–021; expand ODR cover-letter research, quality, questions, disclosure, templates, export, validation, versioning and reevaluation decisions. | Section 8 reviewed; Section 9 — Candidate Dashboard next; Phase 1 continues; documentation-only, no application code, AWS resources, ZIP, commit or push |
| 19 | Update documentation to v0.8; review Section 9; add proposed DEC-054–057 and accepted DEC-058–059; extend the BRR with CD-001–022; expand ODR dashboard layout, prioritization, filters, thresholds, run controls, notifications, workflow, metrics, accessibility and responsive design. | Section 9 reviewed; Section 10 — Technology Stack next; Phase 1 continues; documentation-only, no application code, AWS resources, ZIP, commit or push |
| 20 | Update documentation to v0.9; accept Section 10 and DEC-060–071; document the modular-monolith architecture, separate background worker, initial OpenAI stack, PostgreSQL, private S3 storage, Docker and testing approach; retain unresolved implementation choices in the ODR. | Section 10 reviewed and accepted; Section 11 — Development Roadmap next; Phase 1 continues; documentation-only, no application code, AWS resources, ZIP, commit or push |
| 21 | Update documentation to v0.10; accept Section 11 and DEC-072–079; document the nine-milestone roadmap, MVP scope and incremental pilot strategy; preserve historical roadmap context and retain unresolved schedules, staffing, pilot, budget and acceptance thresholds in the ODR. | Section 11 reviewed and accepted; Section 12 — Success Metrics next; Phase 1 continues; documentation-only, no application code, AWS resources, ZIP, commit or push |
| 22 | Update documentation to v0.11; accept Section 12 and DEC-080–090; document the success-measurement framework, independent evaluation categories, mandatory quality gates and evaluation traceability; retain provisional numerical targets and unresolved implementation details in the ODR. | Section 12 reviewed and accepted; Section 13 — Project Establishment next; Phase 1 continues; documentation-only, no application code, AWS resources, ZIP, commit or push |

## Editorial and verification notes

- Original illustrative UI mockups are represented by functional descriptions, fields and examples rather than executable prototypes.
- Approval scope and inconsistencies are recorded explicitly in ADR and ODR, including strict eligibility vs score, missing approval mechanics, formula edge cases, and the two distinct development sequences.
- No sample equivalency percentage, scoring formula, technology stack or feature roadmap is promoted to approved production configuration.
- No external research, application-code changes, live job discovery, platform deployment or integration occurred for this documentation revision.
- The v0.2 update does not implement source access, shared-repository behavior, job analysis or reevaluation. Proposed discovery/ingestion requirements and open implementation decisions remain explicitly labeled.
- The v0.3 update is documentation-only. It records accepted authentication and workflow requirements alongside proposed implementation controls and open decisions; it does not provision Cognito, implement identity/access controls, or change application behavior.
- The v0.4 update is documentation-only. It records Section 5 principles and their approval statuses, retains unresolved detail in the ODR, and does not implement application behavior, provision AWS resources, create a ZIP, commit or push.
- The v0.5 update is documentation-only. It records Section 6 proposals and acceptance statuses, retains unresolved barrier and career-improvement detail in the ODR, and does not implement application behavior, provision AWS resources, create a ZIP, commit or push.
- The v0.6 update is documentation-only. It records Section 7 proposals and acceptance statuses, retains unresolved resume-intelligence detail in the ODR, and does not implement application behavior, provision AWS resources, create a ZIP, commit or push.
- The v0.7 update is documentation-only. It records Section 8 proposals and acceptance statuses, retains unresolved cover-letter detail in the ODR, and does not implement application behavior, provision AWS resources, create a ZIP, commit or push.
- The v0.8 update is documentation-only. It records Section 9 proposals and acceptance statuses, retains unresolved dashboard detail in the ODR, and does not implement application behavior, provision AWS resources, create a ZIP, commit or push.
- The v0.9 update is documentation-only. It records acceptance of Section 10 and DEC-060–071, retains unresolved architecture and infrastructure detail in the ODR, and does not implement application behavior, provision AWS resources, create a ZIP, commit or push.
- The v0.10 update is documentation-only. It records acceptance of Section 11 and DEC-072–079, retains unresolved planning and pilot detail in the ODR, and does not implement application behavior, provision AWS resources, create a ZIP, commit or push.
- The v0.11 update is documentation-only. It records acceptance of Section 12 and DEC-080–090, retains numerical targets as provisional and unresolved implementation detail in the ODR, and does not implement application behavior, provision AWS resources, create a ZIP, commit or push.
- Future revisions should record date, change, decision/requirement IDs, approval status and rationale.
