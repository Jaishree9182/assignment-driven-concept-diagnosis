# Architecture and Data — Assignment-Driven Concept Diagnosis (ACD)

## 1. User Journey

### Main Student Journey (MVP)

**Student wants to understand why they cannot solve an assignment.**

Student registers and logs in  
→ Creates an academic profile  
→ Selects a subject and topic (manually seeded and verified)  
→ Enters a typed assignment question (text or typed code; no file uploads in MVP)  
→ Submits a typed attempt or chooses the no-attempt option  
→ Receives assignment and attempt analysis (concepts, prerequisites, first incorrect/missing step, knowledge gap vs. careless/execution error)  
→ Answers targeted diagnostic questions when evidence is insufficient  
→ Receives an evidence-based knowledge-gap diagnosis (with confidence/uncertainty and taught vs. not understood status)  
→ Reviews personalised explanations and practice activities  
→ Completes essential learning checkpoints  
→ Retries the original assignment  
→ Solves an unfamiliar question  
→ Views updated basic learning progress.

### Additional MVP Student Journey

**Student challenges a diagnosis**

Student views diagnosis  
→ Identifies an incorrect or irrelevant diagnosis  
→ Provides additional information  
→ System re-evaluates the available evidence  
→ Updated diagnosis is displayed.

### Future Extensions (Post-MVP Journeys)

- **Student delayed revision:** Scheduled retention checks and revision recommendations after core MVP validation.
- **Content reviewer workflow:** Reviewer accounts to approve, reject or correct AI-generated and seeded learning material.
- **Platform administrator workflow:** Admin dashboards for multi-role user management, academic categories, monitoring and report handling.

---

## 2. Request Path

### A. Student Registration and Login

1. **Client:** Student opens the registration or login screen and enters the required credentials. The interface displays loading, validation and error states.
2. **API:** The client sends the registration or login request. The API validates the input and checks account information.
3. **Storage:** A new account is created if registration is valid. During login, the stored account is checked without exposing password data.
4. **Response:** On success, the student is authenticated and redirected to the dashboard. Invalid credentials or duplicate registration produce an appropriate error.

### B. Academic Profile Creation

1. **Client:** Student enters course, semester, subjects and available syllabus information.
2. **API:** The API validates the submitted academic details and confirms the student's identity.
3. **Storage:** The academic profile is saved and associated with the student's account.
4. **Response:** The updated profile is returned. Invalid or incomplete information produces field-level errors.

### C. Assignment Submission (Typed Only — MVP)

1. **Client:** Student selects a supported subject/topic and enters a typed assignment question (text or typed code). The interface displays validation and submission status.
2. **API:** The API checks the student's identity, permissions and question content. No file upload, OCR or automated code execution happens in MVP.
3. **Storage:** The assignment record is created and associated with the student and selected subject/topic.
4. **Response:** The student receives a submission confirmation and assignment status. Failed submissions can be corrected and retried.

### D. Assignment and Attempt Analysis

1. **Client:** Student opens an assignment, enters their reasoning, solution steps or typed code (or selects the no-attempt option) and submits it.
2. **API:** The API verifies ownership, treats all student-submitted text as untrusted academic content (prompt-injection protection), and requests analysis from the AI processing layer.
3. **Storage:** The attempt is stored and linked to its assignment. Analysis results—identified concepts, prerequisites, first incorrect/missing step where possible, and whether the issue looks like a conceptual gap or a careless/execution error—are saved when processing succeeds.
4. **Response:** The student receives the analysis result with supporting evidence. If processing fails, the attempt remains available for retry.

### E. Diagnostic Question Flow

1. **Client:** Student receives targeted questions and submits responses.
2. **API:** The API validates each response and sends the relevant assignment, attempt and previous diagnostic information for evaluation.
3. **Storage:** Diagnostic questions, student responses and supporting evidence are saved against the diagnostic session.
4. **Response:** The next appropriate question is displayed, or the diagnostic process is completed and a report is generated. Insufficient evidence results in clarification rather than a forced diagnosis.

### F. Personalised Learning

1. **Client:** Student opens the diagnosis report and recommended learning path.
2. **API:** The API retrieves the diagnosis, relevant prerequisites and available learning material.
3. **Storage:** Learning-path information and completed activities are stored against the student and diagnostic session.
4. **Response:** The student receives recommended explanations and practice activities. Unavailable resources are clearly identified.

### G. Reassessment and Progress Tracking

1. **Client:** Student retries the original assignment and attempts an unfamiliar question.
2. **API:** The API validates both submissions and evaluates the results against the relevant concepts.
3. **Storage:** Assessment attempts, outcomes and updated learning progress are saved.
4. **Response:** The student receives assessment feedback and an updated progress report. Failed requests must not incorrectly mark an assessment as completed.

### H. Student Content Reporting & Future Extensions

- **MVP:** Students can submit basic reports on incorrect or misleading content and request deletion/management of their own data.
- **Post-MVP:** Full reviewer approval workflows (approve/reject/request correction with review history), administrator dashboards, file upload/OCR processing, delayed retention checks and isolated code execution.

---

## 3. Data Model

The following **10 core entities** represent a lean, proposed MVP data model focused only on the student-only journey. Exact fields and database types will be finalised after choosing the database.

### MVP Core Entities

