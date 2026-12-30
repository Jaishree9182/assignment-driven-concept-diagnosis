# Roadmap — Assignment-Driven Concept Diagnosis (ACD)

## 1. Foundation

- [x] Finalise the target users and initial problem statement.
- [ ] Review and finalise functional and non-functional requirements.
- [ ] Confirm the MVP scope and deferred features.
- [ ] Finalise the initial subject and supported concepts.
- [ ] Review the proposed data model and entity relationships.
- [ ] Evaluate frontend, backend, database and AI technology options.
- [ ] Finalise the technology stack and record decisions.
- [ ] Review the architecture and engineering practices.
- [x] Create initial drafts of all ten Markdown documentation files.
- [ ] Finalise and commit all documentation files to GitHub.
- [ ] Verify the documentation commit and repository structure.

## 2. First Release (MVP)

### Goal

Build a working platform where a student can submit an assignment attempt, receive an evidence-based diagnosis of possible knowledge gaps, learn the missing concepts and verify improvement through reassessment.

### Phase 1 — Project Setup and Student Authentication

**Requirements:** F01, F02

- [ ] Set up the frontend and backend projects.
- [ ] Configure the database connection.
- [ ] Implement student registration and login.
- [ ] Implement basic authentication and student-only access protection.
- [ ] Create the academic profile page.
- [ ] Test registration, login and protected routes.

**Demonstration:** A student can register, log in and save their academic profile securely.

### Phase 2 — Subject Seeding and Assignment Submission

**Requirements:** F03, F04, F05

- [ ] Add the first supported subject and limited concept set (manually seeded and verified by the developer).
- [ ] Create the subject, topic and concept structure.
- [ ] Allow students to select a subject and topic.
- [ ] Implement typed assignment question submission (text and typed code; no file uploads in MVP).
- [ ] Implement student attempt submission.
- [ ] Store assignments and attempts in the database.
- [ ] Add basic input validation and error handling.

**Demonstration:** A student can select a supported topic, submit a typed assignment and save their attempt.

### Phase 3 — AI Assignment and Attempt Analysis

**Requirements:** F06, F29, F30, F31, F33, F37, F46

- [ ] Integrate the selected AI model.
- [ ] Analyse submitted assignment questions.
- [ ] Identify relevant concepts and prerequisites.
- [ ] Analyse the student's reasoning and attempt.
- [ ] Identify the first incorrect or missing step where possible.
- [ ] Identify possible knowledge gaps.
- [ ] Distinguish between concepts not yet taught and concepts not understood when sufficient information exists.
- [ ] Support students who submit an assignment without an attempt.
- [ ] Add prompt-injection protection for typed student input (treat submissions as untrusted academic content).
- [ ] Display analysis results with supporting evidence.

**Demonstration:** A student submits an attempt and receives an analysis showing relevant concepts, possible errors and potential foundational gaps.

### Phase 4 — Diagnostic Questions and Diagnosis Report

**Requirements:** F07, F08, F09, F32, F34, F44

- [ ] Generate targeted diagnostic questions.
- [ ] Collect and evaluate student responses.
- [ ] Adapt follow-up questions according to previous responses.
- [ ] Generate a diagnosis report.
- [ ] Display possible weak concepts and supporting evidence.
- [ ] Communicate uncertainty when evidence is insufficient.
- [ ] Allow students to challenge a diagnosis.
- [ ] Maintain diagnostic history and update the student's knowledge profile.

**Demonstration:** A student answers diagnostic questions and receives a report explaining possible knowledge gaps and why they were identified.

### Phase 5 — Personalised Learning

**Requirements:** F10, F11, F35, F38

- [ ] Seed and manually verify prerequisite relationships and initial learning resources.
- [ ] Generate personalised learning recommendations.
- [ ] Display explanations and practice activities.
- [ ] Create a recommended learning path.
- [ ] Allow students to customise optional learning activities.
- [ ] Track completion of essential learning checkpoints.
- [ ] Implement controlled complete-solution disclosure.

**Demonstration:** A student receives a learning path based on diagnosed gaps and completes the required learning activities.

### Phase 6 — Reassessment and Progress Tracking

**Requirements:** F12, F13, F14, F39, F41, F43

- [ ] Allow students to retry the original assignment.
- [ ] Generate an unfamiliar assessment question.
- [ ] Evaluate reassessment results.
- [ ] Update concept-level progress.
- [ ] Display a basic student progress dashboard.
- [ ] Record completed learning activities and return visits.
- [ ] Flag recurring knowledge gaps across multiple assessments.

**Demonstration:** A student completes the learning journey, retries the original assignment, solves a new question and views updated progress.

### Phase 7 — Security, Data Management, Content Reporting and Testing

**Requirements:** F16, F42, N01, N02, N03, N04, N05, N06, N07, N08, N09, N11, N12, N13, N14, N15, N16, N17, N18, N19

