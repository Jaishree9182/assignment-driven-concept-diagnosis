# Decision Log — Assignment-Driven Concept Diagnosis (ACD)

Copy this section for each significant decision. Keep previous entries when a decision changes.

## D01 — Assignment-First Learning Approach
- **Date and owner:** 30 December 2026, Project Developer
- **Status:** Accepted
- **Context:** Students often receive direct answers from learning platforms without understanding why they struggled with an assignment.
- **Alternatives:** 
  - Direct AI question-answering platform.
  - General personalised learning platform.
  - Assignment-driven diagnosis and learning platform.
- **Choice and reason:** Use assignment questions and actual student attempts as the starting point. This makes the learning process focused on real academic difficulties.
- **Consequences:** Creates a differentiated learning experience, but requires reliable assignment and attempt analysis.
- **Revisit when:** Student testing shows that assignment-based learning is not sufficiently useful or engaging.

## D02 — Initial Target Audience
- **Date and owner:** 30 December 2026, Project Developer
- **Status:** Accepted
- **Context:** Supporting students from every academic background and semester would make the initial project too broad.
- **Alternatives:**
  - School students.
  - All college students.
  - First- and second-year B.Tech students, initially focusing on CSE.
- **Choice and reason:** Focus on first- and second-year B.Tech CSE students because their programming and mathematics topics provide a manageable starting point.
- **Consequences:** Makes initial content and testing more focused, but limits the initial audience.
- **Revisit when:** The MVP has been tested successfully and additional academic audiences are required.

## D03 — Individual Student Platform
- **Date and owner:** 30 December 2026, Project Developer
- **Status:** Accepted
- **Context:** College-wide deployment would require institutional approval, integrations and additional user roles.
- **Alternatives:**
  - College-integrated platform.
  - Teacher-managed classroom platform.
  - Individual student platform.
- **Choice and reason:** Start with individual students so the product can be developed and tested independently.
- **Consequences:** Simplifies the initial product and avoids institutional dependencies, but limits teacher and college involvement.
- **Revisit when:** There is demand for classroom or institutional adoption.

## D04 — Evidence-Based Knowledge Gap Diagnosis
- **Date and owner:** 30 December 2026, Project Developer
- **Status:** Accepted
- **Context:** An incorrect answer does not always indicate a conceptual weakness. It may result from a calculation error, misunderstanding or incomplete attempt.
- **Alternatives:**
  - Diagnose using only the final answer.
  - Diagnose using the complete attempt.
  - Analyse the attempt and ask targeted follow-up questions.
- **Choice and reason:** Analyse the student's reasoning and use targeted diagnostic questions before confirming possible knowledge gaps.
- **Consequences:** Produces more meaningful diagnoses, but increases analysis complexity and processing time.
- **Revisit when:** Testing reveals that the diagnosis process is too slow or fails to identify useful knowledge gaps.

## D05 — Identify the First Incorrect or Missing Step
- **Date and owner:** 30 December 2026, Project Developer
- **Status:** Accepted
- **Context:** Students need to understand where their reasoning first becomes incorrect, rather than only seeing that their final answer is wrong.
- **Alternatives:**
  - Evaluate only the final answer.
  - Highlight every incorrect step.
  - Identify the first incorrect, incomplete or missing step whenever possible.
- **Choice and reason:** Prioritise identifying the first point where the student's reasoning breaks down.
- **Consequences:** Helps connect errors to foundational concepts, but requires structured attempt analysis.
- **Revisit when:** The supported question types make first-error identification unreliable or impractical.

## D06 — Diagnosis Confidence and Uncertainty
- **Date and owner:** 30 December 2026, Project Developer
- **Status:** Accepted
- **Context:** AI-generated diagnoses can be uncertain when attempts or student responses provide insufficient evidence.
- **Alternatives:**
  - Always show one definite diagnosis.
  - Show possible knowledge gaps with supporting evidence and uncertainty.
  - Avoid diagnosis and only provide general explanations.
- **Choice and reason:** Show possible gaps with evidence and communicate uncertainty when the available information is insufficient.
- **Consequences:** Improves transparency and reduces unsupported claims, but requires additional validation and clear result presentation.
- **Revisit when:** Evaluation shows that confidence information is confusing or does not match actual diagnostic reliability.

## D07 — Student-Controlled Diagnosis
- **Date and owner:** 30 December 2026, Project Developer
- **Status:** Accepted
- **Context:** The system may not know whether a student has already studied a concept or whether its diagnosis accurately reflects their understanding.
- **Alternatives:**
  - Fully automated diagnosis without student input.
  - Allow students to challenge diagnoses and provide additional information.
- **Choice and reason:** Allow students to challenge diagnoses, clarify their learning history and provide additional attempts.
- **Consequences:** Makes the platform more flexible and student-centred, but requires additional interaction and diagnosis updates.
- **Revisit when:** Student testing shows that these controls are unnecessary or difficult to use.

## D08 — Distinguish Not Taught from Not Understood
- **Date and owner:** 30 December 2026, Project Developer
- **Status:** Accepted
- **Context:** A student may struggle with a concept because they have never been taught it, rather than because they failed to understand it.
- **Alternatives:**
  - Treat every knowledge gap as a misunderstanding.
  - Consider the student's academic profile and available learning history.
- **Choice and reason:** Distinguish between concepts not yet taught and concepts taught but not understood, while allowing an uncertain classification when evidence is missing.
- **Consequences:** Enables more appropriate learning recommendations, but depends on reliable syllabus and learning-history information.
- **Revisit when:** Initial testing shows that the classification cannot be made reliably with available information.

