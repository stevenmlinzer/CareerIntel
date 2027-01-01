# Business Requirements Register (BRR)

**Version 0.13 — 2027-01-01**

Status key: A = accepted user requirement or explicitly agreed principle; P = proposed; A/P = accepted core, proposed detail. Requirements derived from accepted scope are labeled accordingly; individual IDs were generally introduced by the assistant as proposals. No implementation or acceptance test has yet been executed.

## Candidate profile (CP)

| ID | Requirement | Status |
|---|---|---|
| CP-001 | Maintain a comprehensive master candidate profile. | A |
| CP-002 | Capture current and historical security clearance information. | A |
| CP-003 | Support candidate-defined hard exclusions. | A/P |
| CP-004 | Support candidate-defined soft constraints. | P |
| CP-005 | Distinguish mandatory job requirements from preferred qualifications. | A/P |
| CP-006 | Distinguish existing clearance requirements from ability to obtain clearance. | P |
| CP-007 | Provide an explanation for each disqualification or exclusion. | P |
| CP-008 | Retain excluded requisitions for audit and candidate review. | P |
| CP-009 | Let candidates modify exclusions and request reevaluation. | P |
| CP-010 | Do not assume missing candidate information constitutes disqualification. | P |
| CP-011 | Protect confidential candidate data and restrict disclosure to employers. | P |
| CP-012 | Maintain an extensible inventory of individual candidate technologies. | A/P |
| CP-013 | Capture proficiency, duration, recency and context of technical experience. | P |
| CP-014 | Capture actual responsibilities independently of job titles. | A |
| CP-015 | Capture scale and scope of candidate responsibilities. | P |
| CP-016 | Distinguish historical from desired future responsibilities. | P |
| CP-017 | Allow multiple responsibility classifications per candidate. | P |

## Job matching (JM)

| ID | Requirement | Status |
|---|---|---|
| JM-001 | Evaluate each technology requirement independently. | A |
| JM-002 | Distinguish exact technology matches from transferable experience. | A |
| JM-003 | Compare candidate responsibilities with job requisition responsibilities. | A |
| JM-004 | Identify potential responsibility overqualification and underqualification. | P |
| JM-005 | Do not infer competency or responsibility solely from titles. | A/P |
| JM-006 | Provide supporting evidence for technology and responsibility assessments. | P |
| JM-007 | Produce an independent candidate assessment for each candidate using a shared job analysis. | A |
| JM-008 | Keep shared, candidate-independent requisition analysis separate from candidate-specific eligibility, relevance, competitiveness, barriers and application recommendations. | A |
| JM-009 | Protect candidate identity and profile information when jobs and job analyses are shared; do not disclose one candidate's information to other candidates. | P |
| JM-010 | Reevaluate only affected candidates when candidate data or relevant equivalency inputs change; reuse job analysis unless requisition content or analysis methodology requires job reanalysis. | A |
| JM-011 | Treat the master candidate profile as authoritative for substantiated qualifications. | A |
| JM-012 | Assess selected-resume alignment to those qualifications independently. | A |
| JM-013 | Do not reduce actual qualification assessment because a resume is deficiently written. | A |
| JM-014 | Compare profile evidence and resume presentation requirement by requirement. | P |
| JM-015 | Distinguish qualification gaps from resume-presentation gaps. | A |
| JM-016 | Identify unsupported or overstated resume claims. | P |
| JM-017 | Identify substantiated qualifications omitted from a selected resume. | P |
| JM-018 | Recommend resume changes grounded in substantiated qualifications. | P |
| JM-019 | Independently reevaluate resume alignment under defined rules. | P |
| JM-020 | Independently evaluate experience duration, recency, proficiency and responsibility level. | A |
| JM-021 | Do not treat duration alone as proof of competency. | A |
| JM-022 | Track historical experience usage periods. | P |
| JM-023 | Define how overlapping experience periods are calculated. | P |
| JM-024 | Distinguish historical from current proficiency. | P |
| JM-025 | Associate responsibilities with the applicable experience period. | P |
| JM-026 | Identify missing or insufficient experience-period information. | P |
| JM-027 | Evaluate industry experience independently. | A |
| JM-028 | Evaluate business-domain experience independently from industry experience. | A |
| JM-029 | Use directional equivalency percentages for industry experience. | A |
| JM-030 | Use directional equivalency percentages for business-domain experience; forward and reverse percentages can differ. | A |
| JM-031 | Preserve the distinction between industry and business domain in assessment. | A |
| JM-032 | Distinguish paid professional experience from academic, personal, training and other experience types. | A |
| JM-033 | Treat technology-specific professional certifications as technology competency evidence. | A |
| JM-034 | Prioritize paid professional experience in the guiding technology evidence hierarchy. | A |
| JM-035 | Do not let a certification automatically satisfy mandatory professional experience requirements. | A |
| JM-036 | Evaluate the quality, depth and context of experience. | P |
| JM-037 | Define differentiated weighting for types/quality of competency evidence. | P |

