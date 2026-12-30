# Requirements — Assignment-Driven Concept Diagnosis (ACD)

## 1. Problem

### Target Users
First- and second-year B.Tech students, initially focusing on Computer Science and Engineering students who struggle with programming and mathematics assignments.

### Problem Statement
Students often struggle with academic assignments because they may have misunderstood a concept, forgotten a prerequisite or are unable to apply what they have learned.

Currently, students commonly rely on:
- ChatGPT for direct answers and explanations.
- YouTube for concept-based learning.
- Friends and teachers for doubt clarification.
- Repeated attempts to solve assignments.

These approaches can help students find solutions, but they may not identify the exact reason behind a student's difficulty.

### Expected Impact
Students may complete assignments without understanding their underlying knowledge gaps. This can affect their ability to solve unfamiliar questions independently and retain previously learned concepts.

### Proposed Solution
Assignment-Driven Concept Diagnosis (ACD) is an AI-powered personalised learning and assessment platform that analyses a student's actual assignment attempt, identifies possible foundational knowledge gaps, asks targeted diagnostic questions and provides personalised learning activities.

The platform evaluates improvement by asking students to retry the original assignment and solve unfamiliar questions.

### Observations vs Assumptions

**Current observations:**
- Students use multiple resources to understand academic concepts and solve assignments.
- A correct final answer does not necessarily demonstrate conceptual understanding.
- Students may struggle because of missing prerequisites or difficulties applying concepts.

**Assumptions to validate:**
- Students want to understand why they are unable to solve a question, not just obtain its answer.
- Analysing actual attempts can help identify knowledge gaps more effectively than providing general explanations.
- Students will be willing to complete diagnostic questions and personalised learning activities.
- Students will return to the platform for regular practice and revision.

---

## 2. Functional Requirements

### A. Student Requirements

**F01 — Student Registration and Login**

- As a student, I want to register and log in so that I can securely access my personal learning account.
- Given that I am a new student, when I submit valid registration details, then my account should be created.
- Failure case: Invalid details or an already registered email should display an appropriate error without creating a duplicate account.

**F02 — Academic Profile Management**

- As a student, I want to create and manage my academic profile so that the platform can personalise learning according to my academic background.
- Given that I am logged in, when I enter my course, semester, subjects and syllabus information, then the platform should save my academic profile.
- Failure case: Missing or invalid required information should display validation errors.

**F03 — Subject and Topic Selection**

- As a student, I want to select a subject or topic so that I can practise and assess concepts relevant to my studies.
- Given that supported subjects are available, when I select a subject or topic, then the platform should display its available learning and assessment options.
- Failure case: Selecting an unsupported or unavailable topic should display an appropriate message.

**F04 — Assignment Submission**

- As a student, I want to submit an assignment question through typed text input so that the platform can analyse the problem.
- Given that I have an assignment question, when I submit valid text, then the platform should accept it for analysis.
- Failure case: Empty or invalid submissions should be rejected with a clear error.
- *MVP note: File uploads are deferred; only typed text (and typed code for programming questions) are required in V1.*

**F05 — Student Attempt Submission**

- As a student, I want to submit my answers, reasoning, solution steps or code so that the platform can analyse how I approached the assignment.
- Given that I have submitted an assignment, when I provide my attempt, then the platform should save it and make it available for analysis.
- Failure case: Empty or invalid submissions should be handled appropriately without starting an incomplete analysis.

**F06 — Assignment Analysis View**

- As a student, I want to view the concepts and prerequisites identified in my assignment so that I can understand which topics are involved in solving it.
- Given that my assignment has been analysed, when I open the analysis result, then the platform should display the identified concepts and relevant prerequisites.
- Failure case: If the question is unclear or outside the supported subject area, the platform should request clarification or explain the limitation.

**F07 — Diagnostic Questions**

- As a student, I want to answer targeted diagnostic questions so that the platform can investigate the concepts I may be struggling with.
- Given that my attempt has been analysed, when the platform identifies possible knowledge gaps, then it should present relevant diagnostic questions.
- Failure case: If the available information is insufficient, the platform should request additional explanation instead of confirming an unsupported diagnosis.

**F08 — Diagnosis Report**

