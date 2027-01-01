# Open Decision Register (ODR)

**Version 0.13 — 2027-01-01**

All entries are open. The resolution stage is a planning designation, not a commitment to a specific solution. Detailed business rules must be resolved before implementation of the applicable component.

Section 13 project-establishment decisions DEC-091 through DEC-100 are accepted and do not open additional implementation decisions. The Phase 1 documentation audit has preserved all 140 prior open decisions; none is silently removed because Phase 1 is complete. Their resolution phases and dependencies remain as recorded below and may be refined during later functional design.

## Five explicitly deferred equivalency decisions

| ID | Open decision | Resolution stage |
|---|---|---|
| OD-001 | Relative weighting of the five EF factors; fixed vs technology-category or context-specific weights | Detailed functional design |
| OD-002 | Individual factor scoring and calibration definitions | Detailed functional design |
| OD-003 | Aggregate baseline calculation and bounds; treatment of missing inputs and uncertainty | Detailed functional design |
| OD-004 | Administrator override of calculated equivalency; rationale and audit requirements | Detailed functional design |
| OD-005 | Validation of agent-generated equivalencies; evidence, review, permitted provisional use | Detailed functional design; validation in testing |

## Inconsistencies and unresolved interfaces

| ID | Issue | Resolution stage |
|---|---|---|
| OD-006 | TR-01: earlier example called strict Java requirement 80% technical equivalency but later 0% requirement match. Both can coexist as separate fields; confirm exact effective score semantics and eligibility. | Detailed functional design |
| OD-007 | TR-02: unspecified substitutions receive baseline; some language such as “Java required” may still be strictly mandatory. Distinguish actual mandatory criterion, explicit exclusion and ambiguity; do not silently convert all requirements to preferred. | Detailed functional design |
| OD-008 | TR-03 must remain strictly above baseline and below 100%; baseline 100% makes that impossible and rounding can falsely reach 100%. Formula, precision and boundary rule open. | Detailed functional design |
| OD-009 | Earlier architecture proposed dedicated Technology Equivalency Agent; DEC-008 assigns classification to Job Analysis Agent. Decide ownership of research, contextual equivalency, retrieval, adjustment and deterministic computation without duplicating responsibilities. | Technical architecture |
| OD-010 | Earlier flow auto-excludes failed mandatory requirements; later proposed human review for final disqualification. Decide exception-based/configurable HITL, override permissions, evidence and how excluded jobs appear. | Detailed functional design |
| OD-011 | Agent-generated unknown equivalency proposed to help provisional scoring before admin approval; also required human review before permanent approval. Decide how unvalidated values affect rankings and confidence. | Detailed functional design |
| OD-012 | Administrator reverse-copy UI earlier offered symmetric values, later independent values. Independent directional relationships accepted; specify optional symmetric entry vs explicit independent approval and whether non-transitivity is adopted. | Detailed functional design |
| OD-013 | Earlier example showed PostgreSQL → Oracle 80%; later report showed Oracle → PostgreSQL 80%. This is not evidence of validated symmetry. Examples are separate illustrative values; actual directions require separate approval. | Detailed functional design |
| OD-014 | Examples varied in contextual equivalency and terminology, including Docker/Kubernetes, skill vs technology and generic vs framework-specific experience. Define canonical taxonomy and context model; do not treat examples as seed truth. | Detailed functional design / technical architecture |
| OD-015 | R1–R8 labels appear ordered but the discussion says they are nonhierarchical; separately illustrated 0–5 dimension scores are undefined. Establish responsibility types, evidence, scales and comparisons. | Detailed functional design |
| OD-016 | Proposed role permissions, candidate override and administrator governance are not fully accepted; determine owner, data access, auditing, versioning, deactivation, reevaluation and conflict resolution. | Detailed functional design / technical architecture |
| OD-017 | Master baseline vs job-specific overrides: principle accepted, governance DEC-010 proposed. Confirm record identity, historical version retention, and audit details. | Detailed functional design / technical architecture |
| OD-018 | Historical assistant UI mockups permit direct editing and save locally; not application implementations. Confirm portal workflows and validation. | Detailed functional design |

## Further pending section decisions