## Job discovery and ingestion (JD)

JD-001–JD-020 are proposed capabilities. They describe intended discovery and ingestion behavior; they do not grant permission to access a source or approve a specific source, cadence, schema or implementation.

| ID | Requirement | Status |
|---|---|---|
| JD-001 | Discover potential job requisitions through web discovery. | P |
| JD-002 | Support discovery from employer career websites and their applicant tracking system pages. | P |
| JD-003 | Support job-board discovery only where source access and use are authorized. | P |
| JD-004 | Ingest job-alert or recommendation messages from email. | P |
| JD-005 | Let a candidate submit a job manually by URL, uploaded file or pasted description. | P |
| JD-006 | Provide configurable candidate discovery preferences, including relevant role, skill, location, work arrangement and other search criteria. | P |
| JD-007 | Record source provenance for each discovery and ingested posting, including available source and capture details. | P |
| JD-008 | Preserve the original requisition content as captured, subject to source permissions and retention decisions. | P |
| JD-009 | Maintain a separately identifiable normalized requisition representation derived from source content. | P |
| JD-010 | Detect repeated or likely duplicate discoveries, associate them with the same requisition when appropriate, and identify recurring or renewed advertisements. | P |
| JD-011 | Establish canonical requisition identity across sources and captures. | P |
| JD-012 | Retain requisition version history when captured job content changes. | P |
| JD-013 | Track posting lifecycle, including active, closed, expired, withdrawn, unavailable or under-review states. | P |
| JD-014 | Track posting freshness and availability, and identify stale or unavailable source copies. | P |
| JD-015 | Flag suspicious or potentially fraudulent postings for review without treating a signal as a definitive finding. | P |
| JD-016 | Provide an administrator-managed catalog of discovery sources and their operational status. | P |
| JD-017 | Represent source permissions, access restrictions and applicable usage conditions for managed sources. | P |
| JD-018 | Preserve traceability from normalized fields and extracted requirements to original source evidence. | P |
| JD-019 | Associate multiple discovery sources and candidate submissions with the relevant shared requisition and version. | P |
| JD-020 | Configure discovery scope and operational controls, such as source coverage and search cadence, without assuming unrestricted access. | P |
| JD-021 | Maintain a shared job repository available for reuse across candidates. | A |
| JD-022 | Objectively analyze each unique requisition version once, with candidate-independent job analysis. | A |
| JD-023 | Reuse the shared job analysis across candidates rather than duplicating job analysis for each candidate. | A |
| JD-024 | Allow candidate-initiated discovery to contribute a job to the shared repository. | A |

Under DEC-017, the Job Analysis Agent produces candidate-independent technology classifications; each candidate's experience and directional technology equivalencies are applied by the Candidate Matching Agent. JD-024 does not authorize automated access to a source. Candidate-data privacy and access controls remain proposed/open (JM-009, OD-033).

## Technology equivalency (TE)

| ID | Requirement | Status |
|---|---|---|
| TE-001 | Maintain a persistent technology equivalency repository. | A |
| TE-002 | Represent equivalency as a percentage between 0% and 100%. | A |
| TE-003 | Support directional equivalency values. | A |
| TE-004 | Distinguish baseline equivalency from effective job-specific transferability. | A |
| TE-005 | Explicitly interchangeable requisition technologies receive 100% effective technology transferability. | A |
| TE-006 | An acceptable but less-preferred technology receives transferability above baseline and below 100%. | A |
| TE-007 | Provide rationale for each transferability adjustment. | P |
| TE-008 | Equivalency shall not override strict mandatory eligibility requirements. | A/P |
| TE-009 | Support context-specific equivalency assessment. | P |
| TE-010 | Version and audit equivalency records. | P |
| TE-011 | Discover and evaluate previously unknown relationships. | P |
| TE-012 | Maintain equivalency percentage and assessment confidence independently. | P |
| TE-013 | Preserve original requisition language supporting each adjustment. | P |
| TE-014 | Provide an administrator interface for equivalency management. | A |
| TE-015 | Administrator can add relationships and establish baseline percentages. | A |
| TE-016 | Administrator can modify, approve and deactivate relationships. | A/P |
| TE-017 | Administrator can independently define forward and reverse relationships. | A |
| TE-018 | Provide review queue for agent-proposed relationships. | P |
| TE-019 | Only authorized administrators approve master repository changes. | A/P |
| TE-020 | Maintain audit trail of equivalency changes. | P |
| TE-021 | Retain equivalency version used in historical assessments. | P |
| TE-022 | Support reevaluation using updated relationships. | P |

