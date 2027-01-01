# Architectural Decision Register (ADR)

**Version 0.13 — 2027-01-01**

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

## DEC-019 — Authentication and Mutually Exclusive Role-Based Access Control

**Status:** Accepted. **Date:** 2026-12-30.

Require authentication for authorized application use and apply role-based access for exactly two mutually exclusive roles: Administrator and Candidate. Every authorized user belongs to exactly one role. Role-specific permissions are recorded in the v0.3 proposal and BRR. Detailed enforcement and identity-association implementation remain open (AUTH-016–018, AUTH-026–028).

## DEC-020 — Candidate-Initiated Go Forward Workflow

**Status:** Accepted. **Date:** 2026-12-30.

After discovery, evaluation and candidate review, the candidate may choose Go Forward, Defer or Decline. Go Forward authorizes proceeding to application preparation, but does not automatically submit an application. Candidate review precedes submission.

## DEC-021 — Separate Requisition and Candidate Application Status

**Status:** Accepted. **Date:** 2026-12-30.

Represent shared requisition lifecycle/status separately from each candidate's individual application lifecycle/status. A requisition may be shared across candidates; an individual candidate's choice or application outcome must not overwrite the shared requisition status.

## DEC-022 — Employment Outcome Tracking

**Status:** Accepted. **Date:** 2026-12-30.

Allow candidates to report employment acceptance, including employment associated with an opportunity found or pursued independently of CareerIntel. Employment attribution categories, outcome metrics and related notifications remain proposed/open (EO-003–005, ODR).

## DEC-023 — AWS Cognito User Pools

**Status:** Accepted. **Date:** 2026-12-30.

Use AWS Cognito User Pools under the stevenmlinzer AWS account in region us-east-1. Accepted configuration: verified email required; MFA not required; account recovery required; access and ID token lifetimes of 60 minutes each; refresh token lifetime of 24 hours; application inactivity timeout of 30 minutes; maximum continuous application session of 12 hours; password recovery code lifetime of 60 minutes. The exact pool name, login experience and detailed session/token enforcement remain open.

## DEC-024 — Exactly One Role per Authorized User

**Status:** Accepted. **Date:** 2026-12-30.

Roles are mutually exclusive. Every authorized user belongs to exactly one of Administrator or Candidate; conflicting or absent-role behavior and Cognito group implementation details remain open (AUTH-016, AUTH-026, ODR).

## DEC-025 — Controlled Administrator Creation

**Status:** Accepted. **Date:** 2026-12-30.

Candidates may self-register and receive only the Candidate role by default. Public Administrator registration and self-promotion are prohibited. After initial bootstrap, an existing Administrator must create subsequent Administrators. Secure initial bootstrap and prevention of administrative lockout remain open.

## DEC-026 — Independent Eligibility, Relevance and Competitiveness Assessments

**Status:** Proposed.

Assess eligibility, relevance and competitiveness as distinct dimensions. Do not represent competitiveness as an interview probability. Consider individual technologies and professional skills, industry and business-domain experience, education and credentials, responsibility alignment, experience duration, recency, proficiency, career preferences, compensation and work arrangements. The detailed scope, measures and aggregation remain open; no score or formula is accepted by this proposal.

## DEC-027 — Directional Professional Skill Equivalency

**Status:** Proposed; administrator skill-equivalency functionality already accepted.

Assess directional equivalency between professional skills as a proposed framework. The existing accepted administrator skill-equivalency functionality does not approve detailed skill assessment criteria, percentages, weighting, governance or scoring.

## DEC-028 — Mandatory Eligibility Separate from Weighted Scoring

**Status:** Proposed.

Evaluate mandatory eligibility separately from weighted scoring. This remains a proposal and must not silently be treated as accepted based on previous eligibility-first illustrations. See ODR for the interaction with existing TR classifications and DEC-001.

## DEC-029 — Confirmed Gaps Versus Unknown Information

**Status:** Proposed.

Distinguish a confirmed qualification gap from unknown, missing or unsubstantiated information. Missing information alone is not proof that the candidate lacks a qualification. Evidence standards and effects on scoring or review remain open.

## DEC-030 — Assessment Confidence Independent of Match Scores

**Status:** Proposed.

Maintain confidence in an assessment independently of match, relevance, competitiveness or equivalency percentages. Define confidence scales, evidence and downstream use during detailed design. Technology-equivalency confidence already remains distinct from its percentage under DEC-011.

## DEC-031 — Authoritative Master Profile and Independent Resume Alignment

**Status:** Accepted.

The master candidate profile is authoritative for substantiated qualifications. Independently assess how a selected resume presents those qualifications. A poorly written resume must not reduce the actual qualification assessment, and a well-written resume must not inflate qualifications. Detailed classifications for qualification, presentation, evidence, terminology, underrepresentation and overrepresentation gaps remain proposed.

## DEC-032 — Independent Experience Dimensions

**Status:** Accepted.

