# Technology Choices — Assignment-Driven Concept Diagnosis (ACD)

## Technology Choices

| Layer | Requirement | Options | Choice | Trade-off |
|---|---|---|---|---|
| Frontend | Build a responsive student interface for assignment submission, diagnosis reports, learning paths and progress tracking. | React.js vs Next.js | React.js (proposed) | Familiar to the developer and suitable for interactive interfaces. Routing and other features may require additional libraries. |
| Backend | Handle authentication, assignment processing, business logic, APIs and AI integration. | Node.js with Express.js vs Python with FastAPI | To be finalised | Node.js builds on existing JavaScript knowledge. FastAPI may be convenient for Python-based AI workflows. |
| Database | Store the lean 10-entity MVP model (student accounts, profiles, seeded concepts/resources, typed assignments, attempts, diagnoses, diagnostic Q&A and assessment results). | PostgreSQL vs MongoDB | To be finalised | PostgreSQL supports structured relationships and transactions cleanly. MongoDB offers flexible document storage but requires careful relationship management. |
| Authentication | Secure student accounts for the student-only MVP (reviewer/admin roles are post-MVP). | Session-based authentication vs JWT-based authentication | To be finalised | Sessions simplify server-side session management. JWT supports stateless API authentication but requires careful token handling. |
| AI Integration | Analyse typed assignment attempts, identify possible knowledge gaps and generate targeted diagnostic questions (with prompt-injection protection for untrusted text). | Hosted LLM API vs locally hosted open-source model | To be finalised | Hosted APIs reduce infrastructure requirements but may introduce usage costs and external data-processing considerations. Local models offer more control but require suitable hardware and maintenance. |
| AI Output Validation | Ensure AI-generated diagnoses and learning content follow the expected structure and are checked before use. | Structured output validation, rule-based checks and manual sample review | To be finalised (structured validation proposed) | Improves consistency but cannot guarantee that every AI-generated diagnosis is academically correct. |
| File Processing *[Post-MVP]* | Accept supported assignment files and extract text for student confirmation. | PDF/DOCX text extraction with OCR where required | Deferred (typed text/code only in MVP) | Avoids format, extraction and OCR complexity during V1. |
| Code Evaluation *[Post-MVP]* | Execute and evaluate programming attempts automatically in a safe sandbox. | Restricted test-based evaluation vs isolated code execution sandbox | Deferred (typed code analysis only in MVP) | A sandbox adds implementation and infrastructure complexity but is required before executing untrusted student code. |
| Additional Tools | Manage source code, collaboration, testing and project documentation. | Git and GitHub; manual testing vs automated testing | Git and GitHub, with testing introduced incrementally | Supports version control and collaboration. Automated testing requires additional setup and learning. |
| Deployment | Make the application accessible for student testing. | Frontend/backend cloud hosting options | To be finalised | Hosting choice depends on the final stack, database, AI provider and budget. |

---

## Evidence

Technology choices should be supported by documentation, small experiments and project requirements rather than assumptions.

| Area | Evidence / Experiment | Result | Status |
|---|---|---|---|
| React.js | Review React documentation and build a small component-based interface. | Evaluate whether it supports the required student dashboard and forms. | Proposed; experiment pending |
| Backend framework | Build a small API endpoint using the shortlisted backend frameworks. | Compare ease of API creation, validation and AI integration. | Untested |
| Database | Create a sample data model for students, assignments, attempts and concepts. | Evaluate relationships, querying and data consistency. | Untested |
| Authentication | Test registration, login and role-based access in a small prototype. | Verify that users can access only permitted features. | Untested |
| AI provider | Test a sample assignment attempt and request structured diagnostic output. | Evaluate accuracy, response time, output consistency and cost. | Untested |
| File processing | Test text extraction from representative assignment documents. | Evaluate extraction quality and handling of unreadable files. | Untested |
| Code execution | Research isolated execution environments and security requirements. | Identify a safe approach before accepting executable student code. | Untested |
| Deployment | Deploy a basic application after the stack is finalised. | Evaluate reliability, configuration and hosting cost. | Untested |

### Reference Sources

The following official documentation can be used while evaluating the technologies:

- React: https://react.dev/
- Next.js: https://nextjs.org/docs
- Node.js: https://nodejs.org/docs/latest/api/
- Express.js: https://expressjs.com/
- FastAPI: https://fastapi.tiangolo.com/
- PostgreSQL: https://www.postgresql.org/docs/
- MongoDB: https://www.mongodb.com/docs/
- Git: https://git-scm.com/doc
- OWASP: https://owasp.org/

These sources provide technical documentation; they do not by themselves prove that a particular choice is best for ACD.

---

## Reconsideration Criteria

A technology choice should be reconsidered when:

1. It cannot support an important functional requirement.
2. It introduces unnecessary complexity for the MVP.
3. It creates performance or scalability problems during testing.
4. Its hosting or usage cost exceeds the available budget.
5. A better alternative provides clear benefits without adding disproportionate complexity.
6. Security or privacy requirements cannot be satisfied.

## Related Decision Records

Refer to [docs/decisions.md](decisions.md):

- D12 — Limited MVP Subject Coverage.
- D13 — Incremental Development.
- D14 — Keep Technical Stack Decisions Separate.
- D15 — Revised Student-Only MVP Scope.

Any final technology selection or significant change should be recorded as a new decision entry in [docs/decisions.md](decisions.md).

---

## Current Status

- Frontend: React.js proposed (not finalised).
- Backend: Not finalised.
- Database: Not finalised.
- Authentication: Not finalised.
- AI model/provider: Not finalised.
- AI output validation: Structured validation proposed (not finalised).
- File processing / OCR: Deferred to post-MVP (typed text/code only in MVP).
- Isolated code execution: Deferred to post-MVP.
- Deployment: Not finalised.

**Note:** Proposed choices are not final implementation decisions. They must be evaluated before development begins.