DEC-008 additionally establishes the four TR classifications as structured agent output rather than compulsory manual classification. DEC-009 establishes administrator management. The detailed workflow for approval and access remains open.

## Industry/domain equivalency (IE)

| ID | Requirement | Status |
|---|---|---|
| IE-001 | Provide administrator management of industry equivalencies. | P |
| IE-002 | Provide administrator management of business-domain equivalencies. | P |
| IE-003 | Define factors and criteria for industry/domain equivalency assessments. | P |
| IE-004 | Version and audit industry/domain equivalency records. | P |
| IE-005 | Define how industry/domain equivalencies apply to a specific requisition. | P |

Administrator technology and skill equivalency management is accepted (AUTH-007, TE-014–017); extending the equivalency repositories to industry and business domain is accepted in principle by DEC-033, while these detailed administrator functions remain proposed. Factors, weighting, governance and physical database structure remain open.

## Education and credential rules (EQ)

| ID | Requirement | Status |
|---|---|---|
| EQ-001 | Apply explicit education and credential qualification rules. | A |
| EQ-002 | Distinguish mandatory and preferred education/credential requirements. | A |
| EQ-003 | Do not let percentage equivalency override an employer's mandatory education/credential rule. | A |
| EQ-004 | Apply only employer-permitted substitutions when satisfying a stated requirement. | A |
| EQ-005 | Evaluate credential status, including validity and expiration. | A |
| EQ-006 | Evaluate employer-acceptable credential alternatives. | A |
| EQ-007 | Define configurable education/credential rules. | P |
| EQ-008 | Define verification evidence for education and credentials. | P |
| EQ-009 | Define treatment of credentials obtainable before employment. | P |
| EQ-010 | Define treatment of credentials obtainable after employment. | P |
| EQ-011 | Evaluate academic education and workplace experience independently. | A |
| EQ-012 | Do not automatically convert degrees into years of workplace experience. | A |
| EQ-013 | Do not infer competency solely from a degree or certification. | A |
| EQ-014 | Limit employer-permitted substitutions to satisfying the stated requirement. | A |
| EQ-015 | Preserve actual candidate experience independently of any substitution. | A |

EQ-001–006 and EQ-011–015 reflect DEC-034–035. Configuration, verification and timing details in EQ-007–010 remain proposed.

## Equivalency factors (EF)

| ID | Factor | Requirement | Status |
|---|---|---|---|
| EF-001 | Learning curve | Consider relative transition difficulty from source to target. | A |
| EF-002 | Breadth of functionality | Consider extent source capabilities encompass target capabilities. | A |
| EF-003 | Shared concepts | Consider common paradigms, principles and methodologies. | A |
| EF-004 | Specialized skills | Consider technology-specific skills not readily transferable. | A |
| EF-005 | Ecosystems | Consider differences in libraries, frameworks, tools, runtime and deployment. | A |

Apply factors independently for each direction and to administrator- and agent-defined equivalencies, with documented rationale (DEC-011). Weighting and scoring not approved.

## Authentication, user management and access control (AUTH)

Authentication, user management and role-based access control are cross-cutting requirements for the application. Statuses below preserve the accepted/proposed scope recorded for v0.3; proposed implementation choices are not approvals.