Independently evaluate total experience, recency, proficiency and level of responsibility; no dimension substitutes for another. Historical experience periods, overlapping-period calculation, current versus historical proficiency, period-specific responsibilities and scoring methodologies remain proposed or open.

## DEC-033 — Independent Industry and Business-Domain Equivalency

**Status:** Accepted.

Evaluate industry experience and business-domain experience independently and distinguish the two. Use directional equivalency percentages; forward and reverse percentages can differ. Extend the proposed administrator portal to technology, professional skill, industry and business-domain equivalency repositories. Assessment factors, weighting, governance and physical database structure remain open.

## DEC-034 — Explicit Education and Credential Qualification Rules

**Status:** Accepted.

Education and professional credentials use explicit qualification and substitution rules, not percentage equivalency alone. Mandatory degrees, certifications and occupational licenses must be satisfied according to employer requirements. Evaluate credential validity, expiration and acceptable alternatives.

## DEC-035 — Academic Education and Workplace Experience Are Separate

**Status:** Accepted.

Do not automatically convert academic degrees or certifications into years of workplace experience, proficiency, management experience or responsibility. Employer-authorized substitutions apply only to satisfying the stated requirement. Preserve and assess actual candidate experience independently.

## DEC-036 — Technology Competency Evidence Hierarchy

**Status:** Accepted.

Use the following as a guiding evidence hierarchy, not an inflexible scoring formula: (1) paid professional production experience; (2) paid professional development and implementation experience; (3) technology-specific professional certification; (4) substantial personal or open-source projects; (5) technology-specific academic coursework; (6) general academic degree; (7) self-reported familiarity. Consider depth, responsibility, complexity, recency and demonstrated accomplishments. Technology-specific certifications evidence knowledge but do not automatically satisfy professional experience requirements.

## DEC-037 — Evidence-Based Employment Barrier Classification

**Status:** Proposed.

Classify candidate employment barriers from supporting evidence and distinguish confirmed, supported, suspected and unknown classifications. Identify barrier categories and requisition-specific effects without inferring protected characteristics or unsupported employer motives. Observed associations are not established reasons for unsuccessful applications.

## DEC-038 — Independent Barrier Severity and Remediation Assessment

**Status:** Proposed.

Assess barrier severity independently from remediation difficulty. Barrier severity may be critical, high, moderate, low or informational. Independent remediation classification may be immediately addressable, short-term, long-term, conditional, not currently addressable or unknown. A severe barrier may be easy or difficult to remediate, and a minor barrier may require substantial time or external conditions.

## DEC-039 — Requisition-Specific and Cumulative Candidate Barrier Analysis

**Status:** Proposed.

Analyze barriers for each requisition independently and aggregate recurring barriers across requisitions for candidate review. Preserve requisition-specific evidence and outcomes; cumulative findings may identify patterns but do not silently change a different requisition's eligibility or application recommendation.

## DEC-040 — Employment Outcome Feedback and Barrier Reevaluation

**Status:** Proposed.

Use application, interview and employment outcome information to reevaluate barriers when relevant authorized information changes. Distinguish observed associations from proven reasons for unsuccessful applications. Handle missing or incomplete employer feedback explicitly, and do not treat silence or generic outcomes as confirmed causes.

## DEC-041 — Independent Job Evaluation and Career Improvement Functions

**Status:** Accepted.

CareerIntel shall support both individual job evaluation and career improvement analysis as independent functions. Job evaluation assesses individual eligibility, relevance, competitiveness, barriers and application recommendations. Career improvement assesses recurring barriers, professional development opportunities, search strategy and longer-term career objectives. They may share authorized information but shall produce separate assessments and recommendations. Career development suggestions shall not automatically alter candidate qualification assessments.

## DEC-042 — Multiple Base Resumes and Automated Resume Selection

**Status:** Proposed.

Support multiple candidate-provided base resumes tailored to different career objectives and recommend an appropriate base resume for a requisition. Selection methodology, ranking and candidate override behavior remain open.

## DEC-043 — Evidence-Based Resume Generation and Factual Validation

**Status:** Proposed.

Resume generation shall use substantiated master-profile information and the selected requisition. Propose and explain modifications from evidence, validate factual claims, and prevent fabrication or unsupported qualification, accomplishment, credential, history or metric claims. Existing truthfulness safeguards remain accepted.

## DEC-044 — Candidate Review and Approval of Tailored Resumes

**Status:** Proposed.

Candidates shall be able to review, accept, reject or revise proposed resume modifications and approve the final resume before use or submission.

## DEC-045 — Requisition-Specific Resume Versioning and Submission History

**Status:** Proposed.

Maintain resume version history and associate approved requisition-specific resumes with their requisitions. Preserve the exact version that was submitted and the related approval and submission history.

## DEC-046 — Independent Resume Optimization and Alignment Reassessment

**Status:** Proposed.