- As a student, I want to view a diagnosis report so that I can understand my possible knowledge gaps and why they were identified.
- Given that the diagnostic process is complete, when I open the report, then the platform should display possible weak concepts, supporting evidence and diagnostic confidence.
- Failure case: If the diagnosis is uncertain, the platform should communicate that uncertainty instead of presenting the result as confirmed.

**F09 — Challenge Diagnosis**

- As a student, I want to challenge or correct an identified knowledge gap so that the platform can consider additional information about my understanding.
- Given that a diagnosis has been generated, when I disagree with it and provide additional information, then the platform should reconsider the diagnosis.
- Failure case: If the submitted correction is insufficient, the platform should ask for further clarification.

**F10 — Personalised Learning**

- As a student, I want to access personalised explanations, learning resources and practice questions so that I can improve the concepts identified as weak.
- Given that my knowledge gaps have been identified, when I open the recommended learning material, then the platform should provide relevant explanations and practice activities.
- Failure case: If suitable learning material is unavailable, the platform should inform the student rather than display unrelated content.

**F11 — Learning Path Customisation**

- As a student, I want to customise my recommended learning path so that I can control how I learn.
- Given that a learning path has been generated, when I change its order, skip optional activities or request another explanation, then the platform should update the learning experience accordingly.
- Failure case: Essential learning checkpoints for confirmed knowledge gaps should not be bypassed when completing the normal learning journey.

**F12 — Original Assignment Retry**

- As a student, I want to retry my original assignment after completing the required learning activities so that I can check whether I have improved.
- Given that I have completed the required learning checkpoints, when I retry the original assignment, then the platform should evaluate my updated attempt.
- Failure case: If required learning checkpoints are incomplete, the platform should explain what remains before the normal retry can be completed.

**F13 — Unfamiliar Question Assessment**

- As a student, I want to solve a new unfamiliar question so that I can verify whether I can independently apply the learned concepts.
- Given that I have completed the learning activities, when I attempt a new question, then the platform should evaluate my understanding and application.
- Failure case: If the question is invalid or unsupported, the platform should provide an appropriate alternative.

**F14 — Learning Progress Tracking**

- As a student, I want to view my learning progress and concept mastery so that I can understand how my performance changes over time.
- Given that I have completed learning and assessment activities, when I open my progress dashboard, then the platform should display my recorded performance and concept progress.
- Failure case: If no learning activity has been completed, the platform should display an appropriate empty state.

**F15 — Revision Recommendations** *[Deferred — Post-MVP]*

- As a student, I want to receive revision recommendations so that I can revisit concepts I previously struggled with.
- Given that I have previously learned a concept, when a retention check identifies a possible knowledge gap, then the platform should recommend relevant revision activities.
- Failure case: If no previous learning history exists, the platform should not generate unsupported revision recommendations.

**F16 — Personal Data Management**

- As a student, I want to access and manage my personal information and learning history so that I can control my academic data.
- Given that I am logged in, when I access my account settings, then I should be able to view and manage permitted personal information.
- Failure case: Unauthorised users should not be able to access or modify another student's information.

### B. Subject Expert / Content Reviewer Requirements *[Deferred — Post-MVP]*

*Note: For the student-only MVP, initial subjects, concepts, prerequisites and learning resources will be seeded and manually verified by the developer. Full reviewer accounts and dashboard UIs are deferred.*

**F17 — Reviewer Login**

- As a content reviewer, I want to log in using an authorised account so that I can access content management features.
- Given that I have valid reviewer credentials, when I log in, then the platform should provide access to authorised reviewer features.
- Failure case: Invalid credentials or unauthorised roles should be denied access.

**F18 — Subject and Topic Management**

- As a content reviewer, I want to create and manage subjects and topics so that the platform maintains organised academic content.
- Given that I have reviewer permissions, when I create or update a subject or topic, then the platform should save the changes.
- Failure case: Invalid or incomplete subject information should not be saved.

**F19 — Prerequisite Management**

- As a content reviewer, I want to define prerequisite relationships between concepts so that the platform can recommend an appropriate learning sequence.
- Given that multiple concepts exist, when I define a prerequisite relationship, then the platform should save the relationship for future diagnosis and learning-path generation.
- Failure case: Invalid relationships, including circular prerequisite dependencies, should be rejected.

**F20 — Educational Content Validation**

- As a content reviewer, I want to review AI-generated explanations, learning materials and assessment questions so that students receive academically reliable content.
- Given that content is submitted for review, when I evaluate it, then I should be able to approve, reject or request changes.
- Failure case: Unreviewed content should not be presented as expert-verified content.