| ID | Decision / topic | Resolution stage |
|---|---|---|
| OD-019 | Candidate fields, proficiency scale, clearance categories/definitions, custom exclusions and missing-data handling | Phase 1 review / detailed functional design |
| OD-020 | Eligibility rules, technical/relevance/competitiveness aggregation, mandatory vs preferred weights and recommendation thresholds | Detailed functional design |
| OD-021 | Source permissions and authorized access by source type; permitted employer-site, ATS, job-board, email and manual-ingestion methods; source coverage, cadence, freshness and attribution | Phase 1 review / detailed functional design |
| OD-022 | Barrier hypotheses, evidence standards and actionable guidance | Phase 1 review / detailed functional design |
| OD-023 | Résumé and letter versioning, formats, evidence verification, approval and whether/how applications are submitted | Phase 1 review / detailed functional design |
| OD-024 | Dashboard, excluded-jobs visibility, pipeline and feedback workflows | Phase 1 review / detailed functional design |
| OD-025 | Production hosting, detailed authentication/authorization enforcement, data privacy/security, retention, agent orchestration and integration architecture. The stack and modular-monolith approach are accepted by DEC-060–071; hosting, provider adaptation, queue, network, secrets and operational implementation remain open. AWS Cognito User Pools in us-east-1 is accepted (DEC-023); this does not settle integration or security design. | Technical architecture; establish requirements in Phase 1 |
| OD-026 | Pilot participant selection, exact Stage 2/Stage 3 participant counts and duration, multi-user transition support and pilot operations. The incremental one/3–5/10–25 strategy is accepted; counts are planning targets, not commitments. | Phase 1 review / technical architecture |
| OD-027 | Metric definitions, initial benchmarks, success thresholds, representative evaluation sets and acceptance-test design | Detailed functional design / testing |
| OD-028 | Formal BRR IDs for sections 6–13 and outstanding nonfunctional requirements | Phase 1 review |

## Discovery, shared analysis and reevaluation

| ID | Open decision | Resolution stage |
|---|---|---|
| OD-029 | Canonical requisition identity across employer and board sources, duplicate confidence, requisition-to-posting relationships, version identity, version retention and source attribution. DEC-015 remains proposed; DEC-017 accepts a shared repository without prescribing these rules. | Detailed functional design / technical architecture |
| OD-030 | What constitutes a material employer change that requires a new requisition version and job reanalysis, how changes are detected, and how source conflicts or corrections are resolved. | Detailed functional design |
| OD-031 | Implementation of DEC-018 reevaluation triggers: affected-candidate selection, dependency tracking, invalidation, ordering, retries, notifications and audit of reevaluations. Do not duplicate work for duplicate discovery. | Detailed functional design / technical architecture |
| OD-032 | Concurrency and consistency when multiple candidates or discovery sources create/update the same requisition, version or analysis; deduplication races and idempotency behavior. | Technical architecture |
| OD-033 | Privacy and access boundaries for a shared repository: candidate identity/profile isolation, candidate-submitted material, shared job visibility, retention, consent and audit requirements. | Phase 1 requirements / technical architecture |
| OD-034 | Credential management for permitted authenticated sources and email ingestion, including storage, access, rotation, revocation and handling of source-specific authorization. | Technical architecture |
| OD-035 | Agent contracts and ownership between discovery, ingestion, Job Analysis Agent, Candidate Matching Agent and orchestration, including inputs, outputs, evidence, errors and version references. | Detailed functional design / technical architecture |
| OD-036 | Administrator-managed source governance: onboarding, authorization verification, source status, permission changes, review and monitoring (DEC-016 remains proposed). | Detailed functional design |

DEC-018 accepts reevaluation outcomes, not their execution mechanics. DEC-017 accepts shared job analysis and reuse, not a canonical identity algorithm, access model or architecture. These remain open. Do not finalize scoring formulas or implementation details in this Phase 1 update.

Note: the conversation asked whether “six decisions” were deferred; there are five expressly listed scoring decisions plus the already accepted DEC-011 principle. Resolve the five during detailed design, not after implementation. Calibration may follow testing/pilot.

## Authentication, user management and employment outcomes

The role model, candidate-initiated application choice, separate requisition/application statuses, accepted employment reporting and Cognito provider/region/configuration are accepted in DEC-019–025 and the BRR. The following details remain open; they do not reverse those accepted requirements.