Reevaluate resume alignment independently from the master-profile qualification assessment. Presentation optimization shall not inflate qualifications or reduce the assessment of substantiated qualifications.

## DEC-047 — Tailoring Existing Resumes and Generating New Resumes

**Status:** Accepted.

Support both tailoring an existing resume and generating a new requisition-specific resume from substantiated master-profile information. Allow candidates to compare alternatives and select their preferred resume.

## DEC-048 — Requisition-Specific, Evidence-Based Cover Letter Generation

**Status:** Proposed.

Generate a cover letter for the specific requisition using substantiated candidate evidence and the requisition's requirements. Prioritize requirement-specific content and preserve consistency with the selected resume.

## DEC-049 — Employer Research and Candidate Personalization

**Status:** Proposed.

Use employer research and candidate preferences to personalize cover letters. Retain verifiable source provenance for employer claims and avoid unsupported employer motives or sensitive inferences.

## DEC-050 — Independent Cover Letter Quality Assessment

**Status:** Proposed.

Assess cover letter quality independently from job qualification, resume alignment and application recommendation. Quality assessment shall not silently alter candidate qualifications or eligibility.

## DEC-051 — Candidate Review and Approval of Cover Letters

**Status:** Proposed.

Require candidate review, revision and approval of cover letters. Preserve the candidate's authority to edit or reject generated content.

## DEC-052 — Cover Letter Versioning and Application Traceability

**Status:** Proposed.

Maintain requisition-specific cover-letter version history and preserve previously submitted letters. Associate the approved and submitted version with its application where available.

## DEC-053 — Hybrid Cover Letter Generation

**Status:** Accepted.

Generate an initial cover-letter draft automatically using substantiated candidate information and the requisition. Ask targeted questions when additional candidate input can improve personalization. Incorporate candidate-confirmed motivation and relevant accomplishments. Offer newly disclosed qualifications for inclusion in the master profile rather than silently modifying it. Allow candidate review and revision.

## DEC-054 — Action-Oriented Candidate Dashboard

**Status:** Accepted principle; implementation details proposed.

Provide a role-specific candidate dashboard that presents actionable opportunity summaries, supporting evidence and candidate-directed actions. Layout, prioritization rules and detailed controls remain open.

## DEC-055 — Candidate-Controlled Discovery and Evaluation Execution

**Status:** Proposed.

Allow candidates to initiate discovery, evaluation and reevaluation runs and inspect run status and results. Reuse objective, candidate-independent job analyses while preserving candidate-specific assessments and history.

## DEC-056 — Candidate Application Pipeline and Task Management

**Status:** Proposed.

Provide candidate-specific application lifecycle and task management, including preparation, submission, interview and follow-up activities, while preserving separate requisition and application status.

## DEC-057 — Independent Career Improvement Dashboard

**Status:** Proposed; consistent with accepted DEC-041.

Provide a career improvement dashboard separate from the job evaluation dashboard. It may summarize recurring barriers and development opportunities but shall not automatically alter individual job qualification assessments.

## DEC-058 — Configurable Notifications and Dashboard Preferences

**Status:** Accepted for opportunity sorting; remaining details proposed.

Support candidate-configurable opportunity sorting and dashboard preferences. Notification methods, frequency and related controls remain open.

## DEC-059 — Action-First Default Dashboard and Candidate-Controlled Prioritization

**Status:** Accepted.

The default candidate dashboard shall prioritize actionable tasks, pending application preparation, upcoming interviews and newly identified relevant opportunities. Candidates may independently sort opportunities by relevance, competitiveness, posting date, compensation and other supported criteria. Sorting shall not modify underlying assessments or scores.

## DEC-060 — Python and FastAPI Backend Application Services

**Status:** Accepted.

**Decision:** Python and FastAPI shall provide backend application services.

**Rationale:** Python is suited to agent and document-processing workflows, while FastAPI provides a focused web-service framework.

**Implications:** Backend modules should expose typed APIs and structured validation; framework and dependency versions remain open.

**Remaining implementation questions:** Exact framework/dependency versions, API conventions, async boundaries and deployment configuration.

## DEC-061 — React, TypeScript and Vite Web Interface

**Status:** Accepted.

**Decision:** React and TypeScript shall provide the web application interface, with Vite as the frontend build tool.

**Rationale:** The stack provides a maintainable typed frontend and fast development build workflow.

**Implications:** Frontend modules shall communicate through backend APIs and respect role authorization and responsive/accessibility requirements.

**Remaining implementation questions:** Component architecture, frontend state management, test tooling and exact dependency versions.

## DEC-062 — Modular Monolith with Separate Background Processing

**Status:** Accepted.

**Decision:** CareerIntel shall initially use a modular monolith with clearly defined functional boundaries and a separate background-processing worker rather than microservices.

**Rationale:** A modular monolith limits operational complexity while preserving maintainable module boundaries and independent asynchronous work.