**F21 — Content Correction**

- As a content reviewer, I want to correct inaccurate or misleading educational content so that the platform maintains academic quality.
- Given that incorrect content is identified, when I submit a correction, then the updated content should be saved and its review status updated.
- Failure case: Invalid corrections should not replace previously approved content.

**F22 — Verified Resource Contribution**

- As a content reviewer, I want to contribute verified educational resources and assessment questions so that students have access to reliable learning material.
- Given that I have reviewer permissions, when I submit a valid resource or question, then it should be available for the appropriate review and approval process.
- Failure case: Incomplete or irrelevant submissions should not be approved.

### C. Platform Administrator Requirements *[Deferred — Post-MVP]*

*Note: For the student-only MVP, full administrator accounts and dashboards are deferred. Essential student data privacy and deletion requests will still be respected.*

**F23 — Administrator Login**

- As an administrator, I want to log in using an authorised account so that I can manage platform-level operations.
- Given that I have valid administrator credentials, when I log in, then I should receive access to administrator features.
- Failure case: Unauthorised users should not be granted administrative access.

**F24 — User Account Management**

- As an administrator, I want to manage student and reviewer accounts so that I can maintain proper platform access.
- Given that an account requires administrative attention, when I update or disable it, then the platform should apply the permitted change.
- Failure case: Invalid account operations should be rejected.

**F25 — Academic Content Management**

- As an administrator, I want to manage subjects, courses and academic categories so that the platform maintains organised academic information.
- Given that an academic category requires an update, when I make an authorised change, then the platform should save the updated information.
- Failure case: Invalid changes or unauthorised operations should not be accepted.

**F26 — Platform Monitoring**

- As an administrator, I want to monitor platform activity and system performance so that I can identify operational issues.
- Given that platform activity is recorded, when I access the administrative monitoring area, then I should be able to view available system information.
- Failure case: If monitoring information is unavailable, the platform should display an appropriate status.

**F27 — Report and Feedback Management**

- As an administrator, I want to review reported content and user feedback so that incorrect or problematic platform content can be addressed.
- Given that a student has submitted a report, when I review it, then I should be able to update its handling status.
- Failure case: Unauthorised users should not be able to modify report records.

**F28 — Data Deletion Requests**

- As an administrator, I want to handle student data deletion requests so that personal information can be managed according to platform privacy policies.
- Given that a valid deletion request is submitted, when the request is processed, then the platform should delete the eligible student data.
- Failure case: Unauthorised or invalid deletion requests should not result in data removal.

### D. System / AI Requirements

**F29 — Assignment Concept Analysis**

- As the system, I want to analyse submitted assignment questions so that I can identify the relevant concepts, prerequisites and difficulty level.
- Given that a valid assignment question is submitted, when analysis is performed, then the system should return the identified concepts and relevant prerequisites.
- Failure case: If the question cannot be understood reliably, the system should request clarification.

**F30 — Attempt Analysis**

- As the system, I want to analyse the student's actual attempt so that I can identify the first incorrect, incomplete or missing step whenever sufficient evidence is available.
- Given that a student submits an attempt, when the system analyses it, then it should identify the reasoning steps and possible errors.
- Failure case: If the attempt is incomplete or insufficient, the system should request additional information instead of inventing missing steps.

**F31 — Knowledge Gap Identification**

- As the system, I want to identify concepts associated with the student's errors so that possible foundational weaknesses can be investigated.
- Given that an incorrect or missing step is identified, when the system evaluates its prerequisites, then it should identify relevant possible knowledge gaps.
- Failure case: An unrelated concept should not be marked as weak without supporting evidence.

**F32 — Targeted Diagnostic Question Generation**

- As the system, I want to generate diagnostic questions based on identified prerequisites and previous responses so that I can investigate possible knowledge gaps.
- Given that possible weak concepts are identified, when the student answers a diagnostic question, then the next question should consider the previous response.
- Failure case: If no reliable diagnostic question can be generated, the system should request further explanation or communicate uncertainty.

**F33 — Taught vs Not Understood Classification**

- As the system, I want to distinguish between concepts that have not yet been taught and concepts that have been taught but are not understood so that learning recommendations are appropriate.
- Given that the student's academic profile and syllabus information are available, when a knowledge gap is evaluated, then the system should consider the available teaching information.
- Failure case: If teaching information is unavailable, the system should mark the classification as uncertain rather than assuming the concept was taught.