| ID | Requirement | Status |
|---|---|---|
| AUTH-001 | Require user authentication for authorized application use. | A |
| AUTH-002 | Support the Administrator and Candidate roles. | A |
| AUTH-003 | Every authorized user belongs to exactly one mutually exclusive role. | A |
| AUTH-004 | Make application capabilities role-specific; do not grant both roles to one user. | A |
| AUTH-005 | Administrators manage users and role assignments. | A |
| AUTH-006 | Administrators manage application configuration. | A |
| AUTH-007 | Administrators manage technology and skill equivalencies. | A |
| AUTH-008 | Administrators manage discovery sources. | A |
| AUTH-009 | Administrators manage equivalency review queues and audit records. | A |
| AUTH-010 | Candidates maintain their own profiles and resumes. | A |
| AUTH-011 | Candidates configure their search preferences. | A |
| AUTH-012 | Candidates run CareerIntel and review job assessments. | A |
| AUTH-013 | Candidates select Go Forward, Defer or Decline for opportunities. | A |
| AUTH-014 | Candidates prepare application materials, track applications and interviews, and participate in candidate review before submission. | A |
| AUTH-015 | Candidates report accepted employment, including employment obtained independently of CareerIntel. | A |
| AUTH-016 | Implement role membership using Cognito groups. | P |
| AUTH-017 | Verify tokens in the backend. | P |
| AUTH-018 | Maintain an immutable association between authenticated identity and application user. | P |
| AUTH-019 | Use AWS Cognito User Pools under the stevenmlinzer AWS account, region us-east-1. | A |
| AUTH-020 | Require email verification. | A |
| AUTH-021 | MFA is not required. | A |
| AUTH-022 | Set access-token and ID-token lifetimes to 60 minutes and refresh-token lifetime to 24 hours. | A |
| AUTH-023 | Enforce a 30-minute application inactivity timeout and a maximum continuous application session of 12 hours. | A |
| AUTH-024 | Require account recovery and set password recovery code lifetime to 60 minutes. | A |
| AUTH-025 | Enforce mutually exclusive roles: every authorized user has exactly one role. | A |
| AUTH-026 | Deny access when a user's role is missing or conflicting. | P |
| AUTH-027 | Invalidate sessions after account or role changes. | P |
| AUTH-028 | Preserve a candidate's saved work when access is interrupted or a session expires. | P |
| AUTH-029 | Allow candidates to self-register. | A |
| AUTH-030 | Assign only the Candidate role by default to self-registered candidates. | A |
| AUTH-031 | Prohibit public Administrator registration. | A |
| AUTH-032 | Require an existing Administrator to create subsequent Administrators. | A |
| AUTH-033 | Prevent users from elevating their own privileges. | A |
| AUTH-034 | Support Administrator invitations. | P |
| AUTH-035 | Audit Administrator account creation and role changes. | P |
| AUTH-036 | Define and secure initial Administrator bootstrap. | P |
| AUTH-037 | Prevent removal or deactivation of the last active Administrator. | P |

AUTH-019–025 record the accepted Cognito configuration and role policy. Exact pool name, login experience, password strength, optional individual MFA, recovery when verified email is unavailable, confidential-data access and detailed token/session/group mechanics remain open in the ODR. MFA not required does not decide whether optional per-user MFA may be offered.

## Employment outcomes (EO)

| ID | Requirement | Status |
|---|---|---|
| EO-001 | Allow a candidate to record employment acceptance. | A |
| EO-002 | Allow the candidate to record employment acceptance for an opportunity obtained independently of CareerIntel. | A |
| EO-003 | Define employment outcome attribution categories. | P |
| EO-004 | Define employment outcome metrics and reporting. | P |
| EO-005 | Decide whether employment acceptance suspends or pauses job discovery, including suspend/resume behavior. | P |

## Employment barriers (EB)

| ID | Requirement | Status |
|---|---|---|
| EB-001 | Identify candidate-specific employment barriers. | P |
| EB-002 | Classify barriers by category. | P |
| EB-003 | Assign severity independently of remediation difficulty. | P |
| EB-004 | Distinguish confirmed, supported, suspected and unknown barriers. | P |
| EB-005 | Provide supporting evidence. | P |
| EB-006 | Distinguish qualification from presentation barriers. | P |
| EB-007 | Evaluate potential overqualification and underqualification without automatic exclusion. | P |
| EB-008 | Evaluate career transitions and experience gaps. | P |
| EB-009 | Recommend barrier-specific corrective actions. | P |
| EB-010 | Maintain barrier history. | P |
| EB-011 | Identify recurring barriers across requisitions. | P |
| EB-012 | Analyze application, interview and employment outcomes. | P |
| EB-013 | Distinguish observed associations from proven reasons for unsuccessful applications. | P |
| EB-014 | Permit candidates to review, correct or dismiss barrier assessments. | P |
| EB-015 | Reevaluate barriers following relevant candidate information changes. | P |
| EB-016 | Support independent career improvement analysis. | A |
| EB-017 | Produce separate job-specific and career improvement assessments and recommendations. | A |
| EB-018 | Prevent career improvement recommendations from automatically altering individual job qualification assessments. | A |

## Resume intelligence (RI)

