# Engineering Practices — Assignment-Driven Concept Diagnosis (ACD)

## 1. Engineering Practices

### Naming and Modules
- Use clear, consistent and descriptive names for files, variables, functions and components.
- Use PascalCase for React components and camelCase for variables and functions.
- Keep modules organised according to their responsibilities.
- Separate frontend components, backend APIs, database operations and AI processing logic.
- Avoid placing unrelated functionality inside a single file.

**Illustrative examples** *(assuming the proposed React.js / Node.js stack — not final technology choices)*:
- `AssignmentSubmission.jsx` — handles typed assignment question submission.
- `DiagnosisReport.jsx` — displays identified knowledge gaps and supporting evidence.
- `assignmentController.js` — handles assignment-related API operations.
- `diagnosisService.js` — manages diagnosis-related business logic.
- `aiAnalysisService.js` — handles communication with the AI model.
- `studentModel.js` — manages student-related database operations.

### Input Validation and Security
- Validate all user inputs on the server, even if frontend validation already exists.
- Check authentication and permissions before accessing or modifying protected records.
- Ensure students can access only their own assignments, attempts, diagnoses and progress (reviewer/admin roles are post-MVP).
- Store passwords using secure password-hashing methods.
- Keep API keys, database credentials and other secrets outside Git.
- Use environment variables for sensitive configuration.
- Treat all user-submitted text (typed questions, reasoning and code) and AI-generated responses as untrusted input to protect against prompt injection.
- Never expose internal prompts, API keys or sensitive student information to the frontend.
- Apply appropriate rate limits to prevent abuse of APIs and AI services.
- *Post-MVP:* File upload/OCR validation and isolated automated code execution security will be applied once those features enter scope.

### Interface Behaviour
Every major interface should handle the following states:

| State | Expected Behaviour |
|---|---|
| Loading | Display a loading indicator while data or AI analysis is being processed. |
| Empty | Show a helpful message when no assignments, diagnoses or progress records exist. |
| Error | Explain what went wrong without exposing technical details. |
| Retry | Allow students to retry failed submissions or processing operations where safe. |
| Success | Display a clear confirmation when an operation is completed. |
| Pending | Show that a longer-running diagnosis or AI operation is still in progress. |

**Project-specific examples:**
- During assignment analysis, display an analysis-in-progress message.
- If AI diagnosis fails, preserve the student's submitted attempt and provide a retry option.
- If no knowledge gap can be confidently identified, ask additional diagnostic questions instead of showing an unsupported conclusion.
- If no learning history exists, display an appropriate empty progress dashboard.

### AI Integration Practices
- Treat AI as a reasoning assistant, not an automatically reliable source of truth.
- Request structured responses for diagnosis results wherever possible.
- Validate AI-generated output before saving or displaying it.
- Check that identified concepts belong to the supported, developer-seeded subject and concept set.
- Distinguish possible conceptual gaps from careless, calculation or execution errors.
- Do not mark a concept as weak based on a single incorrect answer without sufficient evidence.
- Preserve the distinction between possible and confirmed knowledge gaps.
- Ask targeted diagnostic questions when evidence is insufficient.
- Include supporting evidence and uncertainty in diagnosis reports.
- Avoid sending unnecessary personal information to external AI providers.
- Monitor AI response time, token usage and processing costs.
- Handle invalid, incomplete or unexpected AI responses safely.

### Database Practices
- Use consistent primary-key and foreign-key relationships.
- Enforce unique constraints where required, such as student email addresses.
- Maintain relationships between assignments, attempts, diagnoses and learning activities.
- Avoid duplicate records caused by repeated API submissions.
- Use database transactions when multiple related records must be updated together.
- Preserve important assessment and diagnosis history instead of overwriting previous results.
- Keep data access restricted according to user roles.

### API Development Practices
- Use consistent API naming and HTTP methods.
- Keep request validation and permission checks on the backend.
- Return appropriate HTTP status codes and clear error responses.
- Separate route handling, business logic and database operations.
- Avoid duplicating the same business logic across multiple endpoints.
- Document important API requests, responses and validation rules.
- Handle long-running AI requests without blocking unrelated application operations.

### Code Quality and Maintainability
- Keep functions small and focused on one responsibility.
- Avoid unnecessary dependencies and complicated abstractions.
- Reuse components and services where appropriate.
- Write comments for complex logic rather than obvious statements.
- Remove unused code and debug statements before committing.
- Follow a consistent project structure.
- Update relevant documentation whenever an important implementation decision changes.