**Implications:** Do not deploy each AI agent as a separate microservice. Logical modules shall remain independent for identity, candidate profiles, jobs, equivalencies, qualification analysis, barriers, resumes, cover letters, applications, orchestration and auditing.

**Remaining implementation questions:** Module package boundaries, worker deployment, inter-module contracts and future extraction criteria.

## DEC-063 — OpenAI Agents SDK and OpenAI API

**Status:** Accepted.

**Decision:** OpenAI Agents SDK and OpenAI API shall be the initial agent framework and LLM provider.

**Rationale:** They provide the initial supported orchestration and generation path for CareerIntel.

**Implications:** Agent contracts shall remain explicit and provider-specific behavior shall be tested.

**Remaining implementation questions:** Models, prompts, evaluation dataset, cost controls and provider-specific limits.

## DEC-064 — Provider Abstraction and Portability

**Status:** Accepted.

**Decision:** Minimize unnecessary dependency on a specific LLM provider by introducing a provider abstraction where practical.

**Rationale:** Provider boundaries reduce coupling while preserving the need for adaptation and testing.

**Implications:** Providers are not assumed interchangeable. Anthropic and AWS Bedrock remain optional future alternatives.

**Remaining implementation questions:** Abstraction depth, supported capabilities, fallback behavior and provider-specific adaptation tests.

## DEC-065 — Separate AI Interpretation and Deterministic Rules

**Status:** Accepted.

**Decision:** Separate AI reasoning and deterministic business-rule execution.

**Rationale:** Deterministic eligibility and substitution rules require predictable, auditable behavior that should not depend solely on model generation.

**Implications:** Administrator-approved equivalencies are baseline values; substitution logic must follow established business rules. AI output shall be validated before use.

**Remaining implementation questions:** Rule-engine boundaries, validation contracts and override/audit behavior.

## DEC-066 — PostgreSQL as Primary Relational Database

**Status:** Accepted.

**Decision:** PostgreSQL shall be the primary relational database, using SQLAlchemy and Alembic.

**Rationale:** PostgreSQL supports relational data, versioned job data, candidate-specific evaluations and future extensibility.

**Implications:** Structured application data belongs in PostgreSQL. Standalone vector storage is not required; pgvector requires a justified semantic retrieval need.

**Remaining implementation questions:** Production configuration, backups, migrations, performance tuning and retention.

## DEC-067 — Amazon S3 for Private Document Storage

**Status:** Accepted.

**Decision:** Amazon S3 shall provide private document storage.

**Rationale:** Private object storage separates document files from structured application data.

**Implications:** Documents require private access, secure credentials, encryption and candidate authorization controls.

**Remaining implementation questions:** Bucket configuration, lifecycle rules, encryption keys, access patterns and deletion behavior.

## DEC-068 — Asynchronous Background Processing

**Status:** Accepted.

**Decision:** Long-running agent and scheduled operations shall use asynchronous background processing.

**Rationale:** Discovery, analysis and generation may exceed request lifetimes and require durable execution.

**Implications:** Background work shall use persistent job tracking with status, retries, idempotency and duplicate prevention.

**Remaining implementation questions:** Queue implementation, scheduling, worker scaling and retry/dead-letter behavior.

## DEC-069 — Docker Reproducible Environments

**Status:** Accepted.

**Decision:** Docker shall provide reproducible application environments.

**Rationale:** Containers provide consistent development and deployment packaging.

**Implications:** Docker and Docker Compose are accepted for initial environments; exact images, orchestration and production deployment remain open.

**Remaining implementation questions:** Base images, dependency pinning, Compose topology and container security.

## DEC-070 — Incremental AWS Infrastructure

**Status:** Accepted.

**Decision:** AWS infrastructure shall be introduced incrementally based on operational requirements.

**Rationale:** Starting with the existing EC2 environment minimizes unnecessary services and permits requirements-based adoption.

**Implications:** Initial development shall use EC2 and minimize additional AWS services. Cognito, S3 and later managed services remain governed by accepted or future decisions.

**Remaining implementation questions:** Hosting target, network architecture, load balancing, HTTPS, monitoring and managed-service selection.

## DEC-071 — Conventional Software and AI Agent Evaluation

**Status:** Accepted.

**Decision:** CareerIntel shall support conventional software testing and AI agent evaluation.

**Rationale:** Deterministic behavior and probabilistic agent behavior require distinct validation approaches.

**Implications:** pytest and an AI agent evaluation dataset are accepted. Tests shall cover application behavior and agent factuality, quality and safety as appropriate.

**Remaining implementation questions:** Evaluation datasets, success metrics, acceptance thresholds and continuous calibration.

## DEC-072 — Incremental Functional Implementation

**Status:** Accepted.

**Decision:** CareerIntel shall use incremental, milestone-based functional implementation within the accepted seven-phase development methodology.

**Rationale:** Milestones provide bounded delivery increments without replacing the governing lifecycle phases.

**Implications:** Functional work shall map to the nine accepted milestones, with deliverables, completion criteria, tests and requirement traceability.

