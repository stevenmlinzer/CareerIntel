# Business Requirements Register (BRR)

**Version 0.1 — 2026-12-30**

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

## Equivalency factors (EF)

| ID | Factor | Requirement | Status |
|---|---|---|---|
| EF-001 | Learning curve | Consider relative transition difficulty from source to target. | A |
| EF-002 | Breadth of functionality | Consider extent source capabilities encompass target capabilities. | A |
| EF-003 | Shared concepts | Consider common paradigms, principles and methodologies. | A |
| EF-004 | Specialized skills | Consider technology-specific skills not readily transferable. | A |
| EF-005 | Ecosystems | Consider differences in libraries, frameworks, tools, runtime and deployment. | A |

Apply factors independently for each direction and to administrator- and agent-defined equivalencies, with documented rationale (DEC-011). Weighting and scoring not approved.

## Requirements not yet assigned IDs

The original user requirements for web job discovery, requisition ingestion, relevance analysis, candidate-facing profile entry, recommendations, tailored résumé assistance and targeted cover-letter authoring are accepted project scope. Sections 4 and 6–13 contain proposed detailed functions; formal IDs and acceptance criteria will be allocated during section-by-section review rather than invented now.

## Validation notes

Test cases must cover no/expired clearance, mandatory vs preferred clearance, absent facts vs confirmed gaps, each TR classification, unequal directional values, unknown equivalency, independent responsibility matching, alternative technologies explicitly accepted by employers, and factual document generation. These are proposed acceptance-test themes only. Exact inputs, expected outputs, thresholds and test data are deferred. See ODR.
