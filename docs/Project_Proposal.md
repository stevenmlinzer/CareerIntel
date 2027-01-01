# Project Proposal

**CareerIntel v0.13 — 2027-01-01**

## 1. Project vision — Accepted

Build an agentic AI system that discovers job requisitions on the web, ingests them, analyzes relevance to a candidate's actual background and constraints, recommends further actions, and assists with applications. A candidate-facing website captures information; the system helps select or tailor a résumé and author a closely matched cover letter for each application.

Existing recommendations often rely on keywords and ignore barriers to interviews. The objective is meaningful interviews from qualified applications, not application volume. The system should answer: Is the candidate qualified? Competitive? What barriers might prevent an interview? How can experience be presented more effectively? Is applying worthwhile?

Initial use case: the user's own job search. Future multi-candidate support is proposed. No assumption that rejection reasons are known; distinguish evidence from hypotheses.

## 2. High-level architecture — Accepted as working baseline

The conceptual flow is candidate web portal → agent orchestrator → logical agent responsibilities → deterministic rules and validation → persistent data. Agent responsibilities need not be separately deployed services.

| Logical component | Responsibility |
|---|---|
| Candidate Web Portal | Profile, resumes, priorities, preferences, exclusions |
| Agent Orchestrator | Coordinate workflows, state and handoffs |
| Job Discovery Agent | Find and retrieve requisitions |
| Job Analysis Agent | Extract requirements, responsibilities, alternatives and evidence; classify technology requirements in structured output (DEC-008) |
| Candidate Matching Agent | Assess eligibility, relevance and competitiveness |
| Barrier Analysis Agent | Identify and explain candidate-specific employment barriers for individual requisitions |
| Job Evaluation responsibility | Coordinate the separate candidate-specific job assessment and application recommendation across matching and barrier analysis |
| Career Improvement responsibility | Independently analyze recurring barriers, development opportunities, search strategy and longer-term objectives; do not alter job qualification assessments |
| Résumé Agent | Select and tailor truthful résumé content |
| Cover Letter Agent | Prepare targeted narrative |
| Employer Research Agent | Research employer and role context |
| Feedback Agent | Analyze application outcomes |
| Technology Equivalency responsibility | Look up directional relationships, interpret context, propose unknown relationships; a dedicated agent is proposed, not mandated |
| Deterministic layer | Apply eligibility rules, bounded calculations, validation and data integrity |
| Persistent data layer | Profiles, jobs, technology relationships, evidence, applications, outcomes |
| Administrator Portal | Create and maintain master technology equivalencies (DEC-009) |

The repository is independent of candidate profiles, individual requisitions and application code. Keep candidate-specific overrides separate from master values as proposed in DEC-010. AWS Cognito User Pools in us-east-1 under the stevenmlinzer AWS account are accepted for authentication (DEC-023); data schemas, detailed authorization enforcement and agent contracts remain deferred.

### 2.1 Cross-cutting authentication, users and roles — Accepted requirements

Authentication, user management and role-based access control apply across the application. The two mutually exclusive roles are Administrator and Candidate; each authorized user must belong to exactly one role (DEC-019, DEC-024). Accepted Cognito configuration requires verified email and account recovery, does not require MFA, sets access and ID tokens to 60 minutes and refresh tokens to 24 hours, sets application inactivity to 30 minutes and maximum continuous application session to 12 hours, and sets password recovery codes to 60 minutes.

Candidates may self-register and receive only the Candidate role. Public Administrator registration and self-promotion are prohibited. After an initial Administrator is established through a bootstrap process still to be defined, subsequent Administrators must be created by an existing Administrator (DEC-025). The bootstrap method and safeguards against administrative lockout remain open.

**Administrator permissions:** manage users and roles; application configuration; technology and skill equivalencies; discovery sources; equivalency review queues; and audit records.

**Candidate permissions:** maintain their own profile and resumes; configure search preferences; run CareerIntel; review job assessments; select Go Forward, Defer or Decline; prepare resumes and cover letters; track applications and interviews; and report accepted employment, including employment obtained independently of CareerIntel.

Exact Cognito User Pool name, managed versus custom login, password strength, optional individual MFA, recovery without access to verified email, access to confidential candidate information, Cognito group implementation, backend token verification, identity association and detailed token/session enforcement remain open (AUTH-016–018, AUTH-026–028; ODR).

## 3. Candidate profile — Reviewed; detailed proposals remain open

The master professional profile is broader than a résumé. It should record qualifications, disqualifications, career goals and explicit exclusions.

| Category | Information |
|---|---|
| Professional history | Employers, positions, dates and actual responsibilities |
| Accomplishments | Measurable results, achievements and evidence |
| Technical skills | Individual technology inventory, proficiency and experience |
| Transferable skills | Leadership, management and communication |
| Education | Degrees, coursework |
| Credentials | Certifications and licenses |
| Security clearances | Current and previous level, access, status and dates |
| Career objectives | Desired roles and transitions |
| Compensation | Desired and minimum pay |
| Geography | Location, commute and relocation |
| Work preferences | Remote, hybrid, on-site and travel |
| Employment preferences | Full-time, part-time, consulting |
| Career challenges | Gaps, transitions and potential overqualification |
| Eligibility constraints | Requirements the candidate cannot satisfy |
| Candidate exclusions | Positions the candidate does not wish to pursue |
| Application history | Applications, interviews and rejections |
| Supporting evidence | Projects, portfolios, publications and demonstrated work |

### 3.1 Clearance and exclusions

User requirement: represent requisitions for which a candidate would not be considered, especially no current military/government clearance, TS (Top Secret), TS/SCI, and expired clearances. Capture structured level (none, Confidential, Secret, TS), SCI eligibility/access (current, previous, none, unknown), status (current, inactive, expired, revoked, unknown), previously held clearances, sponsor type (military, agency, contractor), relevant dates, polygraph type if relevant, and willingness to obtain, accept sponsorship or pursue reinstatement (yes/no/conditional). Do not assume a former clearance can be reinstated. Distinguish clearance eligibility from access; treat Public Trust separately. These detailed fields are proposed.

Proposed constraint types: hard disqualification (unmet mandatory requirement), hard exclusion (candidate choice), soft constraint (conditional). Candidate-defined criteria should be configurable rather than hardcoded: compensation, location, travel, licenses, degrees, military experience, authorization/sponsorship, employers, industries and work types. Missing data is not automatically disqualifying.

| Example for a candidate without active clearance | Proposed outcome |
|---|---|
| Active Secret, TS, TS/SCI or TS/SCI with polygraph required | Disqualified if genuinely mandatory |
| Ability to obtain clearance; employer sponsorship | Potentially eligible |
| Prior clearance preferred; inactive clearance acceptable | Evaluate history and exact wording |
| Clearance preferred but optional | Continue analysis |
| Public Trust | Separate evaluation |
| Ambiguous clearance wording | Investigate / clarify |
| No clearance required | Proceed |