| ID | Requirement | Status |
|---|---|---|
| RI-001 | Upload and maintain multiple resumes. | P |
| RI-002 | Recommend an appropriate base resume. | P |
| RI-003 | Candidate selects preferred resume. | A |
| RI-004 | Generate targeted resumes from substantiated master profile data. | A |
| RI-005 | Identify qualification-specific presentation gaps. | P |
| RI-006 | Explain and substantiate modifications. | P |
| RI-007 | Accept, reject or revise modifications. | P |
| RI-008 | Require approval of final resume. | P |
| RI-009 | Prevent fabrication or misrepresentation. | A |
| RI-010 | Maintain resume version history. | P |
| RI-011 | Associate approved resumes with requisitions. | P |
| RI-012 | Preserve submitted resume versions. | P |
| RI-013 | Independently reevaluate resume alignment. | P |
| RI-014 | Support ATS-compatible formatting. | P |
| RI-015 | Support multiple professional templates. | P |
| RI-016 | Export Word, PDF and plain text. | P |
| RI-017 | Protect resume information from unauthorized access. | A |
| RI-018 | Identify potential master profile inconsistencies. | P |
| RI-019 | Support tailoring existing resumes. | A |
| RI-020 | Allow comparison and selection of generated alternatives. | A |

## Cover letter generation (CL)

| ID | Requirement | Status |
|---|---|---|
| CL-001 | Produce requisition-specific cover letters. | P |
| CL-002 | Use substantiated master candidate profile information. | P |
| CL-003 | Maintain consistency with the selected resume. | P |
| CL-004 | Prioritize important employer requirements. | P |
| CL-005 | Use verified employer research. | P |
| CL-006 | Support candidate writing preferences. | P |
| CL-007 | Incorporate candidate-provided motivation. | P |
| CL-008 | Handle employment barriers appropriately. | P |
| CL-009 | Prevent fabrication. | P |
| CL-010 | Support candidate review, editing and approval. | P |
| CL-011 | Provide independent cover letter quality assessment. | P |
| CL-012 | Maintain requisition-specific version history. | P |
| CL-013 | Preserve previously submitted letters. | P |
| CL-014 | Identify reevaluation triggers. | P |
| CL-015 | Support Word, PDF, plain-text and email-body formats. | P |
| CL-016 | Respect employer-specific cover letter instructions. | P |
| CL-017 | Prevent unauthorized sensitive information disclosure. | P |
| CL-018 | Retain evidence and employer research provenance. | P |
| CL-019 | Support hybrid automatic and interactive cover letter generation. | A |
| CL-020 | Ask targeted candidate questions where additional input improves personalization. | A |
| CL-021 | Require confirmation before adding newly disclosed qualifications to the master profile. | A |

## Candidate dashboard (CD)

| ID | Requirement | Status |
|---|---|---|
| CD-001 | Provide a personalized candidate dashboard. | P |
| CD-002 | Display independent eligibility, relevance and competitiveness assessments. | P |
| CD-003 | Provide detailed job assessments and supporting evidence. | P |
| CD-004 | Provide configurable opportunity filters and sorting. | P |
| CD-005 | Allow candidate-initiated CareerIntel runs. | P |
| CD-006 | Show discovery and evaluation run status. | P |
| CD-007 | Show completed, partial and failed run results. | P |
| CD-008 | Support Go Forward, Defer and Decline decisions. | P |
| CD-009 | Provide an individual application pipeline. | P |
| CD-010 | Support resume and cover letter preparation. | P |
| CD-011 | Identify actions requiring candidate attention. | P |
| CD-012 | Support configurable notifications. | P |
| CD-013 | Provide independent career improvement recommendations. | P |
| CD-014 | Provide job search performance metrics. | P |
| CD-015 | Support employment outcome reporting. | P |
| CD-016 | Provide access to excluded and uncertain requisitions. | P |
| CD-017 | Identify outdated assessments and changed requisitions. | P |
| CD-018 | Isolate candidate-specific data. | P |
| CD-019 | Provide source references and assessment history. | P |
| CD-020 | Use an action-first default candidate dashboard. | A |
| CD-021 | Allow candidate-configurable opportunity sorting. | A |
| CD-022 | Keep display ordering independent of underlying assessment scores. | A |

## Success measurement, evaluation and quality (SM)

