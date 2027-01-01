# CareerIntel — Career Intelligence

**Version:** 0.11 | **Baseline date:** 2027-01-01 | **Status:** Phase 1 — in progress

CareerIntel is an independent agentic job-search and application intelligence project. Its purpose is to increase meaningful interviews from qualified, targeted applications, rather than maximize applications or keyword matches. The first pilot is intended to support one candidate; a multi-candidate platform is a proposed future direction.

This is a documentation baseline, not an implemented application, and does not establish a connection to Claims Decision. No code, database, job crawling, or live candidate records are included.

## Documentation map

| File | Purpose |
|---|---|
| [Project_Proposal.md](docs/Project_Proposal.md) | All 13 original sections, with current revisions and status |
| [Business_Requirements.md](docs/Business_Requirements.md) | CP, JM, JD, TE, IE, EQ, EF, AUTH, EO, EB, RI, CL, CD, NFR and RD requirements and their approval status |
| [Architectural_Decisions.md](docs/Architectural_Decisions.md) | DEC-001 through DEC-090 |
| [Open_Decisions.md](docs/Open_Decisions.md) | Deferred questions, unresolved conflicts and resolution stages |
| [Development_Plan.md](docs/Development_Plan.md) | Seven accepted development phases and proposed functional delivery roadmap |
| [Change_Log.md](docs/Change_Log.md) | Conversation-derived history and baseline changes |

The empty src/ and tests/ directories reserve space for future implementation. Markdown is the editable source; the Word version is a consolidated snapshot of these files.

## Governance

Accepted means expressly agreed in the discussion, or a directly expressed user requirement. Proposed means suggested but not explicitly approved. Open means an unresolved decision. Illustrative examples are not specifications or validated metrics. A section-level acceptance does not automatically approve every subsequent detail. Where a decision is only partially accepted, its approved scope is stated explicitly.

Authentication, user management and mutually exclusive Administrator/Candidate role-based access control are cross-cutting requirements. Accepted authentication architecture uses AWS Cognito User Pools in us-east-1 under the stevenmlinzer AWS account; detailed implementation questions remain in the registers.

Continue reviewing the 13 sections individually; Sections 1–12 have been reviewed and accepted at their documented scope, with unresolved implementation details preserved in the ODR and Section 13 next. Section 12 establishes qualified application-to-interview conversion as the primary business success metric, independent measurement categories and mandatory release quality gates. DEC-080–090 are accepted. Numerical performance targets remain provisional pending detailed design, calibration and testing. The accepted roadmap uses nine functional milestones within the seven-phase methodology, with a bounded MVP and incremental pilot (DEC-072–079). Resolve applicable detailed functional decisions before writing component code. Update the registers and change log whenever a decision changes. Maintain CareerIntel identifiers and artifacts independently from any other project. The candidate controls whether to Go Forward; that choice does not automatically submit an application.

The accepted development environment is an EC2 instance, accessed from a Mac using VS Code Remote SSH. The GitHub repository is `stevenmlinzer/CareerIntel`; the verified project root is `/home/ubuntu/CareerIntel` (DEC-013).

**Source:** Current CareerIntel conversation; no external research, independent calibration, or implementation validation was performed for this baseline. Version 0.11 records acceptance of Section 12 and DEC-080–090; it does not provision AWS resources or implement the application.