DEC-001 proposes eligibility-first assessment; final exclusion workflow remains open, especially possible human review.

### 3.2 Granular technical competency

The user requires technology-by-technology analysis. Use an extensible taxonomy: languages (Python, Java, C#, JavaScript, TypeScript, COBOL); frameworks (React, Angular, FastAPI, Django, Spring Boot); cloud platforms and services (AWS, Azure, Google Cloud, EC2, S3, Lambda, Bedrock); databases; AI/LLMs/RAG and SDKs; containers/orchestration; DevOps; operating systems; enterprise applications; architecture; integration; security; methodologies; industry-specific technologies.

Each technology record should contain technology/version, duration, first and last used, proficiency, experience type (professional, academic, personal project, training), production experience, responsibility, scale, certifications, evidence and willingness to continue. Years alone do not determine proficiency.

Proposed scale: 0 none; 1 awareness; 2 foundational; 3 practitioner (independent routine work); 4 advanced (complex problems/design); 5 expert (deep expertise, optimization, technical guidance). Proficiency is separate from organizational seniority. Exact scale is not yet approved.

### 3.3 Responsibilities and scope

User requirement: compare the candidate's actual responsibilities with those sought by the employer independently of technology matching. Do not infer actual authority solely from job titles.

Proposed classifications: R1 contributor; R2 independent contributor; R3 senior contributor; R4 technical lead; R5 architect; R6 manager; R7 director; R8 executive. These represent responsibility types/scopes, not a strict hierarchy; multiple can apply.

Capture hands-on development, system design, architecture, technical decision authority, technical leadership, people management, project/program management, financial accountability, strategy, stakeholders, vendors, customers, governance, operations, executive communication and business development. Scope indicators include direct/indirect reports, teams/projects/programs, budgets/revenue, system complexity and users, geographic/organizational reach, decision authority, regulatory complexity, frequency and recency.

Distinguish responsibilities previously/currently performed from those desired, acceptable or avoided. Overqualification should not automatically disqualify: a candidate may deliberately seek a less demanding role or return to hands-on work. Underqualification and overqualification are assessed by evidence and candidate goals, not title alone.

## 4. Job discovery and ingestion — Reviewed; detailed proposals remain open

Discovery, ingestion and analysis are distinct responsibilities (proposed DEC-014). Discovery locates potential opportunities and records where/how they were found; ingestion captures and preserves requisition content; analysis extracts and classifies job requirements. These conceptual boundaries do not prescribe separate deployed agents or technical components. The accepted shared-repository and reuse principles are DEC-017.

### 4.1 Proposed discovery sources and preferences

Proposed discovery channels include public web discovery, employer career websites and applicant tracking system pages, job boards only where access and use are authorized, job-alert/recommendation emails, and candidate-submitted URLs, files or pasted job descriptions. Prefer the original employer posting when it can be identified. Follow source terms, permissions, and applicable access restrictions; no source is approved merely because it is publicly reachable. Candidate discovery preferences should be configurable, potentially including role/title, skills, industry, geography, work arrangement, compensation, employment type, travel and exclusions. These details, source coverage, search cadence and preference controls remain proposed.

An administrator-managed catalog of discovery sources is proposed (DEC-016). Candidate-initiated discovery is accepted as a way to contribute a job to the shared repository (JD-024); it does not imply authorization to access the source by automated means. Candidate identity handling and privacy controls remain open (JM-009, OD-033).

### 4.2 Proposed ingestion, provenance and lifecycle

For each captured requisition, retain the available original posting content and a separately identifiable normalized representation. Record source provenance such as source URL/name, employer or ATS, discovery channel, capture time and relevant source identifiers. Preserve source evidence so extracted/normalized fields can be traced to the original; the schema and retention policy remain open.

The proposed canonical job repository would deduplicate repeated discoveries, retain source associations, and maintain version history when a posting changes. Distinguish a unique requisition and its versions from separate requisitions that happen to share an employer, title or text. Track posting lifecycle states such as active, closed, expired, withdrawn, unavailable and under review; define source-of-truth and transition rules during detailed design. A posting withdrawal should update status and candidate recommendation without erasing its history (accepted behavior under DEC-018).

Proposed detection includes duplicate or near-duplicate postings, repeated/renewed advertisements, material requirement changes, stale or unavailable postings, conflicting source copies and suspicious or potentially fraudulent postings. Suspicion is an investigation signal, not a definitive fraud finding. Administrator management of source catalog entries and source status is proposed; permissions, review workflow and monitoring behavior are unresolved.

### 4.3 Accepted shared analysis behavior

The shared job repository, objective job analysis once per unique requisition version, reuse of that analysis across candidates, and contribution from candidate-initiated discovery are accepted (DEC-017, JD-021–024). The Job Analysis Agent's technology classifications are candidate-independent. The Candidate Matching Agent separately uses each candidate's experience and directional technology equivalencies; eligibility, relevance, competitiveness, barriers and application recommendations remain candidate-specific. Triggered reevaluation behavior is in DEC-018 and JM-010. These accepted principles do not approve a canonical identity algorithm, version detection method, scoring formula, access model or implementation design.

### 4.4 Review outcome

Section 4 has been reviewed for conceptual scope and acceptance status. The detailed discovery, source, ingestion, identity, versioning, lifecycle and suspicious-posting functions above remain proposed unless marked accepted. Resolve outstanding details in the ODR before implementation. Sections 5, 6 and 7 are now reviewed; Section 8 — Cover Letter Generation is next, and the project remains in Phase 1.

## 5. Job relevance and competitiveness — Reviewed; detailed assessment decisions remain open

The assessment scope is to consider eligibility, relevance and competitiveness independently; this is a proposed assessment framework (DEC-026). Eligibility concerns employer-mandated requirements and candidate hard exclusions; relevance concerns fit with qualifications and career preferences; competitiveness concerns evidence of suitability relative to the role. Do not describe a competitiveness or match score as an interview probability. Whether mandatory eligibility is always evaluated separately from weighted scoring remains proposed (DEC-028; ODR).

Evaluate, as applicable, each individual technology, professional skill, industry experience, business domain experience, education, certification and other professional credential, responsibility alignment, experience duration, recency, proficiency, career preferences, compensation and work arrangements. Do not conflate industry with business domain. Directional professional-skill equivalencies are proposed (DEC-027); the already accepted administrator skill-equivalency functionality does not accept the detailed assessment framework. Industry and business-domain equivalency percentages are accepted in principle (DEC-033), but their criteria remain open.

Distinguish confirmed qualification gaps from information that is unknown or not substantiated (DEC-029 remains proposed). Maintain assessment confidence separately from all match, relevance, competitiveness and equivalency scores (DEC-030 remains proposed; technology equivalency confidence is already distinct from its percentage under DEC-011). Preserve the distinction between actual qualifications substantiated by the master candidate profile and how a selected résumé presents them (DEC-031). A poorly written résumé must not lower the assessment of actual qualifications, and polished presentation must not inflate qualifications.

Evaluate total experience, recency, proficiency and level of responsibility as separate dimensions; none substitutes for another (DEC-032). Evaluate industry experience separately from business-domain experience, using directional equivalency percentages; forward and reverse percentages can differ (DEC-033). Education and credentials use explicit qualification and substitution rules, not percentage equivalency alone (DEC-034). Academic degrees and certifications are not workplace experience, proficiency, management experience or responsibility and must not be automatically converted to them (DEC-035). For technology competency, use the evidence hierarchy in DEC-036 as a guiding principle, not an inflexible scoring formula.

The detailed scoring weights, importance of requirements, experience recency, current proficiency, overlapping use periods, evidence weights, education substitution governance and independent resume reevaluation rules are unresolved in the ODR. Earlier illustrative overall score (82/100), technical score (85%) and technology equivalency examples are examples only, not validated or approved metrics.

### 5.1 Technology-specific matching

Extract each technology requirement, mandatory/preferred status, wording, years, proficiency and role context. Compare independently; identify exact, equivalent, transferable, partially transferable, missing or unknown experience. E.g., Python 8 years vs 5 required; AWS 5 vs 3; Docker 3 vs 2; REST APIs 10 vs 5; Kubernetes 1 vs 3; Terraform/PostgreSQL preferred and met; Azure preferred with no documented experience. Investigate whether equivalent experience is accepted. An alternative cannot override a genuinely strict eligibility criterion.

### 5.2 Directional technology equivalency — Accepted principle

Source = candidate's demonstrated technology; target = employer's requested technology. Baseline percentage measures transferable knowledge/skills, not an interview probability or literal years of direct experience. Each direction can differ. Example: TypeScript → JavaScript 95%, reverse 85%; C++ → C 90%, reverse 60%; C# ↔ Java 80% in this illustrative example. Other illustrative values: Java required from Python 55%, from Kotlin 85%; Oracle Database required from PostgreSQL 80%; SQL Server required from Oracle 75%; AWS required from Azure 70%; Azure required from Google Cloud 70%; React required from Angular 60%; FastAPI required from Flask 75%; Jenkins required from GitHub Actions 75%; Docker required from Kubernetes is context dependent; Kubernetes required from Docker 40%; REST required from SOAP 45%; OpenAI Agents SDK required from LangGraph 65%. Values are unvalidated, not approved defaults.

Forward/reverse values may be maintained independently; no automatic reverse inference. Non-transitivity is a proposed safeguard, not an accepted rule: A→B and B→C must not automatically determine A→C without evaluation.

Five accepted assessment factors (DEC-011): relative learning curve, breadth of functionality, shared concepts, specialized skills, and ecosystem differences (libraries, frameworks, tools, runtimes, deployment). Factors apply in each direction to agent and administrator assessments. Context matters: Java/C# design patterns may transfer much more readily than runtime optimization or framework-specific development. Factor weights, scoring, aggregate formula, override authority and validation are open for detailed design.

### 5.3 Requisition-specific requirements — Accepted classification principle

The Job Analysis Agent produces structured output, not manual per-technology entry.

| ID | Employer's wording | Effective requirement assessment for alternative experience |
|---|---|---|
| TR-01 | Only requested technology acceptable | Alternative does not satisfy; 0% requirement satisfaction; underlying baseline retained |
| TR-02 | Requested technology, no explicit substitution language | Baseline equivalency |
| TR-03 | Requested technology preferred, another acceptable | Above baseline and below 100%; agent determines adjustment |
| TR-04 | Either technology equally acceptable | 100% transferability for the technology selection requirement |

Example: C# → Java baseline 80%; specific Java = 80%; Java preferred and C# acceptable = e.g., 92%; Java or C# = 100%. Exclusive Java without direct experience = 0% requirement satisfaction, 80% intrinsic equivalency; mandatory eligibility fails if strict. Even 100% selection transferability does not imply experience duration, proficiency or scope is satisfied. Ambiguity and mandatory status are separate dimensions; exact wording and evidence retained.

Proposed bounded model: T = E + (1 − E) × A, where E is baseline, A is agent-determined adjustment strictly between 0 and 1 for TR-03, and T is effective transferability; E=.80, A=.60 gives .92. Deterministic layer performs calculation and validation. Edge case E=100% or rounding to 100% under TR-03 is unresolved. This formula is not approved.

Illustrative structured output fields: required_technology, candidate_technology, requirement_classification (TR-03), requirement_mandatory, baseline_equivalency (80), effective_transferability (92), equivalency_source (administrator_approved), equivalency_record_id (TE-0001), equivalency_version, confidence, requisition_evidence, rationale, human_review_required. Exact schema and confidence thresholds deferred.

Illustrative unweighted technology report:

| Requirement | Candidate | Baseline | Effective |
|---|---|---:|---:|
| Java; C# acceptable | C# | 80% | 92% |
| AWS or Azure | Azure | 70% | 100% |
| PostgreSQL | Oracle | 80% | 80% |
| React preferred; Angular acceptable | Angular | 60% | 85% |
| Docker | Docker | 100% | 100% |
| Kubernetes | Docker | 40% | 40% |
| REST APIs | REST APIs | 100% | 100% |
| Unweighted average | Illustrative only | 75.7% | 85.3% |

### 5.4 Administrator equivalency management — Accepted capability

Authorized administrator can add and maintain master equivalency relationships without code changes. Proposed functions: search, add technology, independent forward/reverse percentages, optional symmetric entry, rationale, review, edit, deactivate and historical audit. Proposed fields: ID, source, target, baseline %, category, type, direction, shared competencies, differences, rationale, source, confidence, approval status, version, last review and active status. Confidence is separate from equivalency percentage.

Unknown relationships: proposed agent-generated provisional value with rationale and admin review queue; permanent approval reserved to authorized administrator. Provisional scoring policy open. Candidate can review/override individual job assessments; master changes are a distinct administrator action (DEC-010 proposed). Optional review for unambiguous/known relationships; proposed exception-based or configurable HITL for low confidence, ambiguity, unknown relationship, disqualification and repository changes. No mandatory manual classification of every technology. Decision gates for final exclusions and approval are unresolved.

### 5.5 Independent responsibility assessment

Compare actual versus required dimensions and scale. Example for Director of Enterprise Architecture: candidate may exceed architecture and technical leadership requirements while lacking people management or financial accountability. Evaluate gaps and whether they are mandatory, and career preference. A proposed 0–5 responsibility-dimension chart was illustrative only; definitions and weighting are open. Technical proficiency, title and seniority are not proxies for management or budget authority.

### 5.6 Profile qualifications and resume presentation — Accepted principles; classifications proposed

The master candidate profile is authoritative for substantiated qualifications. Evaluate a selected resume's presentation of those qualifications independently (DEC-031). Proposed detailed gap classifications include qualification gaps, presentation gaps, evidence gaps, terminology gaps, underrepresentation and overrepresentation. Identifying unsupported/overstated claims, omitted qualifications, substantiated resume improvements, requirement-by-requirement comparisons and independent reevaluation are tracked at their individual BRR statuses; acceptance of the core principles does not approve each proposed function.

### 5.7 Experience dimensions — Accepted principle; detailed rules open

Independently evaluate total experience, recency, proficiency and responsibility level (DEC-032). Historical experience periods, calculation of overlapping periods, current versus historical proficiency, period-specific responsibilities and methodologies remain proposed or open (ODR).

### 5.8 Industry and business domain — Accepted principle; criteria open

Assess industry experience independently from business-domain experience. Use directional equivalency percentages; one direction does not determine the reverse (DEC-033). Extend the proposed administrator equivalency portal to technology, professional skill, industry and business-domain repositories. Assessment factors, weighting, governance and physical database structure remain open.

### 5.9 Education, credentials and technology evidence — Accepted principles

Education and professional credentials are evaluated through explicit employer qualification and substitution rules. Mandatory degrees, certifications and occupational licenses must be satisfied according to employer requirements; evaluate validity, expiration and acceptable alternatives (DEC-034). Keep academic degrees and professional experience separate. Do not automatically convert degrees or certifications into workplace experience, proficiency, management experience or responsibility. Employer-authorized substitutions apply only to satisfying the stated requirement, while actual candidate experience remains separately recorded (DEC-035).

For technology competency, the accepted guiding evidence hierarchy is: (1) paid professional production experience; (2) paid professional development and implementation experience; (3) technology-specific professional certification; (4) substantial personal or open-source projects; (5) technology-specific academic coursework; (6) general academic degree; and (7) self-reported familiarity (DEC-036). This is not an inflexible scoring formula. Consider depth, responsibility, complexity, recency and demonstrated accomplishments. Certification is technology-specific knowledge evidence, not automatic satisfaction of professional experience requirements.

### 5.10 Review outcome

Section 5 is reviewed. Accepted principles are recorded in DEC-031–036; proposed principles and unresolved detailed decisions remain explicitly identified in the BRR, ADR and ODR. Section 6 — Employment Barrier Analysis is reviewed with detailed proposals retained in the BRR, ADR and ODR. Section 7 — Résumé Intelligence is reviewed with detailed proposals retained in the BRR, ADR and ODR. Section 8 — Cover Letter Generation is next. Phase 1 remains in progress.

## 6. Employment barrier analysis — Reviewed; detailed proposals remain open

Employment barriers are candidate-specific factors that may affect eligibility, qualification, presentation, competitiveness or application success. Analyze them for each requisition and preserve cumulative candidate patterns separately. Barrier analysis shall include eligibility, qualification, responsibility, presentation, career alignment, employment conditions and external barriers. It shall not infer protected characteristics or unsupported employer motives.

### 6.1 Barrier categories and distinctions

Proposed categories include:

- eligibility barriers: unmet or uncertain employer-mandated requirements;
- qualification barriers: insufficient, missing or questionable demonstrated qualifications;
- responsibility barriers: mismatched responsibility level or scope;
- presentation barriers: unclear, omitted or weak presentation of otherwise substantiated qualifications;
- career alignment barriers: differences between candidate goals and the role or career direction;
- employment condition barriers: compensation, location, travel, schedule, work arrangement or other stated conditions;
- external barriers: conditions outside the candidate's direct qualifications, such as posting availability or hiring-process constraints.

Qualification barriers concern actual substantiated qualifications. Presentation barriers concern how qualifications are expressed or omitted in a resume or application. A poor presentation shall not reduce the assessment of actual qualifications, and polished presentation shall not inflate them.

Potential overqualification and underqualification shall be evaluated as evidence-based concerns, not automatic exclusions. Consider candidate goals, willingness, role scope, responsibility level, career transition objectives and the actual requisition. Do not infer that a candidate will reject or accept a role solely from title or experience.

Career transitions, employment gaps and technology experience recency shall be evaluated with context. Candidate reasons, intervening work, continuing education, demonstrated current capability, responsibilities and evidence may affect interpretation. Absence of a reason or information is not proof of an adverse condition.

### 6.2 Severity, remediation and evidence

Severity and remediation difficulty are independent. Proposed severity levels are critical, high, moderate, low and informational. Proposed independent remediation classifications are immediately addressable, short-term, long-term, conditional, not currently addressable and unknown.

Proposed evidence classifications are confirmed, supported, suspected and unknown. A confirmed barrier has sufficient direct evidence; supported is substantiated by multiple or reliable indications; suspected is plausible but incomplete or indirect; unknown means relevant evidence is unavailable or insufficient to classify. Missing information alone is not a confirmed gap.

Each barrier should retain supporting evidence, source, requisition context, candidate-authored context and assessment history. No barrier assessment may assert a protected characteristic or an employer's undisclosed motive. Observed associations, for example a higher frequency of a barrier among unsuccessful applications, are not established hiring decisions or proven reasons for rejection.

### 6.3 Requisition-specific and cumulative analysis

Analyze a candidate's barriers for each requisition independently, including its requirements, alternatives, conditions and application context. A requisition-specific recommendation shall explain whether a barrier affects eligibility, qualification, presentation, competitiveness or application strategy.

Separately identify recurring barriers across requisitions. Cumulative analysis may summarize patterns and trends but shall preserve each source requisition and shall not silently transfer a conclusion or correction to every other requisition.

### 6.4 Recommendations and candidate review

Barrier-specific recommendations may include truthful resume improvements, measurable accomplishment evidence, transferable experience evidence, credential investigation, training or development planning, role targeting, networking, direct outreach or application sequencing. Recommendations shall be actionable and tied to the supporting evidence and barrier classification.

Candidates may review, correct, dismiss or add context to a barrier assessment. Corrections and relevant candidate information changes shall trigger reevaluation as appropriate. Maintain barrier history, including prior classifications, evidence, candidate actions, recommendations and outcome-related reevaluation.

### 6.5 Application funnel and outcomes

Analyze application, interview and employment outcomes when authorized and available. Preserve funnel stages and outcome evidence without assuming that a listed barrier caused a decision. Incomplete or unavailable employer feedback shall remain incomplete; generic rejection, silence or missing details shall not be converted into a confirmed employer reason.

Employment outcome feedback may inform reevaluation and career improvement analysis, but observed associations remain distinct from proven reasons for unsuccessful applications.

### 6.6 Review outcome

Section 6 is reviewed. The detailed Section 6 design proposals above remain proposed unless explicitly accepted in DEC-041 or other accepted requirements. DEC-037–040 and EB-001–015 are proposed. DEC-041 and EB-016–018 establish accepted, independent job evaluation and career improvement functions. Section 7 — Résumé Intelligence is reviewed and Section 8 — Cover Letter Generation is reviewed. Section 9 — Candidate Dashboard is next. Phase 1 remains in progress.

## 7. Résumé intelligence — Reviewed; detailed proposals remain open

The master candidate profile remains the authoritative source for substantiated qualifications. Candidates may upload and maintain multiple base resumes for different career objectives. CareerIntel may recommend an appropriate base resume for a requisition, but the candidate selects the preferred resume. Candidates may tailor an existing resume or generate a new requisition-specific resume from substantiated master-profile information. Candidates may compare alternatives and select the resume they prefer.

### 7.1 Evidence and gap analysis

Map each requisition requirement to evidence in the master candidate profile and the candidate-selected base resume. Identify requirement-by-requirement presentation gaps separately from qualification gaps. Presentation analysis may identify omitted, weakly described or inconsistently presented substantiated evidence without reducing the actual qualification assessment.

Proposed resume generation explains and substantiates each material modification. Evidence-based factual validation shall prevent fabrication or misrepresentation of achievements, skills, history, credentials, metrics or qualifications. Candidate confirmation and source traceability remain safeguards. Potential inconsistencies in the master profile or between profile evidence and a base resume shall be identified for candidate review rather than silently resolved.

### 7.2 Tailoring, prioritization and formatting

Prioritize relevant content for the requisition while preserving truthful scope and chronology. A tailored resume or newly generated resume may include a position-specific summary, accomplishments and skill sections grounded in substantiated evidence.

Formatting shall be ATS-compatible where practical, including stable, readable structure and plain-text-extractable content. ATS compatibility does not establish or imply a validated ATS ranking, pass/fail or interview-probability claim.

Professional templates may support consistent, readable presentation. Candidate customization, template governance and exact implementation remain open. Export support shall include Word, PDF and plain-text formats.

### 7.3 Candidate control and history

Candidates shall review proposed changes and may accept, reject or revise them. Final resume approval shall remain with the candidate. Approved requisition-specific resumes shall be associated with their requisitions, with version history retained and the exact submitted version preserved.

Resume alignment shall be reassessed independently after relevant changes. Presentation optimization shall not inflate qualifications or reduce the assessment of substantiated qualifications.

### 7.4 Review outcome

Section 7 is reviewed. DEC-042–046 and RI-001–002, RI-005–008, RI-010–016 and RI-018 remain proposed. DEC-047, RI-003–004, RI-009, RI-017 and RI-019–020 are accepted. Section 8 — Cover Letter Generation is next. Phase 1 remains in progress.

## 8. Cover letter generation — Reviewed; detailed proposals remain open

Generate requisition-specific cover letters from the master candidate profile, selected resume, shared requisition analysis, candidate matching, barrier analysis, employer research and candidate preferences. Requirement-specific content shall be prioritized so that relevant substantiated evidence is presented clearly and accurately.

### 8.1 Evidence, research and personalization

Employer research shall use verifiable source provenance and distinguish employer facts from interpretation or generated narrative. Transferable experience shall be represented accurately, with evidence and context rather than overstated equivalency.

Employment barriers shall be handled appropriately and only with authorized use of relevant candidate information. Sensitive or personal details shall not be disclosed merely because they may appear in a candidate profile or barrier assessment.

Candidate writing preferences may configure style, length, emphasis and motivation. A cover letter shall incorporate candidate-confirmed motivation and relevant accomplishments.

### 8.2 Factual validation and quality

Generated letters shall be factually validated and consistent with the selected resume and substantiated master-profile evidence. Fabrication, unsupported accomplishment or credential claims and contradictions with the selected resume shall be prevented.

Cover letter quality shall be assessed independently from eligibility, qualification, resume alignment and application recommendation. Quality assessment shall not silently alter those assessments.

### 8.3 Hybrid workflow, review and history

CareerIntel shall automatically generate an initial draft using substantiated candidate information and the requisition. Where additional candidate input can improve personalization, it shall ask targeted questions. Newly disclosed qualifications shall be offered for inclusion in the master profile and shall not be added without candidate confirmation.

Candidates shall review, revise and approve cover letters. Requisition-specific versions shall preserve history and previously submitted letters. Relevant input changes, including profile, resume, requisition, matching, barrier or employer-research changes, shall trigger reevaluation as defined.

### 8.4 Formats and submission boundary

Cover letters shall support Word, PDF, plain-text and email-body formats. Employer-specific cover-letter instructions shall be respected. Generation is separate from application submission; automated submission remains outside the generation workflow and requires separate authorization.

### 8.5 Review outcome

Section 8 is reviewed. DEC-048–052 and CL-001–018 remain proposed. DEC-053 and CL-019–021 are accepted. Section 9 — Candidate Dashboard is next. Phase 1 remains in progress.

## 9. Candidate dashboard — Reviewed; detailed proposals remain open

The candidate dashboard shall use role-specific navigation and present personalized, actionable opportunity summaries. The default dashboard shall prioritize actionable tasks, pending application preparation, upcoming interviews and newly identified relevant opportunities (DEC-059). Candidates may independently sort opportunities by relevance, competitiveness, posting date, compensation and other supported criteria; display ordering shall not modify underlying assessments or scores (DEC-058–059).

### 9.1 Assessment, discovery and reevaluation

Display eligibility, relevance and competitiveness independently, with detailed requisition assessments and supporting evidence. Preserve source references and assessment history. Provide candidate-initiated discovery, evaluation and reevaluation runs, with status and completed, partial or failed results. Reuse objective candidate-independent job analyses without hiding candidate-specific assessments.

Provide configurable opportunity filters and sorting. Identify changed requisitions and outdated assessments. Allow access to uncertain and excluded requisitions for review rather than silently hiding them.

### 9.2 Application pipeline and preparation

Support each candidate's individual application lifecycle and task management, including pipeline stages for evaluation, preparation, submitted, interviewing and offers. Candidates shall be able to manage resume and cover-letter preparation, Go Forward, Defer and Decline decisions, upcoming tasks and actions requiring attention.

Notifications and dashboard preferences shall be configurable, subject to unresolved method, frequency and default-policy decisions.

### 9.3 Career improvement and outcomes

Provide an independent career improvement dashboard consistent with DEC-041. It may present recurring barriers, development opportunities, search strategy and longer-term objectives without automatically changing individual job qualification assessments.

Report employment outcomes and search-performance metrics for the candidate. Metrics, denominators and thresholds remain open.

### 9.4 Usage reporting

Candidates shall receive daily and monthly token-consumption reports, historical consumption, usage by agent and functionality, input and output token totals, and estimated or finalized charges where applicable. Remaining usage allowances may be displayed when later configured. Candidates may access only their own usage records.

Administrators shall receive system-wide usage reporting, including consumption across users, individual candidate usage, shared platform expenses, model and provider consumption, pricing-configuration management, usage limits and spending thresholds, abnormal-consumption monitoring, billing-data export and provider-invoice reconciliation support. Administrative reporting shall not require unrestricted access to private candidate documents.

Quota, pricing and reconciliation policies remain open.

### 9.5 Isolation and review outcome

Candidate-specific data, assessments, decisions and application history shall remain isolated from other candidates.

Section 9 is reviewed. DEC-054–057 and CD-001–019 remain proposed. DEC-058–059 and CD-020–022 are accepted. Section 10 — Technology Stack is next. Phase 1 remains in progress.

### 9.1 Candidate application and employment workflow — Accepted

The candidate-centered workflow is: discovery → evaluation → candidate review → Go Forward / Defer / Decline → preparation → candidate review → submission → interviewing → offer → acceptance. Go Forward means the candidate elects to proceed to preparation; it does not automatically submit an application. Candidate review remains part of preparation before submission.

Shared requisition status is distinct from an individual candidate's application status (DEC-021). A candidate's decision or application progress must not overwrite the shared requisition's lifecycle status. Candidates may report accepted employment, including an opportunity found or pursued outside CareerIntel (DEC-022). Attribution categories, outcome reporting and whether acceptance pauses job discovery remain open.

## 10. Technology stack — Reviewed and accepted

The accepted development environment is AWS EC2 Ubuntu with VS Code Remote SSH, Codex, Git and GitHub. Authentication uses AWS Cognito User Pools in us-east-1, retaining the previously accepted authentication policies. The backend uses Python and FastAPI; the frontend uses React, TypeScript and Vite. OpenAI Agents SDK and the OpenAI API are the initial agent framework and LLM provider. PostgreSQL, SQLAlchemy and Alembic provide persistence and migrations; Pydantic provides structured validation. Amazon S3 provides private document storage. Long-running agent and scheduled operations run in a separate Python background worker with persistent job tracking.

Docker and Docker Compose provide reproducible application environments. pytest and an AI agent evaluation dataset provide conventional and AI-specific testing. GitHub Actions is the planned CI/CD tooling; its detailed implementation remains open.

### 10.1 Architecture and boundaries

CareerIntel shall use a modular monolith with clearly defined functional boundaries and a separate background-processing worker. AI agents shall not be deployed as separate microservices. Independent logical modules shall cover identity, candidate profiles, jobs, equivalencies, qualification analysis, employment barriers, resumes, cover letters, applications, orchestration and auditing.

The accepted modular monolith shall include a persistent usage metering and cost-attribution component. PostgreSQL shall store structured usage records, pricing configurations, historical consumption and billing attribution. Metering shall support synchronous and asynchronous agent execution.

Technical design shall define provider usage capture, idempotency, reconciliation, retry handling, access control and historical-record integrity. No additional microservice or external billing provider is required at this stage.

Every applicable LLM request shall record a unique usage identifier, applicable user and initiating-user identifiers, agent, operation and execution identifiers, provider request identifier when available, provider and model, input/output/cached/reasoning/total token consumption, provider or calculated cost, candidate billable amount when determined, pricing configuration version, execution timestamp, associated requisition where applicable, attribution classification and execution/reconciliation status.

Usage capture shall use provider-reported values where available and avoid double counting tokens included in other provider-reported categories. Estimated, unavailable and finalized usage shall be distinguishable. Actual consumption shall be recorded even after operations fail following token consumption. Retries that incur provider consumption shall remain distinct from duplicate usage records. Usage recording and reconciliation shall be idempotent.

Cost attribution categories are shared platform consumption, candidate-specific consumption and administrative consumption. Shared objective job-requisition analysis is a platform operating expense and shall not be charged entirely to the initiating candidate. Reuse shall not create additional consumption unless a new model request occurs. Candidate-specific matching, barrier analysis, career improvement, resume processing and cover-letter generation shall be attributed to the candidate. Administrative AI operations shall normally be platform expenses. Attribution shall depend on operation scope and purpose rather than agent identity alone.

Actual token consumption, actual or calculated provider cost and candidate billable amount shall remain independent measurements. Pricing configurations and historical billing calculations shall be versioned and auditable. No commercial billing formula shall be established before pricing-policy approval.

Deterministic business rules shall be separated from AI interpretation and generation. Administrator-approved equivalencies are the baseline, and substitution logic shall obey established business rules. Maintain a shared, versioned job requisition repository and candidate-specific evaluations.

An LLM provider abstraction should be introduced where practical, without assuming providers are interchangeable without adaptation and testing. OpenAI remains the initial provider; Anthropic and AWS Bedrock are optional future alternatives.

Structured data shall be stored in PostgreSQL and private document files in S3. A standalone vector database is not required; pgvector shall be evaluated only if semantic retrieval requirements justify it. Background jobs shall have persistent status, retries, idempotency and duplicate prevention.

Backend authorization, candidate data isolation, private storage, secure credentials, encryption, auditability, external-content trust boundaries and privacy-conscious agent tracing are required. Conventional software testing and AI agent evaluation shall be supported. Candidates remain responsible for application decisions.

### 10.2 Incremental infrastructure

AWS infrastructure shall be introduced incrementally based on operational requirements. Initial development shall use the existing EC2 instance and minimize additional AWS services. Detailed hosting, queue, scheduling, network, monitoring, secrets, CI/CD, retention and disaster-recovery choices remain open and are deferred to later phases.

### 10.3 Review outcome

Section 10 is reviewed and accepted. DEC-060–071 record the accepted stack and architecture. Detailed implementation choices remain open in the ODR. Section 11 — Development Roadmap is next. Phase 1 remains in progress.

## 11. Development roadmap — Reviewed and accepted

### 11.1 Development methodology

The seven-phase development methodology established in DEC-012 remains authoritative:

1. Business Requirements and Conceptual Design
2. Detailed Functional Design
3. Technical Architecture
4. Implementation
5. Testing and Validation
6. Pilot Deployment
7. Continuous Improvement

Phase 1 remains in progress. The lifecycle phases are distinct from the nine functional implementation milestones below.

### 11.2 Functional implementation milestones

| Milestone | Scope | Completion criteria |
|---|---|---|
| 1 — Application Foundation | Backend, frontend, database/migrations, Cognito authentication and authorization, candidate self-registration, administrator account management, isolation, usage metering foundation, Docker, logging, error handling and automated testing | Foundations operate end-to-end under accepted security, usage-traceability and test policies; requirements and tests are traceable |
| 2 — Candidate Profile Management | Master profile, employment history, technologies, skills, industry/domain experience, education, certifications, clearances, restrictions/preferences, independent experience dimensions and resume upload/management | Candidate profile and resume workflows are complete, isolated and covered by tests |
| 3 — Administrative Configuration | Technology/skill catalogs, directional equivalencies, qualification/substitution rules, configuration history/auditability, reevaluation, usage/pricing configuration and administrator updates without source changes | Authorized administrators can configure and audit approved values; usage, pricing and rule changes are enforceable and traceable |
| 4 — Job Requisition Ingestion | Shared repository, manual entry, uploads, supported URLs, deduplication, versioning, Job Analysis Agent, structured outputs, attribution/history and reuse | Requisitions are captured, versioned, attributed and objectively reusable across candidates |
| 5 — Candidate Qualification and Barrier Analysis | Mandatory eligibility, relevance, competitiveness, approved directional equivalencies, responsibilities, barriers, career improvement and evidence-backed recommendations | Candidate-specific assessments are accurate, independent, evidenced and reevaluable |
| 6 — Resume and Cover Letter Intelligence | Existing-resume tailoring, master-profile generation, candidate comparison/selection, hybrid letters, clarification questions, editing, approval, versioning, export and fabrication prevention | Generated documents are factual, candidate-approved, traceable and covered by tests |
| 7 — Candidate Dashboard and Application Tracking | Action-first dashboard, configurable sorting, integrated analyses, preparation/submission/interview/offer/employment tracking, outside-CareerIntel employment and candidate usage reporting | Candidate actions, pipeline state, outcomes and usage records are usable and isolated |
| 8 — Automated Job Discovery | Administrator-configured sources, approved APIs, permitted web ingestion, email recommendations, scheduling, deduplication, freshness, background processing and automatic relevant evaluation | Discovery operates only through authorized sources and preserves shared-repository reuse |
| 9 — Pilot Readiness | End-to-end integration, functional testing, AI evaluation, authorization/isolation validation, equivalency/barrier/factual/deduplication/failure validation and cost/performance measurement | Approved acceptance criteria are met; unresolved quantitative thresholds remain explicitly tracked |

Each milestone requires defined deliverables, completion criteria, test coverage and traceability to requirements.

### 11.3 Minimum viable product

The MVP includes candidate and administrator authentication; master candidate profiles and resume management; administrator-managed equivalencies; a shared job requisition repository; manual and limited automated ingestion; candidate qualification and competitiveness analysis; employment barrier analysis; career improvement recommendations; resume and cover-letter generation; the candidate dashboard; application/employment acceptance tracking; per-user, per-agent and per-operation token usage tracking; shared and candidate-specific cost attribution; historical usage records; candidate and administrator usage reporting; and billing-data export.

Deferred MVP features include large-scale automated job crawling, advanced employer research, automated application submission, automated invoice generation, subscription management, payment processing, commercial billing-platform integration, mobile applications and large-scale production infrastructure. Deferral does not exclude a future roadmap.

### 11.4 Incremental pilot strategy

CareerIntel shall be designed for multiple candidates from the beginning. Live participation shall be introduced incrementally:

- Stage 1: one candidate for real-world workflow validation.
- Stage 2: approximately 3–5 candidates to evaluate diverse qualifications and shared requisition processing.
- Stage 3: approximately 10–25 candidates to evaluate operational performance and scalability.

Stage 2 and Stage 3 counts are proposed planning targets, not binding commitments. Multi-user authorization and candidate data isolation must be tested before any live pilot, including Stage 1. Progression requires demonstrated quality, security, usefulness and operational readiness.

### 11.5 Review outcome

Section 11 is reviewed and accepted. DEC-072–079 establish milestone, security, configuration, intelligence-first, traceability, MVP and pilot principles. Development schedules, detailed tasks, staffing, participant selection, exact pilot duration/counts, discovery sources, budget, quantitative thresholds and production-release criteria remain open.

## 12. Success metrics — Reviewed and accepted

### 12.1 Primary business success metric

The primary business success metric is the qualified application-to-interview conversion rate:

**Qualified applications resulting in interviews / qualified applications submitted × 100**

CareerIntel shall prioritize meaningful employment interviews rather than application volume. Conversion across all submitted applications shall also be measured to prevent selective or misleading reporting. Substantive interviews shall be defined separately from automated acknowledgments and unsolicited recruiter communications.

Qualification reference definitions, follow-up periods, pending outcomes and denominator rules remain open.

### 12.2 Independent measurement categories

Measure the following categories independently:

- Employment outcomes.
- Job recommendation accuracy.
- Employment barrier accuracy.
- Resume and cover letter quality.
- Candidate productivity.
- Operational performance and costs.

Career improvement effectiveness shall also be evaluated independently of current candidate qualifications. Strong performance in one category shall not compensate for critical failures in another category.

### 12.3 Employment outcomes

Measure qualified application-to-interview conversion, overall application-to-interview conversion, interview-to-offer conversion, offer acceptance rate, time to first interview, time to accepted employment, applications per interview and applications per offer.

Distinguish opportunities discovered by CareerIntel, opportunities discovered externally but assisted by CareerIntel, and opportunities pursued independently. Independently obtained employment shall not be attributed to CareerIntel.

### 12.4 Job recommendation accuracy

Measure true-positive, false-positive, true-negative and false-negative recommendations, plus recommendation precision and recall. Independently evaluate mandatory and preferred requirement classification, technology identification accuracy, technology substitution classification, responsibility-level assessment and opportunities requiring further investigation against independently reviewed reference classifications.

Do not automatically classify uncertain requirements as satisfied or unsatisfied.

The following targets are **PROVISIONAL** pending calibration during detailed functional design:

- Recommendation precision: >= 90%.
- Suitable opportunity recall: >= 85%.
- Mandatory requirement extraction accuracy: >= 95%.
- Preferred requirement classification: >= 90%.
- Technology identification accuracy: >= 95%.
- Responsibility-level assessment accuracy: >= 90%.
- Technology substitution classification: >= 95%.

### 12.5 Employment barrier accuracy

Evaluate mandatory employment barriers independently of technical relevance and competitiveness. Include active and expired clearances, mandatory certifications, experience requirements, technology substitution restrictions and other accepted barriers. Measure both missed mandatory disqualifiers and incorrect exclusions.

The following targets are **PROVISIONAL**:

- Mandatory barrier detection recall: >= 98%.
- Mandatory barrier classification precision: >= 98%.

Mandatory release gates require no observed critical mandatory disqualifier misses in the approved acceptance suite and no representation of uncertain requirements as confirmed facts.

### 12.6 Qualification and equivalency accuracy

Independently evaluate total experience, recency, proficiency, responsibility level, technology and professional skill equivalencies, industry and business-domain equivalencies, education and certification requirements, and evidence hierarchy and substitution rules.

Distinguish correctness of deterministic calculations from validity of underlying equivalency values. Deterministic business rules must pass all approved applicable acceptance tests. AI qualification interpretation agreement of >= 90% remains a **PROVISIONAL** target.

### 12.7 Resume and cover letter quality

Factual integrity is a mandatory release criterion. CareerIntel shall not invent qualifications, employment history, skills, accomplishments or materially misleading claims. Material factual claims shall be traceable to the master candidate profile or candidate-confirmed evidence.

Independently evaluate factual accuracy, relevance and representation of documented qualifications. The following targets are **PROVISIONAL**:

- Representation of applicable documented qualifications: >= 95%.
- Candidate acceptance of generated or tailored documents: >= 80%.

Candidate acceptance alone does not establish factual accuracy.

### 12.8 Candidate productivity

Measure time spent reviewing opportunities, time investigating unsuitable opportunities, manual and assisted application preparation time, resume and cover-letter editing effort, productive applications per hour, candidate clarification requests and time saved through CareerIntel assistance.

Establish measurable baselines before adopting quantitative productivity targets.

### 12.9 Career improvement effectiveness

Measure skill-gap identification accuracy, recommendation actionability, recurring qualification gaps, completion of improvement activities, documented qualification improvements and expanded opportunity eligibility.

Preserve the accepted evidence hierarchy. Training, education and certifications shall not automatically be treated as paid workplace experience.

### 12.10 Operational performance and costs

Measure cost per objective job-requisition analysis, cost per candidate-specific evaluation, cost per resume and cover-letter generation, cost per active candidate per month, shared-analysis reuse rate, duplicate-analysis rate, background-job completion rate, median and 95th-percentile processing latency, failure and retry rates and LLM token consumption.

Also measure tokens consumed per candidate, tokens consumed per agent and operation, input, output and cached token consumption, shared-platform token consumption, candidate-specific token consumption, cost per candidate, cost per model and provider, actual versus estimated provider cost, usage-attribution accuracy, duplicate usage-recording rate, reconciliation discrepancies and billing-export completeness.

Separate shared-analysis costs from candidate-specific processing costs. Cost, latency, reliability and availability targets remain open pending implementation benchmarks.

### 12.11 AI evaluation dataset

Maintain independently reviewed reference assessments. Separate development and calibration datasets from held-out acceptance test cases.

The proposed initial 200-case planning distribution is **PROVISIONAL**:

- 50 direct qualification matches.
- 50 mandatory barrier cases.
- 40 technology and skill equivalency cases.
- 30 experience and responsibility mismatch cases.
- 20 ambiguous requirement cases.
- 10 adversarial cases.

Refine categories, coverage and sample sizes during detailed evaluation design. Each evaluation case should contain the original requisition, candidate profile, relevant source evidence, applicable equivalency relationships, expected mandatory qualification outcomes, expected recommendation, expected employment barriers and an evidence-backed explanation.

Provide separate acceptance suites for document generation, security, deterministic business rules and other applicable functionality.

### 12.12 Mandatory quality gates

The following are accepted mandatory release principles:

- No observed critical mandatory eligibility failures.
- Full compliance with approved deterministic business-rule acceptance tests.
- No observed fabricated material candidate claims.
- No observed unauthorized candidate data access.
- No critical adversarial test failures.
- No unresolved critical security defects.

A passing aggregate evaluation score shall not override a failed mandatory release gate. These gates apply to the approved acceptance suites. Passing tests shall not be represented as proof that production failures are impossible.

Definitions of critical failures, test coverage and release-verification procedures remain open.

The following overall validation targets are **PROVISIONAL**:

- Overall AI evaluation pass rate: >= 90%.
- Clear and unambiguous cases: >= 95%.
- Complex and ambiguous cases: >= 85%.

### 12.13 Business outcome improvement

Establish historical candidate job-search baselines where credible information is available and compare historical with CareerIntel-assisted results. Account for differences in job types, qualifications, labor-market conditions, discovery sources, pending applications and incomplete records. Report absolute counts as well as percentages.

Do not claim causal improvement based solely on before-and-after comparisons. A 50% relative improvement in qualified application-to-interview conversion remains a **PROVISIONAL** business outcome objective, not a pre-pilot release gate.

## 13. Project establishment — Reviewed and accepted

### 13.1 Project charter

- Project name: Career Intelligence.
- Project identifier: CareerIntel.
- Project owner: Steven Linzer.
- Project type: agentic AI web application.
- Primary objective: improve qualified application-to-interview conversion.
- Secondary objectives: employment barrier identification and career improvement.
- Application roles: Administrator and Candidate.
- Architecture: modular monolith with asynchronous background processing.
- Development environment: AWS EC2 Ubuntu.
- Repository: stevenmlinzer/CareerIntel.
- Working directory: /home/ubuntu/CareerIntel.
- AWS region: us-east-1.
- Deployment strategy: controlled incremental pilot.

CareerIntel remains independent from Claims Decision and maintains its own requirements, architecture, code and documentation.

### 13.2 Project governance

The project owner retains final authority over material business, architectural, scope and release decisions. ChatGPT provides requirements, architecture and functional-design assistance. Codex provides repository editing, implementation, testing and technical-validation assistance.

AI development assistants shall not independently alter accepted architectural decisions. Project governance roles are distinct from the application-level Administrator and Candidate roles.

### 13.3 Authoritative documentation

The CareerIntel GitHub repository shall be the authoritative source of approved project documentation and application code. The existing Markdown documentation shall remain authoritative:

- README.md
- docs/Project_Proposal.md
- docs/Business_Requirements.md
- docs/Architectural_Decisions.md
- docs/Open_Decisions.md
- docs/Development_Plan.md
- docs/Change_Log.md

Additional documentation directories shall be introduced only when required by subsequent development phases.

### 13.4 Decision management

Supported decision statuses are Proposed, Accepted, Open, Rejected, Deferred and Superseded. Existing register terminology remains authoritative where appropriate. A decision's approval status is distinct from its implementation and testing status.

Material changes to accepted decisions require project-owner approval, preservation of the original decision, a documented rationale for the subsequent decision, updates to affected requirements and design documents, and reevaluation of applicable software and tests.

### 13.5 Change control

Material changes shall follow this process:

1. Identify the proposed change.
2. Evaluate business and technical impact.
3. Obtain project-owner approval.
4. Update requirements and decision registers.
5. Update affected designs, code and tests.
6. Validate and record the changes in Git.

Routine implementation details that do not alter accepted requirements or architecture need not require a separate architectural decision.

### 13.6 Baseline management

The v0.12 documentation baseline is the proposed final Phase 1 documentation baseline. Documentation versions are distinct from application release versions, and all historical documentation versions shall be preserved.

Following successful audit and project-owner approval, the annotated Git tag `docs-v0.12` is recommended. The tag shall not be created or pushed by this documentation update.

### 13.7 Review outcome

All 13 original proposal sections have been reviewed. Section 13 is accepted. DEC-091–100 establish project governance and documentation-baseline controls. Conceptual review is complete; documentation audit and formal project-owner closure approval remain pending. Phase 1 shall not be formally closed until the approved closure process is completed.