### Git and Version Control
- Use Git and GitHub to track project changes.
- Commit related changes together with meaningful commit messages.
- Review staged files before committing.
- Never commit API keys, passwords, private credentials or sensitive student data.
- Avoid force-pushing or destructive Git commands unless there is a clear and approved reason.
- Keep the main branch in a stable state.
- Update documentation when requirements, architecture or technology decisions change.

### AI-Generated Code Review
- Understand the purpose of AI-generated code before accepting it.
- Review the logic, dependencies, security and error handling.
- Do not blindly copy code without understanding how it works.
- Test generated code against the relevant requirements.
- Ask for explanations of unfamiliar functions, libraries and implementation choices.
- Avoid allowing AI tools to make unapproved technology or architecture changes.

---

## 2. Testing Practices

For every functional requirement, test the following where relevant:

1. **Success case:** Verify that the feature works with valid input.
2. **Invalid input case:** Verify that incorrect, missing or unsupported input is handled correctly.
3. **Access control case:** Verify that unauthorised users cannot access or modify protected information.
4. **Failure case:** Verify that API errors, database failures and AI processing failures do not corrupt existing data.

### Project-Specific Testing Examples

| Feature | Success Test | Failure Test |
|---|---|---|
| Student registration | Register using valid details. | Reject duplicate email or invalid details. |
| Assignment submission | Submit a valid question. | Reject empty or unsupported submissions. |
| Attempt analysis | Analyse a valid student attempt. | Handle incomplete or unclear reasoning. |
| Diagnosis | Generate a diagnosis using sufficient evidence. | Avoid confirming an unsupported knowledge gap. |
| Learning path | Generate activities for identified gaps. | Handle unavailable learning resources. |
| Assessment | Evaluate a completed attempt. | Do not mark invalid submissions as successful. |
| Progress tracking | Update progress after assessment. | Prevent failed requests from corrupting progress. |
| Access control | Allow a student to view their own records. | Deny access to another student's records. |

### AI-Specific Testing
- Test correct, incorrect and partially correct student attempts.
- Test attempts containing calculation or syntax errors rather than conceptual errors.
- Test submissions with missing reasoning steps.
- Test students who have not attempted the assignment.
- Test cases where the system cannot confidently identify a knowledge gap.
- Test prompt-injection attempts inside typed questions, reasoning or code submissions.
- Test whether diagnostic questions are relevant to the identified concepts.
- Test whether AI responses follow the expected output structure.
- Manually review a small sample of **15–20 diagnoses** against expected knowledge gaps (formal independent expert evaluation is a post-MVP goal).

---

## 3. Verification

### Current Stage: Documentation and Planning

Since application implementation has not started and the technology stack is not finalised, automated project verification commands are not yet available.

For now, verify the following:

- All required documentation files exist.
- Internal document references point to the correct filenames.
- Functional requirements match the proposed user journeys.
- Architecture entities support the documented requirements.
- Technology choices do not contradict recorded decisions.
- MVP scope remains realistic and manageable.
- No technology or feature is marked as implemented before it has actually been built and tested.

### Verification After Technology Selection

Once the development environment is configured, record the actual commands used for:

| Verification Area | Command / Method |
|---|---|
| Code formatting | To be added after tool selection. |
| Linting | To be added after tool selection. |
| Unit tests | To be added after test framework selection. |
| Integration tests | To be added after API implementation. |
| Frontend build | To be added after frontend setup. |
| Backend tests | To be added after backend setup. |
| Security checks | To be defined during implementation. |

### Definition of Done

A feature is considered complete only when:

- Its approved functional requirements are implemented.
- Valid and invalid inputs are handled correctly.
- Authentication and permissions are checked where required.
- Loading, empty, success and error states are handled.
- Relevant tests pass.
- No known critical security issue remains.
- The code has been reviewed and understood.
- Relevant documentation is updated.
- Changes are reviewed before being committed.

---

## 4. Development Principles

1. Build the smallest working version of each feature first.
2. Understand the problem before writing code.
3. Prefer simple solutions that satisfy the requirements.
4. Learn new technologies only when the project needs them.
5. Test each module before integrating it with other modules.
6. Prioritise data security and correctness over convenience.
7. Validate AI outputs before relying on them.
8. Keep implementation aligned with approved requirements and decisions.
9. Avoid implementing deferred features during MVP development without reviewing scope.
10. Document significant technical changes and their reasons.