**Remaining implementation questions:** Detailed task breakdown, schedules and resource allocation.

## DEC-073 — Early Security Implementation

**Status:** Accepted.

**Decision:** Authentication, authorization, security and candidate data isolation shall be implemented from the beginning.

**Rationale:** Security and isolation are foundational properties, not features that can safely be deferred.

**Implications:** Milestone 1 includes authentication and authorization; isolation tests are required before live pilot use.

**Remaining implementation questions:** Detailed threat model, authorization enforcement, secrets, audit controls and security test design.

## DEC-074 — Administrative Configuration First

**Status:** Accepted.

**Decision:** Applicable administrative configuration capabilities shall be established before candidate qualification analysis is implemented.

**Rationale:** Qualification analysis depends on approved catalogs, equivalencies and substitution rules.

**Implications:** Milestone 3 precedes qualification and barrier analysis in Milestone 5. Administrators shall change approved configuration without changing application source.

**Remaining implementation questions:** Configuration interfaces, permissions, versioning and approval workflows.

## DEC-075 — Intelligence-First Development

**Status:** Accepted.

**Decision:** CareerIntel shall prioritize job analysis and candidate qualification accuracy before large-scale automated job discovery.

**Rationale:** Reliable analysis is required before discovery volume can provide useful or trustworthy results.

**Implications:** Automated discovery is Milestone 8, after core analytical functionality is validated.

**Remaining implementation questions:** Analytical acceptance criteria, discovery source priorities and pilot discovery scope.

## DEC-076 — Milestone Completion and Traceability

**Status:** Accepted.

**Decision:** Each implementation milestone shall have defined completion criteria and traceability to requirements and tests.

**Rationale:** Explicit completion evidence prevents milestone progress from relying on informal or unverifiable claims.

**Implications:** Milestones shall identify deliverables, tests and requirement IDs before implementation is considered complete.

**Remaining implementation questions:** Traceability format, review authority and exact acceptance thresholds.

## DEC-077 — Minimum Viable Product

**Status:** Accepted.

**Decision:** CareerIntel shall deliver a complete, limited-scope MVP before introducing advanced or large-scale capabilities.

**Rationale:** A bounded MVP validates the complete core workflow while reducing premature operational complexity.

**Implications:** Deferred functionality remains outside the MVP but may remain in the long-term roadmap.

**Remaining implementation questions:** Detailed MVP acceptance criteria and production-release criteria.

## DEC-078 — Incremental Multi-Candidate Pilot

**Status:** Accepted.

**Decision:** CareerIntel shall be designed for multiple candidates from the beginning, with live pilot participation introduced incrementally.

**Rationale:** Shared requisition processing and candidate isolation must be validated before scale increases.

**Implications:** Pilot stages are one candidate, approximately 3–5 candidates, then approximately 10–25 candidates; Stage 2 and Stage 3 counts are planning targets.

**Remaining implementation questions:** Participant selection, exact duration and participant counts, support and budget.

## DEC-079 — Pilot Progression Criteria

**Status:** Accepted.

**Decision:** Progression between pilot stages shall be based on validated quality, security, usefulness and operational readiness.

**Rationale:** Pilot growth should depend on evidence rather than elapsed time or participant demand alone.

**Implications:** Each stage requires demonstrated quality, security, usefulness and operational readiness before the next stage.

**Remaining implementation questions:** Quantitative readiness thresholds, review authority and rollback/stop criteria.

## DEC-091 — Project Independence

**Status:** Accepted.

**Decision:** CareerIntel shall remain an independent project with its own requirements, architecture, code and documentation.

**Rationale:** Separate governance and artifacts prevent unintended coupling to unrelated projects and preserve clear ownership.

**Implications:** CareerIntel identifiers, repositories, registers and documentation shall remain separate from Claims Decision and any other project.

**Remaining implementation questions:** None for the project-establishment decision; enforce independence in repository and documentation reviews.

## DEC-092 — Project Owner Decision Authority

**Status:** Accepted.

**Decision:** The project owner shall retain final authority over material business, architectural and scope decisions.

**Rationale:** A clearly identified decision authority prevents AI assistants or routine implementation work from changing accepted project direction.

**Implications:** AI assistants provide analysis and execution support but cannot independently alter accepted decisions.

**Remaining implementation questions:** Define formal approval evidence and release decision procedures during later governance refinement.

## DEC-093 — Authoritative Project Repository

**Status:** Accepted.

**Decision:** The CareerIntel GitHub repository shall be the authoritative source of approved project documentation and application code.

**Rationale:** A single authoritative repository provides traceability, version control and an approved baseline.

**Implications:** Approved Markdown documentation and application code shall reside in the repository; local or chat artifacts are not authoritative.

**Remaining implementation questions:** Repository access, branch protection and archival procedures.

## DEC-094 — Controlled Decision Revisions

**Status:** Accepted.

**Decision:** Material changes to accepted decisions shall be documented through controlled revisions that preserve decision history.