| ID | Open decision | Resolution stage |
|---|---|---|
| OD-037 | Exact Cognito User Pool name. | Technical architecture |
| OD-038 | Managed versus custom login experience. | Technical architecture |
| OD-039 | Password strength requirements. | Detailed functional design / technical architecture |
| OD-040 | Whether to offer optional individual MFA when MFA is not required. | Detailed functional design |
| OD-041 | Account recovery when the user cannot access the verified email address. | Detailed functional design / technical architecture |
| OD-042 | Administrator access to confidential candidate information and any limits, controls or audit expectations. | Phase 1 requirements / detailed functional design |
| OD-043 | Secure initial Administrator bootstrap consistent with the accepted rule that subsequent Administrators are created by an existing Administrator. | Technical architecture |
| OD-044 | How to prevent administrative lockout, including protection of the last active Administrator. | Detailed functional design / technical architecture |
| OD-045 | Employment outcome attribution details and candidate notifications. | Detailed functional design |
| OD-046 | Whether recording employment acceptance pauses job discovery, and the behavior for resuming discovery. | Detailed functional design |
| OD-047 | Detailed implementation of token rotation and revocation, application session enforcement, and exclusive Cognito group membership. The accepted token lifetimes, inactivity/maximum session limits and exactly-one-role requirement remain unchanged. | Technical architecture |

## Section 5 assessment and resume alignment

| ID | Open decision | Resolution stage |
|---|---|---|
| OD-048 | Scoring model and weights across technologies, professional skills, industry, business domain, education/credentials, responsibilities, experience duration, recency, proficiency, preferences, compensation and work arrangements. Competitiveness is not an interview probability. | Detailed functional design |
| OD-049 | How requirement importance is determined and applied, including mandatory/preferred distinctions, without silently treating a score as overriding eligibility. DEC-028 remains proposed. | Detailed functional design |
| OD-050 | Definition and treatment of experience recency, including any job/skill-specific windows and how recency interacts with duration. | Detailed functional design |
| OD-051 | Current proficiency evaluation and distinction from historical proficiency and experience period. | Detailed functional design |
| OD-052 | Historical usage periods and how overlapping periods are counted without double-counting total experience. | Detailed functional design |
| OD-053 | Evidence categories, quality/depth/context and weights; retain DEC-036's guiding hierarchy without turning it into an inflexible formula. | Detailed functional design |
| OD-054 | Criteria, evidence and weighting for independent industry and business-domain assessments and their directional percentages. | Detailed functional design |
| OD-055 | Governance for educational/credential substitutions, including acceptable alternatives, employer authorization, validity/expiration and credentials obtainable before or after employment. | Detailed functional design |
| OD-056 | Rules for independently reevaluating resume alignment, including triggers, evidence comparison and handling of changed profile/resume/requisition data (JM-019 remains proposed). | Detailed functional design |
| OD-057 | How to represent and use assessment confidence independently of match scores, including confidence evidence, scale, thresholds and consequences (DEC-030 remains proposed). | Detailed functional design |
| OD-058 | Skill equivalency criteria and assessment framework beyond the accepted administrator skill-equivalency functionality; factors, directional percentages, weights and governance remain proposed (DEC-027). | Detailed functional design |
| OD-059 | Classification and handling of confirmed qualification gaps versus unknown or unsubstantiated information, including any impact on eligibility or scores (DEC-029 remains proposed). | Detailed functional design |
| OD-060 | Detailed resume gap classifications and behaviors: qualification, presentation, evidence, terminology, underrepresentation and overrepresentation; supported edits, omitted/unsupported claims and requirement-by-requirement comparison retain their individual BRR statuses. | Detailed functional design |

### Section 5 inconsistencies to resolve

| ID | Issue | Resolution stage |
|---|---|---|
| OD-061 | DEC-001 proposed eligibility-first processing and the Section 5 text previously described separate eligibility, relevance and competitiveness, while DEC-028 explicitly remains proposed. Preserve prior statuses: do not treat the assessment sequence or mandatory-versus-weighted separation as accepted until resolved. | Detailed functional design |
| OD-062 | TR-01 describes 0% requirement satisfaction for an unacceptable alternative while retaining intrinsic equivalency; determine how this interacts with mandatory eligibility and aggregate relevance/competitiveness scores. Do not silently collapse these distinct measures. | Detailed functional design |
| OD-063 | DEC-031 establishes the master profile as qualification authority and independent resume presentation assessment, while requirement-by-requirement comparisons and independent reevaluation (JM-014, JM-019) remain proposed. Define minimum accepted behavior without upgrading proposed functions implicitly. | Detailed functional design |
| OD-064 | DEC-036 ranks technology-specific certification above substantial personal/open-source projects in the guiding hierarchy, while JM-036–037 leave experience quality and evidence weighting proposed. Decide how the hierarchy interacts with depth, responsibility, complexity, recency and accomplishments; do not make it an inflexible score formula. | Detailed functional design |
| OD-065 | Directional industry/domain percentages are accepted in principle (DEC-033), but their criteria, evidence, weighting and governance remain open; avoid treating any illustrative percentage as validated or symmetric. | Detailed functional design |
| OD-066 | Mandatory credentials require employer-defined qualification/substitution rules (DEC-034–035), while timing of obtainable credentials, verification and configurable rules remain proposed. Define rule precedence and avoid applying substitutions beyond the stated requirement. | Detailed functional design |