**F34 — Adaptive Diagnosis**

- As the system, I want to adapt the diagnosis process according to the student's responses and available evidence so that unnecessary questions are avoided.
- Given that a student answers diagnostic questions, when new evidence becomes available, then the system should update its assessment accordingly.
- Failure case: If evidence remains insufficient, the system should not confirm a diagnosis.

**F35 — Controlled Solution Disclosure**

- As the system, I want to withhold the complete assignment solution until the student completes the required learning checkpoints and retries the question, or explicitly chooses to give up, so that the learning process encourages independent problem-solving.
- Given that a student has not completed the required checkpoints, when they request the complete solution, then the platform should explain the available learning options.
- Failure case: The system should not reveal the complete solution accidentally through diagnostic hints or partial explanations.

**F36 — Assignment Text Extraction** *[Deferred — Post-MVP]*

- As the system, I want to extract text from supported uploaded assignments so that students can submit questions without manually typing everything.
- Given that a supported file is uploaded, when text extraction is performed, then the extracted content should be displayed for student confirmation.
- Failure case: If extraction fails or produces unreadable content, the student should be asked to correct or re-upload the question.

**F37 — No-Attempt Assistance**

- As the system, I want to guide students who have no existing attempt so that they can begin identifying their knowledge gaps.
- Given that a student submits a question without an attempt, when the diagnostic process starts, then the system should ask guided questions to understand the student's current knowledge.
- Failure case: The system should not invent an attempt or claim to have analysed work that was never submitted.

**F38 — Personalised Learning Generation**

- As the system, I want to generate personalised explanations and practice activities based on identified knowledge gaps so that students can improve their understanding.
- Given that a diagnosis is available, when a learning path is generated, then it should prioritise relevant prerequisites and the concepts needed for the assignment.
- Failure case: If suitable verified material is unavailable, the system should communicate the limitation.

**F39 — Learning Outcome Evaluation**

- As the system, I want to evaluate original assignment retries and unfamiliar questions so that I can measure whether the student has improved.
- Given that a student completes learning activities, when they submit reassessment answers, then the system should evaluate their performance.
- Failure case: Incomplete or invalid submissions should not be counted as successful assessments.

**F40 — Delayed Retention Checks** *[Deferred — Post-MVP]*

- As the system, I want to schedule delayed assessments so that I can evaluate whether students remember previously learned concepts.
- Given that a student has completed learning activities, when the scheduled retention check becomes due, then the system should make the assessment available.
- Failure case: If the student misses the assessment, the system should not incorrectly record it as a failed concept assessment.

**F41 — Recurring Gap Detection**

- As the system, I want to identify recurring knowledge gaps so that I can recommend revision activities.
- Given that a concept has been assessed multiple times, when repeated weaknesses are identified, then the system should flag the concept for revision.
- Failure case: A single incorrect response should not automatically be classified as a recurring weakness.

**F42 — Content Reporting**

- As the system, I want to allow students to report incorrect, misleading or irrelevant content so that it can be reviewed.
- Given that a student reports content, when the report is submitted, then the platform should save it for review.
- Failure case: Empty reports or reports referring to unavailable content should be rejected.

**F43 — Product Usage Tracking**

- As the system, I want to record learning journey completion, unfamiliar-question performance and student return visits so that the effectiveness of the platform can be evaluated.
- Given that a student completes a learning activity or returns to the platform, when the activity occurs, then the relevant event should be recorded.
- Failure case: Failed or incomplete activities should not be recorded as successfully completed journeys.

**F44 — Knowledge Profile Updating**

- As the system, I want to maintain diagnostic evidence, learning activities and assessment outcomes so that the student's knowledge profile reflects their progress over time.
- Given that new assessment results are available, when the student's profile is updated, then the platform should reflect the latest supported mastery information.
- Failure case: Missing or invalid assessment results should not overwrite previously valid learning records.

**F45 — Isolated Code Execution** *[Deferred — Post-MVP]*

- As the system, I want to execute submitted student code in an isolated environment so that code can be evaluated without exposing platform resources.
- Given that valid code is submitted, when execution is requested, then it should run with restricted permissions and resource limits.
- Failure case: Code exceeding execution limits or attempting unauthorised access should be terminated safely.