## D09 — Personalised Learning Path
- **Date and owner:** 30 December 2026, Project Developer
- **Status:** Accepted
- **Context:** Giving students a list of unrelated resources may not address the prerequisites behind their knowledge gaps.
- **Alternatives:**
  - Provide general learning resources.
  - Recommend a fixed learning sequence.
  - Generate a prioritised learning path based on identified gaps and prerequisites.
- **Choice and reason:** Generate a personalised learning path that prioritises relevant foundational concepts while allowing students to customise optional activities.
- **Consequences:** Makes learning more relevant, but requires concept relationships and suitable learning content.
- **Revisit when:** User feedback or assessment results show that the recommended learning sequence is ineffective.

## D10 — Verify Learning Through Two Assessments
- **Date and owner:** 30 December 2026, Project Developer
- **Status:** Accepted
- **Context:** Correctly retrying the original question may not prove that the student can apply the concept independently.
- **Alternatives:**
  - Evaluate only the original assignment retry.
  - Evaluate only a new question.
  - Evaluate both the original assignment and an unfamiliar question.
- **Choice and reason:** Use the original assignment retry to check improvement and an unfamiliar question to check independent application.
- **Consequences:** Provides stronger evidence of learning, but requires additional assessment questions and student effort.
- **Revisit when:** Student testing indicates that the assessment process is too lengthy or does not measure improvement effectively.

## D11 — Controlled Solution Disclosure
- **Date and owner:** 30 December 2026, Project Developer
- **Status:** Accepted
- **Context:** Showing complete solutions immediately may encourage answer copying instead of conceptual learning.
- **Alternatives:**
  - Reveal complete solutions immediately.
  - Provide hints and explanations before revealing the complete solution.
  - Require learning checkpoints and an assignment retry, while allowing students to explicitly give up.
- **Choice and reason:** Encourage students to complete essential learning checkpoints and retry the original question before revealing the complete solution. Provide a give-up option.
- **Consequences:** Encourages active learning, but may frustrate students if the process feels restrictive.
- **Revisit when:** User feedback shows that solution disclosure rules interfere with learning or usability.

## D12 — Limited MVP Subject Coverage
- **Date and owner:** 30 December 2026, Project Developer
- **Status:** Accepted
- **Context:** Supporting all academic subjects would require extensive concept mapping, learning content and validation.
- **Alternatives:**
  - Support all subjects immediately.
  - Start with one subject and a limited set of concepts.
  - Start with multiple subjects and broad concept coverage.
- **Choice and reason:** Begin with a limited subject and concept set, finalising the first subject before implementation.
- **Consequences:** Makes development and testing achievable, but limits initial platform coverage.
- **Revisit when:** The initial subject workflow is stable and validated.

## D13 — Incremental Development
- **Date and owner:** 30 December 2026, Project Developer
- **Status:** Accepted
- **Context:** The project is being developed by a second-year B.Tech CSE student with React.js, JavaScript, Node.js and basic Agentic AI knowledge.
- **Alternatives:**
  - Build the entire application in one implementation phase.
  - Use a complex architecture from the beginning.
  - Build and test small modules incrementally.
- **Choice and reason:** Develop one module at a time, learning new technologies when required and testing each module before moving forward.
- **Consequences:** Improves understanding and maintainability, but may increase initial development time.
- **Revisit when:** The project grows enough to require changes to the development workflow.

## D14 — Keep Technical Stack Decisions Separate
- **Date and owner:** 30 December 2026, Project Developer
- **Status:** Accepted
- **Context:** Selecting technologies without understanding their purpose may introduce unnecessary complexity.
- **Alternatives:**
  - Select all technologies immediately.
  - Use the most advanced available tools.
  - Evaluate technology choices separately based on project requirements and developer capability.
- **Choice and reason:** Finalise the frontend, backend, database, AI model and deployment choices in the dedicated technology stack document.
- **Consequences:** Keeps product requirements independent of implementation choices, but delays technology-specific architecture decisions.
- **Revisit when:** The technology stack evaluation is completed or project requirements change.

---

## D15 — Revised Student-Only MVP Scope
- **Date and owner:** 30 December 2026, Project Developer
- **Status:** Accepted
- **Context:** The initial planning scope included multi-role dashboards, file uploads, delayed retention checks and isolated code execution, which is too broad for a solo second-year student MVP.
- **Alternatives:**
  - Keep all planned roles and infrastructure inside V1.
  - Narrow V1 to a student-only, typed-input MVP with manually seeded content.
- **Choice and reason:** Keep the MVP student-only, accepting typed assignment questions and typed code submissions only, with initial concepts, prerequisites and learning resources manually prepared and verified by the developer. Defer file uploads/text extraction (`F36`), OCR, isolated code execution (`F45`, `N10`), delayed retention checks/revision recommendations (`F15`, `F40`), and reviewer/administrator dashboards (`F17–F28`) to post-MVP. Keep prompt-injection protection for typed input and immediate reassessment (original retry + unfamiliar question) in MVP.
- **Consequences:** Makes V1 realistic and testable while preserving ACD's core diagnosis-to-learning journey.
- **Revisit when:** The student-only MVP is working and validated with initial users.

---

## Open Decisions

### Required Before Implementation
The following decisions are not yet accepted and should be recorded as new entries once finalised:

- First supported academic subject and exact set of concepts to seed.
- Frontend and backend technology selection.
- Database selection.
- Authentication approach.
- AI model and provider (plus prompt/validation approach).
- AI processing cost limits.
- Deployment and hosting platform.

### Deferred to Post-MVP
These features are intentionally out of scope for V1 and will be designed later:

- File uploads, text extraction (`F36`) and handwritten OCR.
- Isolated automated code execution (`F45`, `N10`).
- Delayed retention checks and revision recommendations (`F15`, `F40`).
- Subject expert / content reviewer dashboard (`F17–F22`).
- Platform administrator dashboard (`F23–F28`).