- [ ] Allow students to report incorrect or irrelevant content.
- [ ] Implement personal data management and deletion workflows for students.
- [ ] Verify student-only access restrictions and data privacy.
- [ ] Verify prompt-injection handling on untrusted student text input.
- [ ] Test assignment, diagnosis and assessment workflows.
- [ ] Test AI failure and retry behaviour.
- [ ] Review performance, basic accessibility, reliability and security (MVP targets).
- [ ] Manually review 15–20 sample diagnoses for accuracy and uncertainty communication.
- [ ] Deploy the MVP for initial student testing.

**Demonstration:** The student-only MVP works securely, handles common failures and is available for initial student evaluation.

### First Release Completion Criteria

The MVP is ready for initial release when:

- A student can register and complete an academic profile.
- A student can submit an assignment and an actual attempt.
- The platform can analyse the attempt and identify possible knowledge gaps.
- The student can answer targeted diagnostic questions.
- The platform generates an evidence-based diagnosis.
- The student receives personalised learning recommendations.
- The student can complete essential learning activities.
- The student can retry the original assignment and solve an unfamiliar question.
- Learning progress is recorded and displayed.
- Core security, validation and error-handling checks pass.

---

## 3. Later Versions

| Feature | User Benefit | Evidence Needed to Prioritise |
|---|---|---|
| File uploads and text extraction (`F36`) *[Post-MVP]* | Allows students to upload PDF/DOCX assignments instead of typing. | Frequent student requests and reliable extraction quality. |
| Delayed retention checks & revision recommendations (`F15`, `F40`) *[Post-MVP]* | Helps students retain previously learned concepts over time. | Validated core diagnosis and reassessment loop. |
| Subject expert / content reviewer dashboard (`F17–F22`) *[Post-MVP]* | Enables dedicated reviewers to manage and approve learning content. | Growing subject/content library beyond manual developer seeding. |
| Platform administrator dashboard (`F23–F28`) *[Post-MVP]* | Supports multi-role user, content and report management. | Active multi-user adoption requiring dedicated admin tools. |
| Isolated code execution environment (`F45`, `N10`) *[Post-MVP]* | Allows programming assignments to be executed and evaluated safely. | Demand for automated code execution and a verified sandbox design. |
| More academic subjects | Allows students from different branches and semesters to use the platform. | Positive feedback and successful diagnosis results in the initial subject. |
| Advanced handwritten assignment recognition | Allows students to upload handwritten solutions directly. | Frequent requests for handwritten submission and reliable OCR results. |
| Teacher dashboard | Allows teachers to understand common student knowledge gaps. | Interest from teachers and demand for classroom-level insights. |
| College LMS integration | Allows students to access assignments through existing academic platforms. | Institutional interest and integration requirements. |
| Advanced retention analytics | Provides a deeper understanding of long-term concept mastery. | Sufficient student usage and meaningful retention data. |
| More advanced adaptive learning | Improves the learning sequence using historical student performance. | Evidence that current recommendations are not sufficiently effective. |
| Advanced AI diagnosis | Improves diagnosis of complex reasoning errors and multiple prerequisite gaps. | Evaluation data showing limitations in the initial diagnosis approach. |
| Advanced code execution environment | Allows more programming assignments to be evaluated automatically. | Demand for code-based assessment and a verified secure execution approach. |
| Mobile application | Makes learning more accessible on mobile devices. | Significant mobile usage and student demand. |
| Gamification and learning streaks | Encourages regular practice and revision. | Evidence that students need additional motivation to return. |
| Subscription and payment system | Supports a sustainable revenue model. | Validated demand and a clear operating-cost model. |

### Reconsideration Triggers

- **More subjects:** Reconsider when the initial subject has reliable concept mapping and diagnosis accuracy.
- **Teacher dashboard:** Reconsider when teachers express a clear need for classroom-level knowledge-gap analysis.
- **Handwritten recognition:** Reconsider when manual text entry becomes a significant barrier for students.
- **Advanced AI architecture:** Reconsider when the initial AI workflow cannot meet accuracy, response-time or cost requirements.
- **Gamification:** Reconsider only if usage evidence shows that student engagement needs improvement.
- **Payments:** Reconsider after validating regular student usage and the value of the platform.

---

## 4. Current Project Status

| Area | Status |
|---|---|
| Project idea and direction | Defined |
| Target audience | Defined |
| Functional requirements | Documented |
| Decision log | Documented |
| Technology stack | Under evaluation |
| Architecture and data model | Proposed |
| Engineering practices | Documented |
| Roadmap | Defined |
| Application development | Not started |
| First release | Not started |

**Note:** The roadmap is a proposed development sequence. Exact implementation order may change after technology selection, MVP validation and development estimates.