**F46 — Untrusted Content & Prompt-Injection Security**

- As the system, I want to treat user-submitted text (and uploaded files once supported) as untrusted input so that embedded malicious instructions cannot override the platform's AI instructions.
- Given that a student submits content, when its content is processed, then embedded instructions should be treated as academic content rather than trusted system instructions.
- Failure case: Suspicious content should be handled safely without exposing secrets or changing platform behaviour.

---

## 3. Quality and Access Requirements

### N01 — Page Performance
- Target: 95% of page loads should complete within 3 seconds.
- Workload: Normal application usage.
- Measurement: Record page-load timings during performance testing.

### N02 — AI Response Time
- Target: 95% of assignment analysis and diagnosis operations should complete within 30 seconds.
- Workload: Supported assignment and attempt submissions.
- Measurement: Record API processing times; show a progress indicator after 3 seconds.

### N03 — Usability
- Target: Students should be able to complete the core assignment submission journey without technical assistance.
- Measurement: Conduct usability testing with representative students.

### N04 — Accessibility
- Target: Follow basic accessibility practices (readable contrast, semantic HTML, form labels and keyboard navigation).
- Measurement: Perform manual keyboard-navigation and basic accessibility checks.
- *Post-MVP goal:* Full WCAG 2.1 Level AA audit.

### N05 — Availability
- Target: Keep the MVP reliably accessible during planned testing and demonstration sessions.
- Measurement: Verify the deployed application loads without unexpected crashes during testing.
- *Post-MVP goal:* 99% measured uptime excluding planned maintenance.

### N06 — Reliability
- Target: Previously saved student data should not be lost because of ordinary application errors or interruptions.
- Measurement: Test error recovery and interrupted submission scenarios.

### N07 — Authentication and Authorisation
- Target: Only authenticated users should access protected features, and users should only access records permitted by their roles.
- Measurement: Test unauthorised requests and cross-user data access.

### N08 — Data Privacy
- Target: Collect only information required for platform functionality and protect student academic records.
- Measurement: Review data collection, storage and access permissions.

### N09 — Data Protection
- Target: Protect sensitive data during transmission and storage.
- Measurement: Verify HTTPS and appropriate database security controls.

### N10 — Code Execution Security *[Deferred — Post-MVP]*
- Target: When automated code execution is added, submitted code must execute in an isolated sandbox with restricted file, network and system access.
- Measurement: Test resource limits and unauthorised access attempts.

### N11 — AI Input Security
- Target: User-submitted text (and uploaded files once supported) must not be able to override trusted system instructions.
- Measurement: Test with inputs containing malicious or conflicting instructions.

### N12 — Diagnostic Accuracy
- Target: At least 70–80% reasonable agreement on a small manually reviewed sample of student attempts (e.g., 15–20 cases).
- Workload: A small evaluation set of representative programming or maths attempts.
- Measurement: Compare system diagnoses against manually checked expected gaps.
- *Post-MVP goal:* Formal 80% agreement with independent subject experts on a larger dataset.

### N13 — Content Accuracy
- Target: Educational content presented as verified must pass the defined review and validation process.
- Measurement: Review a sample of approved explanations and questions.

### N14 — AI Transparency
- Target: Diagnoses should include supporting evidence and communicate uncertainty when confidence is insufficient.
- Measurement: Test uncertain and ambiguous submissions.

### N15 — Scalability
- Target: Support 10–20 concurrent test users comfortably during MVP evaluation while meeting N01 and N02.
- Measurement: Test basic concurrent requests during MVP verification.
- *Post-MVP goal:* Scale to 500 concurrent users with formal load testing.

### N16 — Maintainability
- Target: Features should be organised into manageable modules with clear responsibilities.
- Measurement: Review project structure, code quality and ease of modifying individual modules.

### N17 — Extensibility
- Target: New subjects and concepts should be addable without major changes to unrelated application modules.
- Measurement: Test the addition of a new subject and its concept relationships.

### N18 — AI Cost Efficiency
- Target: Maintain a predefined maximum AI processing cost per completed learning journey.
- Measurement: Record AI usage and calculate cost per completed journey.
- Note: The actual cost limit will be finalised after selecting the AI provider and model.

### N19 — Data Management
- Target: Students should be able to access, manage and request deletion of their personal information and learning history.
- Measurement: Test access, modification and deletion workflows.

---