| ID | Requirement | Status | Decision trace |
|---|---|---|---|
| SM-001 | Use qualified application-to-interview conversion as the primary business success metric and measure overall application-to-interview conversion separately. | A | DEC-080 |
| SM-002 | Measure employment outcomes independently, including interview, offer, acceptance, elapsed-time and applications-per-outcome metrics. | A | DEC-081 |
| SM-003 | Distinguish CareerIntel-discovered opportunities, externally discovered opportunities assisted by CareerIntel and independently pursued opportunities; do not attribute independent employment to CareerIntel. | A | DEC-089 |
| SM-004 | Measure job recommendation true positives, false positives, true negatives, false negatives, precision and recall. | A | DEC-081, DEC-082 |
| SM-005 | Independently evaluate mandatory/preferred requirement classification, technology identification, substitution classification, responsibility-level assessment and opportunities requiring investigation. | A | DEC-081, DEC-082 |
| SM-006 | Do not automatically classify uncertain requirements as satisfied or unsatisfied. | A | DEC-082 |
| SM-007 | Independently measure missed mandatory disqualifiers and incorrect exclusions for employment barriers. | A | DEC-083 |
| SM-008 | Require no observed critical mandatory disqualifier misses in the approved acceptance suite and prohibit representing uncertain requirements as confirmed facts. | A | DEC-083, DEC-087 |
| SM-009 | Independently evaluate experience, equivalency, education, credential, evidence-hierarchy and substitution accuracy, while distinguishing deterministic calculation correctness from equivalency validity. | A | DEC-081, DEC-084 |
| SM-010 | Require full compliance with approved applicable deterministic business-rule acceptance tests. | A | DEC-084 |
| SM-011 | Require factual integrity for generated resumes and cover letters and prohibit invented or materially misleading candidate claims. | A | DEC-085 |
| SM-012 | Trace material factual document claims to the master candidate profile or candidate-confirmed evidence. | A | DEC-085 |
| SM-013 | Independently evaluate factual accuracy, relevance and representation of documented qualifications in generated documents. | A | DEC-081, DEC-085 |
| SM-014 | Measure candidate productivity, including opportunity-review and unsuitable-opportunity investigation time, preparation/editing effort, productive applications per hour, clarification requests and time saved. | A | DEC-081 |
| SM-015 | Measure career-improvement effectiveness independently of current candidate qualifications. | A | DEC-081 |
| SM-016 | Measure operational costs and processing performance, including shared reuse, candidate-specific processing, latency, failures, retries, background completion and token consumption. | A | DEC-088 |
| SM-017 | Separate shared-analysis costs from candidate-specific processing and document-generation costs. | A | DEC-088 |
| SM-018 | Maintain an independently reviewed AI evaluation dataset, with development/calibration cases separated from held-out acceptance cases. | A | DEC-086 |
| SM-019 | Require separate acceptance suites for document generation, security, deterministic business rules and other applicable functionality. | A | DEC-084, DEC-086, DEC-087 |
| SM-020 | Prevent a passing aggregate evaluation score from overriding a failed mandatory release gate. | A | DEC-087 |
| SM-021 | Require no observed fabricated material candidate claims, unauthorized candidate-data access, critical adversarial failures or unresolved critical security defects before pilot release. | A | DEC-087 |
| SM-022 | Retain evaluation metrics, methodology versions and results for regression testing and continuous improvement. | A | DEC-090 |
| SM-023 | Establish historical candidate job-search baselines where credible and report absolute counts as well as percentages without claiming causation from before-and-after comparisons alone. | A | DEC-089 |
| SM-024 | Retain numerical performance targets, dataset sizing, metric thresholds and cost/performance targets as provisional until calibrated in detailed design, testing or pilot measurement. | A/P | DEC-080–090 |
| SM-025 | Resolve metric definitions, follow-up periods, pending outcomes, reference-review procedures, critical-failure definitions, confidence requirements and regression procedures through the ODR. | P | DEC-080–090 |

## Usage metering, cost attribution and billing (UM)