## Section 6 employment barriers and career improvement

| ID | Open decision | Resolution stage |
|---|---|---|
| OD-067 | Barrier severity definitions and thresholds for critical, high, moderate, low and informational classifications, including how severity interacts with eligibility and recommendations. | Detailed functional design |
| OD-068 | Evidence and confidence assessment for confirmed, supported, suspected and unknown barrier classifications, including evidence quality, minimum evidence, uncertainty and consequences. | Detailed functional design |
| OD-069 | Remediation classifications and criteria for immediately addressable, short-term, long-term, conditional, not currently addressable and unknown, including candidate control and time horizons. | Detailed functional design |
| OD-070 | Recurring barrier identification and aggregation across requisitions, including pattern thresholds, source retention, deduplication and treatment of corrected or dismissed barriers. | Detailed functional design |
| OD-071 | Employment outcome analysis and attribution, including funnel metrics, association versus causation, feedback provenance and whether outcome data can alter barrier or application recommendations. | Detailed functional design |
| OD-072 | Handling incomplete employer feedback, including silence, generic rejection, missing stages, contradictory feedback and confidence when the employer provides no reason. | Detailed functional design |
| OD-073 | Career improvement recommendation methodology, including recurring-pattern selection, prioritization, action planning and independent reevaluation from job-specific qualifications. | Detailed functional design |
| OD-074 | Candidate barrier review and override mechanisms, including correction, dismissal, supporting context, audit history, permitted changes and reevaluation triggers. | Detailed functional design |
| OD-075 | Detailed separation of job evaluation and career improvement workflows, including shared authorized information, workflow handoffs, separate outputs and when each function is invoked. | Detailed functional design |
| OD-076 | Career development and training recommendation criteria, including relevance, prerequisites, cost/time, credential evidence, recency, job-market needs and safeguards against automatically changing qualification assessments. | Detailed functional design |

## Section 7 resume intelligence

| ID | Open decision | Resolution stage |
|---|---|---|
| OD-077 | Resume selection methodology for recommending a base resume from multiple candidate resumes, including career objective, requisition fit, evidence and candidate override behavior. | Detailed functional design |
| OD-078 | Resume file parsing, normalization and supported formats, including extraction quality, confidence, correction and preservation of source formatting/evidence. | Detailed functional design |
| OD-079 | Professional resume templates and template governance, including responsive layout, accessibility, candidate customization and supported file formats. | Detailed functional design |
| OD-080 | Factual claim validation and profile inconsistency resolution, including evidence thresholds, source authority, candidate confirmation and handling of unsupported or conflicting claims. | Detailed functional design |
| OD-081 | Resume review workflow, including proposed-change presentation, accept/reject/revise controls, approval, audit and candidate notification behavior. | Detailed functional design |
| OD-082 | Resume versioning and submission history, including version identity, association with requisitions, immutable submitted copies, retention and comparison. | Detailed functional design |
| OD-083 | Presentation-gap scoring and prioritization, including whether/how gaps affect alignment scores, relevance and recommendations. | Detailed functional design |
| OD-084 | ATS-compatible formatting and any permitted compatibility guidance, without unsupported ATS ranking or pass/fail claims. | Detailed functional design |
| OD-085 | Word, PDF and plain-text export implementation, including fidelity, accessibility, security, metadata and validation. | Technical architecture / detailed functional design |

## Section 8 cover letter generation