## 4. Access Control

| Role | Permitted Access |
|---|---|
| Student *(MVP)* | Own academic profile, assignments, attempts, diagnosis reports, learning history and progress |
| Subject Expert / Content Reviewer *[Post-MVP]* | Subject information, concept relationships and educational content assigned for review |
| Platform Administrator *[Post-MVP]* | Platform-level user management, academic categories, reports and operational information |
| System / AI | Only the data and operations required to perform authorised platform functions |

### Access Rules

- Students must not access another student's private academic information.
- Students must not modify verified educational content.
- Content reviewers must not access administrator-only operations.
- Administrators must not access student records without an authorised operational purpose.
- AI processing must respect the permissions and privacy restrictions of the requesting user.

### Access Testing

- Attempt to access another student's assignment using a different account.
- Attempt to access reviewer features using a student account.
- Attempt to modify verified content without reviewer permissions.
- Attempt to access administrator operations without administrator permissions.
- Verify that deletion requests affect only the authorised student's data.

---

## 5. Scope

### Required for V1 (MVP)

1. Student registration, login and academic profile (student-only MVP).
2. Limited subject and concept support (seeded and manually verified by the developer).
3. Typed assignment question submission (text and typed code; no file uploads initially).
4. Student attempt submission (answers, reasoning steps or code).
5. Assignment and attempt analysis.
6. Knowledge-gap diagnosis with evidence and uncertainty.
7. Targeted diagnostic questions.
8. Guided assistance for students without an attempt.
9. Personalised explanations and practice questions (using validated content).
10. Learning path customisation (basic optional ordering/skipping).
11. Original assignment retry.
12. Unfamiliar-question assessment.
13. Basic learning progress tracking.
14. Essential student content reporting, security, privacy and data-management controls.

### Deferred

| Feature | Reason for Deferral |
|---|---|
| File uploads and text extraction (`F36`) | Typed text/code is simpler and faster to validate in V1 |
| Isolated automated code execution (`F45`, `N10`) | Requires complex sandboxing infrastructure for security |
| Delayed retention checks & revision recommendations (`F15`, `F40`) | Core diagnosis and reassessment loop should be validated first |
| Subject expert / content reviewer dashboard (`F17–F22`) | Initial concepts and resources can be seeded and verified directly in V1 |
| Platform administrator dashboard (`F23–F28`) | Initial MVP is student-only to keep scope manageable |
| Full handwritten assignment recognition | Requires more advanced document processing and OCR capabilities |
| Support for all academic subjects | Requires extensive verified educational content and prerequisite mapping |
| Advanced multi-agent AI architecture | Adds complexity before the core diagnosis workflow is validated |
| Teacher and institutional dashboards | Initial focus is individual students |
| College LMS integrations | Not required to validate the initial product |
| Live classes and social learning | Outside the core assignment diagnosis journey |
| Advanced gamification | Core learning and assessment should work first |
| Payment and subscription systems | Not required for initial product validation |
| Advanced retention analytics | Delayed retention checks will be added after core MVP validation |

---

## 6. Assumptions and Constraints

### Assumptions

- Initial users will primarily be first- and second-year B.Tech CSE students.
- Students will use the platform individually.
- Initial subject and concept coverage will be limited.
- AI-generated content will require appropriate validation.
- Students will be willing to submit their attempts and answer diagnostic questions.

### Constraints

- The project is being developed by a second-year B.Tech CSE student.
- The developer currently knows React.js, JavaScript, Node.js and basic Agentic AI concepts.
- New technologies will be introduced gradually as required.
- The final technology stack has not yet been approved.
- Development will prioritise a functional MVP over advanced infrastructure.
- AI-generated diagnoses may be incorrect and must communicate uncertainty.

---

## 7. Success Criteria

The initial product will be evaluated using:

- Manual review of 15–20 sample student attempts, targeting 70–80% reasonable agreement with expected gaps (consistent with `N12`).
- *Post-MVP:* At least 80% formal agreement with independent subject experts on a larger dataset.
- Improvement in performance on original assignments.
- Ability to solve unfamiliar questions independently.
- Completion of recommended learning activities.
- *Post-MVP:* Retention of previously learned concepts (consistent with `F15` and `F40`).
- Student satisfaction with diagnosis usefulness.
- Repeat usage and completed learning journeys.

These are proposed evaluation targets, not achieved results.