| ID | Requirement | Status | Decision trace |
|---|---|---|---|
| UM-001 | Record consumption for every applicable LLM request with unique usage, user, initiating-user, agent, operation, execution and provider-request identifiers where available. | A | DEC-101 |
| UM-002 | Record provider/model, input, output, cached, reasoning and total actual token consumption and execution timing. | A | DEC-101 |
| UM-003 | Record provider or calculated cost, candidate billable amount when determined, pricing configuration version and attribution classification. | A | DEC-103 |
| UM-004 | Distinguish estimated, unavailable and finalized usage and preserve actual consumption after failed operations. | A | DEC-101, DEC-103 |
| UM-005 | Prevent duplicate usage recording and distinguish retries that consume additional tokens. | A | DEC-101 |
| UM-006 | Support idempotent usage recording and reconciliation for synchronous and asynchronous execution. | A | DEC-101 |
| UM-007 | Attribute shared objective job requisition analysis to platform operating expenses. | A | DEC-088, DEC-102 |
| UM-008 | Attribute candidate-specific matching, barrier, career-improvement, resume and cover-letter processing to the applicable candidate. | A | DEC-102 |
| UM-009 | Attribute administrative AI operations normally to platform operating expenses. | A | DEC-102 |
| UM-010 | Attribute cost according to operation scope and purpose rather than agent identity alone. | A | DEC-102 |
| UM-011 | Preserve separate actual token consumption, provider cost and candidate billable amount measurements. | A | DEC-103 |
| UM-012 | Retain versioned pricing configurations and historical billing calculations. | A | DEC-104 |
| UM-013 | Record usage for shared and candidate-specific processing without double counting reused analysis. | A | DEC-102 |
| UM-014 | Provide candidates with daily, monthly and historical usage, agent/function usage, input/output totals and applicable estimated/finalized charges. | A | DEC-105 |
| UM-015 | Restrict candidate usage access to that candidate's own records. | A | DEC-105 |
| UM-016 | Provide administrators with system-wide, candidate, shared-expense, model/provider and reconciliation usage reporting. | A | DEC-105 |
| UM-017 | Support usage-limit, spending-threshold and abnormal-consumption configuration and monitoring. | A | DEC-105 |
| UM-018 | Support billing-data export and provider-invoice reconciliation without requiring unrestricted private-document access. | A | DEC-105 |
| UM-019 | Include usage metering, cost attribution, historical usage reporting and billing-data export in the MVP. | A | DEC-106 |
| UM-020 | Defer automated billing, subscription management, payment processing and commercial billing-platform integration. | A | DEC-106 |
| UM-021 | Do not establish a commercial billing formula until pricing policy is approved. | A | DEC-103, DEC-106 |

## Project governance and documentation (PG)

| ID | Requirement | Status | Decision trace |
|---|---|---|---|
| PG-001 | Maintain CareerIntel as an independent project with its own requirements, architecture, code and documentation. | A | DEC-091 |
| PG-002 | Preserve final project-owner authority over material business, architectural, scope and release decisions. | A | DEC-092 |
| PG-003 | Keep project governance roles distinct from application Administrator and Candidate roles. | A | DEC-092 |
| PG-004 | Use the CareerIntel GitHub repository as the authoritative source of approved project documentation and application code. | A | DEC-093 |
| PG-005 | Maintain the existing Markdown documentation set as the authoritative baseline and introduce additional directories only when later phases require them. | A | DEC-093 |
| PG-006 | Preserve Proposed, Accepted, Open, Rejected, Deferred and Superseded decision statuses and keep approval status distinct from implementation and testing status. | A | DEC-094 |
| PG-007 | Require project-owner approval, decision-history preservation and affected-document updates before materially changing an accepted decision. | A | DEC-094 |
| PG-008 | Reevaluate applicable software and tests after a material accepted-decision change. | A | DEC-094 |
| PG-009 | Apply change control to proposed changes, including impact evaluation, approval, register updates, design/code/test updates and Git validation. | A | DEC-094 |
| PG-010 | Allow routine implementation details that do not alter accepted requirements or architecture without a separate architectural decision. | A | DEC-094 |
| PG-011 | Version-control documentation baselines separately from application releases and preserve historical documentation versions. | A | DEC-095 |
| PG-012 | Require defined completion criteria and project-owner approval before formal development-phase transition. | A | DEC-096 |
| PG-013 | Assign open decisions to appropriate resolution phases and address affected decisions before implementing affected functionality. | A | DEC-097 |
| PG-014 | Produce detailed functional specifications before the technical design and implementation of applicable functionality. | A | DEC-098 |
| PG-015 | Maintain traceability among business requirements, architectural decisions, functional specifications, implementation and acceptance tests. | A | DEC-099 |
| PG-016 | Preserve the approved Phase 1 documentation as a tagged Git baseline after validation and project-owner approval. | A | DEC-100 |

## Architecture and nonfunctional outcomes (NFR)

The outcomes below trace to DEC-060–071. Detailed implementation choices remain open where identified.