**Rationale:** Preserving original decisions and rationale supports auditability and prevents silent requirement or architecture changes.

**Implications:** Controlled revisions require project-owner approval and updates to affected requirements, designs, code and tests.

**Remaining implementation questions:** Revision notation and approval-record format.

## DEC-095 — Documentation Baseline Management

**Status:** Accepted.

**Decision:** Documentation baselines shall be version-controlled and distinguishable from application releases.

**Rationale:** Documentation and application release versions have different scope and lifecycle evidence.

**Implications:** Historical documentation versions remain preserved; approved documentation baselines may receive annotated Git tags without implying application release status.

**Remaining implementation questions:** Tag naming, signing and approval evidence; `docs-v0.12` is recommended for the proposed Phase 1 baseline.

## DEC-096 — Phase Transition Governance

**Status:** Accepted.

**Decision:** Each development phase shall have defined completion criteria and require project-owner approval before formal transition.

**Rationale:** Explicit phase gates prevent undocumented or premature progression.

**Implications:** Phase 1 remains open until its audit and formal closure approval are complete; Phase 2 cannot begin solely because planning artifacts exist.

**Remaining implementation questions:** Closure evidence and approval record format.

## DEC-097 — Open Decision Resolution

**Status:** Accepted.

**Decision:** Open decisions shall be assigned to appropriate resolution phases and addressed before implementation of affected functionality.

**Rationale:** Deferred decisions remain explicit risks and must not be silently converted into implementation assumptions.

**Implications:** An affected component shall not proceed beyond the point at which unresolved decisions block its requirements or design.

**Remaining implementation questions:** Assignment, dependency and resolution tracking procedures.

## DEC-098 — Functional Design Before Implementation

**Status:** Accepted.

**Decision:** Detailed functional specifications shall precede the technical design and implementation of applicable functionality.

**Rationale:** Testable business rules and workflows are required before implementation contracts and code.

**Implications:** Phase 2 functional design shall precede affected technical design and implementation; planning does not authorize design or implementation.

**Remaining implementation questions:** Functional-specification review and approval procedures.

## DEC-099 — Requirements Traceability

**Status:** Accepted.

**Decision:** Business requirements, architectural decisions, functional specifications, implementation and acceptance tests shall maintain traceability.

**Rationale:** Traceability demonstrates that accepted scope is implemented and validated rather than inferred.

**Implications:** Each functional design and implementation increment shall identify applicable requirements and decisions and retain test evidence.

**Remaining implementation questions:** Traceability format and tooling.

## DEC-100 — Phase 1 Tagged Baseline

**Status:** Accepted.

**Decision:** The approved Phase 1 documentation shall be preserved as a tagged Git baseline following validation and project-owner approval.

**Rationale:** A tagged baseline provides a reproducible record of the approved conceptual and governance documentation.

**Implications:** `docs-v0.12` is recommended after audit and approval; this update does not create or push the tag.

**Remaining implementation questions:** Tag signature, repository permissions and post-tag change procedure.

## DEC-101 — User and Agent Token Usage Tracking

**Status:** Accepted.

**Decision:** CareerIntel shall maintain per-user, per-agent and per-operation token consumption records.

**Rationale:** Consumption records are required to understand cost, enforce later limits and support candidate and administrator reporting.

**Implications:** Applicable LLM requests shall record identifiers, model/provider data, token categories, timing, execution status and attribution inputs.

**Remaining implementation questions:** Exact usage schema, provider capture behavior and asynchronous-event correlation.

## DEC-102 — Shared and Candidate-Specific Attribution

**Status:** Accepted.

**Decision:** Shared platform consumption and candidate-specific consumption shall be separately attributed without double counting. Shared objective job analysis shall be a platform operating expense.

**Rationale:** Shared analysis is reusable and should not be charged entirely to the candidate who initiated discovery or analysis.

**Implications:** Usage attribution shall follow operation scope and purpose; candidate-specific matching, barrier, career-improvement, resume and cover-letter work shall remain candidate-attributed.

**Remaining implementation questions:** Attribution edge cases, failed operations and shared-cost allocation reporting.

## DEC-103 — Independent Cost Measurements

**Status:** Accepted.

**Decision:** Actual token consumption, provider costs and candidate billable amounts shall be maintained independently.

**Rationale:** Provider consumption, provider cost and commercial billing are distinct measurements and may use different timing and pricing inputs.

**Implications:** Historical calculations shall retain the pricing configuration used and distinguish actual, estimated and unavailable values.

**Remaining implementation questions:** Monetary precision, currency, cost-calculation formulas and commercial billing policy.

## DEC-104 — Historical Usage and Pricing Integrity

**Status:** Accepted.

**Decision:** Historical usage and pricing records shall be auditable and version-controlled.

**Rationale:** Reconciliation, reporting and regression analysis require immutable historical inputs and calculation context.