| ID | Open decision | Resolution stage |
|---|---|---|
| OD-086 | Employer research sources, authorization, freshness, source ranking and required provenance for employer claims used in cover letters. | Detailed functional design |
| OD-087 | Cover letter quality scoring, criteria, thresholds and how quality assessment remains independent from qualification and application recommendations. | Detailed functional design |
| OD-088 | Candidate interview triggers, including which missing facts justify targeted questions, question timing, confirmation and handling of declined answers. | Detailed functional design |
| OD-089 | Sensitive information disclosure rules, including which barrier, accessibility, compensation, clearance or personal details may be used and how candidate authorization is enforced. | Phase 1 requirements / detailed functional design |
| OD-090 | Cover letter templates, writing styles and configurable emphasis, length and tone, including candidate customization and employer instruction precedence. | Detailed functional design |
| OD-091 | Export-format implementation for Word, PDF, plain text and email body, including fidelity, security, metadata and content extraction. | Technical architecture / detailed functional design |
| OD-092 | Factual validation and resume consistency, including evidence thresholds, source precedence, unsupported claim handling and candidate correction. | Detailed functional design |
| OD-093 | Cover letter versioning and application traceability, including immutable submitted copies, requisition association, retention and comparison. | Detailed functional design |
| OD-094 | Reevaluation rules for cover letters, including relevant input changes, affected versions, notification and candidate approval of revised drafts. | Detailed functional design |

## Section 9 candidate dashboard

| ID | Open decision | Resolution stage |
|---|---|---|
| OD-095 | Dashboard layout, role-specific navigation, information density and placement of opportunity, task and action summaries. | Detailed functional design |
| OD-096 | Action-prioritization rules, including urgency, deadlines, pending preparation, upcoming interviews and newly relevant opportunities. | Detailed functional design |
| OD-097 | Default dashboard filters, scope and candidate preference behavior, including treatment of excluded and uncertain requisitions. | Detailed functional design |
| OD-098 | Scoring thresholds and display rules for eligibility, relevance, competitiveness and candidate-directed sorting. Sorting must not change underlying assessments. | Detailed functional design |
| OD-099 | Candidate-initiated run controls, scheduling, cancellation, retry, partial/failure handling and reuse of objective job analyses. | Detailed functional design / technical architecture |
| OD-100 | Notification methods and frequency, including in-app, email and configurable alerts for changed requisitions, outdated assessments and required actions. | Detailed functional design |
| OD-101 | Application workflow details, task ownership, status transitions, interview/follow-up activities and synchronization with requisition status. | Detailed functional design |
| OD-102 | Dashboard metric definitions, denominators, time ranges and search-performance or employment-outcome reporting. | Detailed functional design / testing |
| OD-103 | Accessibility and responsive-design requirements for candidate dashboard layouts and controls. | Phase 1 requirements / detailed functional design |

## Section 10 technology stack and architecture

The accepted technology and architecture decisions in DEC-060 through DEC-071 establish backend, frontend, modular-monolith, agent-provider, database, storage, worker, container and testing outcomes. The following implementation choices remain open.

| ID | Open decision | Resolution stage |
|---|---|---|
| OD-104 | Specific LLM models, model-selection policies and cost controls. | Detailed functional design / technical architecture |
| OD-105 | Whether pgvector or another vector-search approach is needed for justified semantic retrieval requirements. | Detailed functional design / technical architecture |
| OD-106 | Production database configuration and backup strategy for PostgreSQL. | Technical architecture |
| OD-107 | Production hosting selection between EC2, ECS/Fargate or another justified option. | Technical architecture |
| OD-108 | Persistent queue implementation: PostgreSQL-backed worker, SQS or another alternative. | Technical architecture |
| OD-109 | Scheduling and reevaluation infrastructure, including cadence, triggers, retries and monitoring. | Detailed functional design / technical architecture |
| OD-110 | Network architecture, HTTPS and load-balancing configuration. | Technical architecture |
| OD-111 | Monitoring, alerting and logging configuration, including privacy-conscious agent tracing. | Technical architecture |
| OD-112 | CI/CD workflow implementation for GitHub Actions. | Technical architecture |
| OD-113 | Secrets-management implementation. | Technical architecture |
| OD-114 | Data retention, deletion and disaster-recovery policies. | Phase 1 requirements / technical architecture |
| OD-115 | Performance, scalability and availability targets. | Detailed functional design / testing |
| OD-116 | Framework and dependency versions. | Technical architecture |
| OD-117 | Detailed AI agent evaluation datasets, success metrics and acceptance thresholds. | Detailed functional design / testing |

## Section 11 development roadmap and pilot

The milestone sequence, MVP scope, early security, administrative configuration, intelligence-first order and incremental pilot strategy are accepted under DEC-072–079. The following implementation decisions remain open.