| ID | Requirement | Status | Decision trace |
|---|---|---|---|
| NFR-001 | Provide backend application services using Python and FastAPI. | A | DEC-060 |
| NFR-002 | Provide the web interface using React, TypeScript and Vite. | A | DEC-061 |
| NFR-003 | Use a modular monolith with clearly defined functional boundaries and a separate background worker, not separate AI-agent microservices. | A | DEC-062, DEC-068 |
| NFR-004 | Use OpenAI Agents SDK and OpenAI API as the initial agent framework and provider. | A | DEC-063 |
| NFR-005 | Introduce a provider abstraction where practical without assuming provider interchangeability. | A | DEC-064 |
| NFR-006 | Separate deterministic business rules from AI interpretation and generation. | A | DEC-065 |
| NFR-007 | Use PostgreSQL, SQLAlchemy and Alembic as the primary structured-data persistence stack. | A | DEC-066 |
| NFR-008 | Use private Amazon S3 storage for document files. | A | DEC-067 |
| NFR-009 | Use persistent asynchronous background jobs with status, retries, idempotency and duplicate prevention. | A | DEC-068 |
| NFR-010 | Use Docker and Docker Compose for reproducible application environments. | A | DEC-069 |
| NFR-011 | Introduce AWS infrastructure incrementally based on operational requirements. | A | DEC-070 |
| NFR-012 | Support conventional software testing and AI agent evaluation. | A | DEC-071 |
| NFR-013 | Preserve backend authorization, candidate data isolation, private storage, encryption, auditability and privacy-conscious agent tracing. | A | DEC-062, DEC-067, DEC-070 |
| NFR-014 | Retain the shared versioned job requisition repository and candidate-specific evaluations. | A | DEC-062, DEC-065 |
| NFR-015 | Keep application decisions with the candidate. | A | DEC-062 |
| NFR-016 | Resolve specific LLM models, pgvector need, production database/backup configuration, hosting, queue, scheduling, network, monitoring, CI/CD, secrets, retention/deletion/recovery, performance targets, dependency versions and evaluation thresholds through later design decisions. | P | DEC-060–071 |

## Roadmap, MVP and pilot (RD)

| ID | Requirement | Status | Decision trace |
|---|---|---|---|
| RD-001 | Implement functional work incrementally through nine milestones within the seven-phase methodology. | A | DEC-072 |
| RD-002 | Include defined deliverables, completion criteria, test coverage and requirement traceability for every milestone. | A | DEC-076 |
| RD-003 | Implement authentication, authorization, security and candidate data isolation from the beginning. | A | DEC-073 |
| RD-004 | Establish applicable administrative catalogs, equivalencies and substitution configuration before qualification analysis. | A | DEC-074 |
| RD-005 | Prioritize job and candidate qualification accuracy before large-scale automated discovery. | A | DEC-075 |
| RD-006 | Deliver a complete, limited-scope MVP before advanced or large-scale capabilities. | A | DEC-077 |
| RD-007 | Include candidate and administrator authentication, profile/resume management, equivalencies, shared requisitions, ingestion, qualification/barrier analysis, career improvement, resume/cover-letter intelligence, dashboard and application/employment tracking in the MVP. | A | DEC-077 |
| RD-008 | Defer large-scale crawling, advanced employer research, automated submission, automated invoicing, subscription management, payment processing, commercial billing-platform integration, mobile applications and large-scale production infrastructure from the MVP. | A | DEC-077, DEC-106 |
| RD-009 | Design for multiple candidates from the beginning. | A | DEC-078 |
| RD-010 | Introduce live pilot participation incrementally through one candidate, approximately 3–5 candidates and approximately 10–25 candidates. | A/P | DEC-078 |
| RD-011 | Test multi-user authorization and candidate data isolation before any live pilot, including Stage 1. | A | DEC-073, DEC-078 |
| RD-012 | Progress pilot stages only after demonstrated quality, security, usefulness and operational readiness. | A | DEC-079 |
| RD-013 | Preserve candidate responsibility for application decisions. | A | DEC-020, DEC-062 |
| RD-014 | Establish schedules, staffing, pilot selection/duration/counts, discovery sources, budget and quantitative acceptance/release thresholds through later planning. | P | DEC-072–079 |

## Other requirements not yet assigned IDs

Candidate-facing profile entry, recommendations, tailored résumé assistance and targeted cover-letter authoring remain accepted project scope. Detailed functions for sections not yet reviewed remain proposed; formal IDs and acceptance criteria will be allocated during section-by-section review. Discovery and ingestion have JD identifiers above, with proposal/acceptance statuses recorded individually.

## Validation notes

Test cases must cover no/expired clearance, mandatory vs preferred clearance, absent facts vs confirmed gaps, each TR classification, unequal directional values, unknown equivalency, independent responsibility matching, alternative technologies explicitly accepted by employers, factual document generation, role-exclusive access, candidate-directed application decisions, separate requisition/application statuses, and external employment reporting. These are proposed acceptance-test themes only. Exact inputs, expected outputs, thresholds and test data are deferred. See ODR.