| Entity | Primary Key | Foreign Keys | Why It Is Needed in MVP |
|---|---|---|---|
| User | user_id | None | Student authentication (unique email, securely hashed password). |
| StudentProfile | profile_id | user_id | Stores course, semester, subjects and basic syllabus info for taught vs. not understood checks. |
| Subject / Topic | topic_id | None | Organises the small, developer-seeded subject and topic list. |
| Concept | concept_id | topic_id | Represents concepts and stores simple prerequisite links (manually seeded/verified). |
| Assignment | assignment_id | user_id, topic_id | Stores the student's typed assignment question (text or typed code). |
| StudentAttempt | attempt_id | assignment_id, user_id | Stores the student's reasoning, steps, typed code or no-attempt marker. |
| Diagnosis | diagnosis_id | assignment_id, attempt_id, user_id | Stores identified gaps, evidence, confidence/uncertainty, taught vs. not understood status and challenge notes. |
| DiagnosticQA | qa_id | diagnosis_id, concept_id | Stores targeted diagnostic questions and student responses together for one session. |
| LearningResource | resource_id | concept_id | Stores manually verified explanations and practice items for weak concepts. |
| AssessmentResult | result_id | assignment_id, diagnosis_id, user_id | Stores original-retry and unfamiliar-question outcomes plus basic concept progress updates. |

### Future Extension Entities (Post-MVP)

| Entity | Purpose |
|---|---|
| ConceptPrerequisite (dedicated join table) | Supports complex multi-subject prerequisite graphs once content expands. |
| AssignmentConcept (dedicated join table) | Normalises many-to-many assignment-to-concept tagging. |
| LearningPath / LearningActivity / ActivityCompletion | Supports rich, customisable multi-step learning paths and granular completion tracking. |
| ProgressRecord (time-series) | Tracks long-term retention, delayed retention checks (`F40`) and revision recommendations (`F15`). |
| ContentReport | Structured moderation queue for reported content (basic reporting can start simple in MVP). |
| ReviewHistory | Supports multi-reviewer content approval workflows (`F17–F22`). |

---

## 4. Data Relationships

### User and Academic Profile
- One user can have one student profile.
- One student can create multiple assignments.
- Each assignment belongs to one student.

### Subject and Concepts
- One subject can contain multiple topics.
- One topic can contain multiple concepts.
- One concept can have multiple prerequisite concepts.
- One concept can also be a prerequisite for multiple other concepts.

### Assignment and Diagnosis
- One assignment can have multiple student attempts.
- Each attempt belongs to one assignment.
- An attempt can be analysed through a diagnosis.
- One diagnosis can contain multiple diagnostic questions.
- Each diagnostic question can receive a student response.

### Diagnosis and Learning
- One diagnosis can generate a learning path.
- One learning path can contain multiple learning activities.
- Each activity can be linked to a relevant concept and learning resource.
- Student activity completion is stored separately so progress can be tracked.

### Assessment and Progress
- One student can complete multiple assessments.
- Each assessment can have an assessment result.
- Assessment results contribute evidence to the student's concept progress.
- A concept can have multiple progress records over time.

### Content Review
- One reviewer can review multiple learning resources.
- One resource can have multiple review-history entries.
- Content reports can be linked to resources that students identify as incorrect or irrelevant.

---

## 5. Data Consistency and Simultaneous Updates

The platform must maintain consistency between related records, especially during diagnosis, learning and assessment.

### A. Assignment and Attempt
- An attempt must not be stored without a valid assignment.
- An attempt must belong to the student who owns the assignment.
- If an assignment submission fails, no incomplete assignment should be presented as successfully submitted.

### B. Diagnosis and Diagnostic Responses
- Diagnostic responses must belong to the correct student and diagnosis.
- A diagnosis should not be marked complete before the required diagnostic process is finished.
- If AI analysis fails, the original attempt must remain available for processing again.

### C. Learning Path and Completion
- Learning activities must belong to a valid learning path.
- Essential learning checkpoints must be distinguished from optional activities.
- A learning path should not be marked complete until its required checkpoints are completed.

### D. Assessment and Progress
- Assessment results and corresponding progress updates must remain consistent.
- If an assessment is submitted more than once, duplicate results must not be created accidentally.
- Failed assessment requests must not update mastery records as successful.

### E. Content Review
- A resource's approval status and review-history entry should be saved together.
- If a review operation fails, the previously approved content should remain unchanged.

### F. Simultaneous Updates
- If a student submits multiple attempts or assessment requests, each submission should be stored independently.
- If multiple reviewers update the same resource, the platform should prevent one update from silently overwriting another.
- Related database changes should use transactions where appropriate so partial updates do not leave inconsistent records.

---

## 6. Architecture Principles

1. Separate the frontend, backend, database and AI processing responsibilities.
2. Keep authentication and permission checks on the backend.
3. Do not allow the frontend to directly modify protected database records.
4. Store assignment attempts and diagnosis history so learning progress can be evaluated over time.
5. Treat AI outputs as untrusted until validated.
6. Keep AI processing separate from core business logic where practical.
7. Handle long-running AI requests with clear pending, success and failure states.
8. Validate all student inputs and uploaded files.
9. Use secure storage and access controls for student academic information.
10. Build the initial architecture around the core assignment-to-diagnosis-to-learning workflow.

---

## 7. Current Architecture Status

| Area | Status |
|---|---|
| Main student journey | Defined |
| Additional user journeys | Defined |
| Request flow | Proposed |
| Core data entities | Proposed |
| Data relationships | Proposed |
| Consistency rules | Defined at planning level |
| API framework and endpoints | Not finalised |
| Database technology | Not finalised |
| AI processing implementation | Not finalised |
| Deployment architecture | Not finalised |

**Note:** This document describes the planned architecture, not an already implemented system. The detailed API routes, database schema and deployment design will be finalised after technology selection.