**Implications:** Usage records and pricing configurations shall retain versions and reconciliation history without silently changing prior calculations.

**Remaining implementation questions:** Retention, correction workflow and record integrity controls.

## DEC-105 — Usage Reporting and Access Control

**Status:** Accepted.

**Decision:** Candidates shall have access to their own usage records, and administrators shall have access to system-wide usage reporting.

**Rationale:** Usage reporting is useful to candidates and operators but requires candidate-data isolation and limited administrative access.

**Implications:** Candidate access shall be user-scoped; administrative reporting shall not require unrestricted access to private candidate documents.

**Remaining implementation questions:** Report detail, retention, export authorization and abnormal-consumption alerts.

## DEC-106 — MVP Usage Metering and Deferred Payments

**Status:** Accepted.

**Decision:** Usage metering and billing attribution shall be included in the MVP, while automated billing, subscription management and payment processing remain deferred.

**Rationale:** Consumption and attribution are operational requirements even before commercial billing is implemented.

**Implications:** MVP includes usage records and reporting; automated invoices, subscriptions and payment-provider integration are out of scope.

**Remaining implementation questions:** Commercial billing formula, quota policies and future payment integration.

## DEC-080 — Primary Business Success Metric

**Status:** Accepted.

**Decision:** Qualified application-to-interview conversion shall be the primary business success metric.

**Rationale:** Meaningful employment interviews from qualified applications align more directly with the project's purpose than application volume.

**Implications:** Report qualified and overall application-to-interview conversion separately, distinguish substantive interviews from acknowledgments and recruiter communications, and preserve clear attribution and denominator definitions.

**Remaining implementation questions:** Qualification reference definitions, follow-up periods, pending outcomes and denominator rules.

## DEC-081 — Independent Success Measurements

**Status:** Accepted.

**Decision:** Employment outcomes, recommendation accuracy, barrier accuracy, document quality, productivity and operational performance shall be measured independently.

**Rationale:** Independent categories prevent strong performance in one dimension from concealing critical failures in another and support career-improvement assessment separate from candidate qualifications.

**Implications:** Reporting shall retain category-level results and shall not use aggregate success to override a critical failure.

**Remaining implementation questions:** Metric formulas, reporting intervals and evidence standards.

## DEC-082 — Recommendation Error Measurement

**Status:** Accepted.

**Decision:** Evaluate both false-positive and false-negative job recommendations.

**Rationale:** Precision alone can conceal missed suitable opportunities, while recall alone can conceal inappropriate recommendations.

**Implications:** Maintain confusion-matrix measures, independently reviewed reference classifications and explicit handling of uncertain requirements.

**Remaining implementation questions:** Reference classification procedures and acceptable treatment of uncertain cases.

## DEC-083 — Mandatory Employment Barrier Accuracy

**Status:** Accepted.

**Decision:** Mandatory barrier detection shall have independent, stringent acceptance criteria.

**Rationale:** Missing a mandatory disqualifier or misrepresenting uncertainty can cause wasted effort and unsafe or misleading recommendations.

**Implications:** Evaluate missed mandatory disqualifiers and incorrect exclusions separately, and prohibit confirmed-fact representations of uncertain requirements.

**Remaining implementation questions:** Critical-failure definitions, approved acceptance suite coverage and release verification.

## DEC-084 — Deterministic Business Rule Compliance

**Status:** Accepted.

**Decision:** Deterministic business-rule execution shall require full compliance with approved acceptance tests.

**Rationale:** Eligibility, substitution and bounded calculation rules require predictable, auditable behavior that cannot be waived by an aggregate AI score.

**Implications:** A deterministic rule failure is a release failure when covered by the approved acceptance suite.

**Remaining implementation questions:** Exact rule suites, edge-case coverage and traceability procedures.

## DEC-085 — Application Document Factual Integrity

**Status:** Accepted.

**Decision:** Resume and cover-letter factual integrity shall be a mandatory release criterion.

**Rationale:** Fabricated or materially misleading candidate claims undermine candidate trust and application integrity.

**Implications:** Material factual claims shall be traceable to the master candidate profile or candidate-confirmed evidence, and fabricated claims shall block release.

**Remaining implementation questions:** Evidence thresholds, candidate-confirmation workflow and document acceptance criteria.

## DEC-086 — Independent AI Evaluation Dataset

**Status:** Accepted.

**Decision:** CareerIntel shall maintain an independently reviewed AI evaluation dataset.

**Rationale:** Independent reference assessments support reproducible calibration and held-out acceptance testing.

**Implications:** Development/calibration data shall be separated from held-out acceptance cases, with provenance and methodology retained.

**Remaining implementation questions:** Dataset size and composition, reviewer procedures and case-retention rules.

## DEC-087 — Mandatory Release Quality Gates

**Status:** Accepted.

**Decision:** Critical security, factual-integrity and mandatory-eligibility failures shall prevent pilot release regardless of aggregate performance scores.