| ID | Open decision | Resolution stage |
|---|---|---|
| OD-118 | Development schedules and milestone durations. | Detailed functional design / project planning |
| OD-119 | Detailed implementation task breakdown and dependencies for each milestone. | Detailed functional design |
| OD-120 | Staffing and resource requirements. | Project planning |
| OD-121 | Pilot participant selection and onboarding criteria. | Phase 1 review / pilot planning |
| OD-122 | Exact pilot duration and binding participant counts. | Pilot planning |
| OD-123 | Initial automated job discovery sources and authorization conditions. | Detailed functional design / technical architecture |
| OD-124 | Pilot operating budget and cost controls. | Project planning |
| OD-125 | Quantitative milestone acceptance thresholds and measurement methods. | Detailed functional design / testing |
| OD-126 | Production release criteria and operational readiness gates. | Phase 1 review / testing / pilot planning |

## Section 12 success metrics and evaluation

The success-measurement framework and mandatory quality gates are accepted under DEC-080 through DEC-090. Numerical targets remain provisional. The following details remain open.

| ID | Open decision | Resolution stage |
|---|---|---|
| OD-127 | Final quantitative performance thresholds, including recommendation, barrier, qualification, document-quality and overall evaluation targets. | Detailed functional design / testing |
| OD-128 | Metric definitions, denominators, qualification references and denominator rules for qualified and overall application-to-interview conversion. | Detailed functional design / testing |
| OD-129 | Qualification reference classifications and independent review procedures used for recommendation and accuracy evaluation. | Detailed functional design / testing |
| OD-130 | Interview-conversion follow-up periods and treatment of pending, incomplete or unavailable outcomes. | Detailed functional design / pilot planning |
| OD-131 | Evaluation dataset size, category composition and sample-size refinement beyond the provisional 200-case planning distribution. | Detailed functional design / testing |
| OD-132 | Independent reference reviewer selection, training, conflict management and adjudication procedures. | Detailed functional design / testing |
| OD-133 | AI output scoring methodology, aggregation rules and handling of uncertain or incomplete outputs. | Detailed functional design / testing |
| OD-134 | Definitions of critical failures, mandatory acceptance-suite coverage and release-verification procedures. | Detailed functional design / testing |
| OD-135 | Pilot comparison methodology, including historical baselines, source and qualification controls, pending applications and incomplete records. | Pilot planning / testing |
| OD-136 | Required statistical confidence, observation counts and reporting rules for performance claims. | Pilot planning / continuous improvement |
| OD-137 | Operating-cost targets and cost-allocation methods separating shared analysis from candidate-specific processing. | Detailed functional design / technical architecture |
| OD-138 | Processing latency, reliability, availability and scalability targets. | Detailed functional design / testing |
| OD-139 | Detailed regression-testing procedures, methodology-versioning rules and comparison baselines. | Testing / continuous improvement |
| OD-140 | Operational reporting intervals, dashboards and handling of missing or delayed outcome data. | Detailed functional design / testing |

## Section 10 usage metering, cost attribution and billing

Usage metering and attribution are accepted for the MVP under DEC-101 through DEC-106. Commercial billing policies and payment automation remain open.

| ID | Open decision | Resolution stage |
|---|---|---|
| OD-141 | Commercial pricing model and candidate billing formula. | Detailed functional design / project-owner approval |
| OD-142 | Subscription versus consumption-based billing. | Detailed functional design / project-owner approval |
| OD-143 | Token markup and shared operating-cost recovery model. | Detailed functional design / project-owner approval |
| OD-144 | Usage allowances and free-trial policy. | Detailed functional design / pilot planning |
| OD-145 | Usage quotas and spending limits, including enforcement and override behavior. | Detailed functional design / testing |
| OD-146 | Treatment of failed or canceled candidate operations that consumed tokens. | Detailed functional design |
| OD-147 | Provider pricing configuration schema, effective dates and approval workflow. | Detailed functional design / technical architecture |
| OD-148 | Currency, rounding and monetary precision for provider and candidate calculations. | Detailed functional design / technical architecture |
| OD-149 | Provider invoice reconciliation procedures and discrepancy handling. | Detailed functional design / pilot planning |
| OD-150 | Usage record retention, correction and audit-history policy. | Detailed functional design / technical architecture |
| OD-151 | Billing export formats, fields, filtering and delivery controls. | Detailed functional design / testing |
| OD-152 | Usage metering acceptance criteria, including provider capture, idempotency and reconciliation. | Detailed functional design / testing |
| OD-153 | Administrative threshold and alert policies for abnormal consumption. | Detailed functional design / pilot planning |
| OD-154 | Future automated invoicing and payment integration, including provider selection and safeguards. | Deferred / technical architecture |