**Rationale:** Aggregate accuracy cannot compensate for failures that violate mandatory eligibility, candidate-data protection or factual-integrity principles.

**Implications:** Pilot release requires passing mandatory gates in approved acceptance suites, with unresolved critical defects blocking release.

**Remaining implementation questions:** Critical-failure definitions, test coverage and release verification procedures.

## DEC-088 — Operational Cost Measurement

**Status:** Accepted.

**Decision:** Measure operating costs separately for shared and candidate-specific processing.

**Rationale:** Shared job analysis can be reused across candidates, while candidate-specific evaluation and generation incur distinct costs.

**Implications:** Reporting shall distinguish shared-analysis cost from candidate-specific evaluation and document-generation cost.

**Remaining implementation questions:** Cost-allocation methods, cost targets and benchmark conditions.

## DEC-089 — Employment Outcome Attribution

**Status:** Accepted.

**Decision:** Distinguish CareerIntel-assisted employment outcomes from independently obtained employment outcomes.

**Rationale:** Independent employment must not be attributed to CareerIntel and candidate outcome reporting requires explicit attribution categories.

**Implications:** Outcomes shall be classified by discovery and assistance source and shall preserve absolute counts and percentages.

**Remaining implementation questions:** Attribution categories, pending outcomes and notification behavior.

## DEC-090 — Evaluation History and Traceability

**Status:** Accepted.

**Decision:** Retain evaluation metrics, methodology versions and results to support regression testing and continuous improvement.

**Rationale:** Traceable evaluation history permits reproducible comparisons and controlled refinement.

**Implications:** Metric definitions, datasets, methodology versions and results shall be versioned and retained for regression analysis.

**Remaining implementation questions:** Retention period, comparison procedures and detailed regression-test design.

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
| DEC-019 | Accepted |
| DEC-020 | Accepted |
| DEC-021 | Accepted |
| DEC-022 | Accepted |
| DEC-023 | Accepted |
| DEC-024 | Accepted |
| DEC-025 | Accepted |
| DEC-026 | Proposed |
| DEC-027 | Proposed; administrator skill-equivalency functionality accepted |
| DEC-028 | Proposed |
| DEC-029 | Proposed |
| DEC-030 | Proposed |
| DEC-031 | Accepted |
| DEC-032 | Accepted |
| DEC-033 | Accepted |
| DEC-034 | Accepted |
| DEC-035 | Accepted |
| DEC-036 | Accepted |
| DEC-037 | Proposed |
| DEC-038 | Proposed |
| DEC-039 | Proposed |
| DEC-040 | Proposed |
| DEC-041 | Accepted |
| DEC-042 | Proposed |
| DEC-043 | Proposed |
| DEC-044 | Proposed |
| DEC-045 | Proposed |
| DEC-046 | Proposed |
| DEC-047 | Accepted |
| DEC-048 | Proposed |
| DEC-049 | Proposed |
| DEC-050 | Proposed |
| DEC-051 | Proposed |
| DEC-052 | Proposed |
| DEC-053 | Accepted |
| DEC-054 | Accepted principle; implementation details proposed |
| DEC-055 | Proposed |
| DEC-056 | Proposed |
| DEC-057 | Proposed |
| DEC-058 | Accepted for opportunity sorting; remaining details proposed |
| DEC-059 | Accepted |
| DEC-060 | Accepted |
| DEC-061 | Accepted |
| DEC-062 | Accepted |
| DEC-063 | Accepted |
| DEC-064 | Accepted |
| DEC-065 | Accepted |
| DEC-066 | Accepted |
| DEC-067 | Accepted |
| DEC-068 | Accepted |
| DEC-069 | Accepted |
| DEC-070 | Accepted |
| DEC-071 | Accepted |
| DEC-072 | Accepted |
| DEC-073 | Accepted |
| DEC-074 | Accepted |
| DEC-075 | Accepted |
| DEC-076 | Accepted |
| DEC-077 | Accepted |
| DEC-078 | Accepted |
| DEC-079 | Accepted |
| DEC-080 | Accepted |
| DEC-081 | Accepted |
| DEC-082 | Accepted |
| DEC-083 | Accepted |
| DEC-084 | Accepted |
| DEC-085 | Accepted |
| DEC-086 | Accepted |
| DEC-087 | Accepted |
| DEC-088 | Accepted |
| DEC-089 | Accepted |
| DEC-090 | Accepted |
| DEC-091 | Accepted |
| DEC-092 | Accepted |
| DEC-093 | Accepted |
| DEC-094 | Accepted |
| DEC-095 | Accepted |
| DEC-096 | Accepted |
| DEC-097 | Accepted |
| DEC-098 | Accepted |
| DEC-099 | Accepted |
| DEC-100 | Accepted |
| DEC-101 | Accepted |
| DEC-102 | Accepted |
| DEC-103 | Accepted |
| DEC-104 | Accepted |
| DEC-105 | Accepted |
| DEC-106 | Accepted |
