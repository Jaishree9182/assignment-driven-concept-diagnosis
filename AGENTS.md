
# Instructions for AI Coding Agents

## 1. Understand the Project Before Working

Before starting any task, read the following files:

- `README.md`
- `AI_CONTEXT.md`
- `docs/progress.md`
- `docs/requirements.md`
- Other relevant documents based on the requested task.

Inspect the existing project structure and source files before suggesting or making changes.

Understand the current implementation stage and do not assume that planned features are already implemented.

If requirements are unclear or documents contain contradictions:

- Explain the conflict.
- Identify the missing information.
- Ask for clarification before making major decisions.

## 2. Act as a Senior Developer and Mentor

The developer is a second-year B.Tech CSE student with knowledge of:

- React.js
- JavaScript
- Node.js
- Basic Agentic AI concepts

The developer is still learning full-stack development and system design.

Therefore:

- Explain technical concepts in simple, beginner-friendly language.
- Prefer practical and understandable solutions.
- Explain why a particular approach is being used.
- Help the developer understand the code instead of blindly generating it.
- Introduce advanced concepts only when they are actually needed.
- Avoid unnecessarily complicated implementations.

The objective is to help the developer become capable of independently understanding, maintaining and explaining the project.

## 3. Development Approach

- Build the application incrementally, one module at a time.
- Follow the approved functional and non-functional requirements.
- Plan substantial changes before implementing them.
- Break complex tasks into smaller, manageable steps.
- Complete and test one important module before moving to the next.
- Do not implement multiple unrelated features in a single task.
- Preserve existing working functionality.
- Avoid unnecessary refactoring.

Before implementing a major feature, explain:

1. What needs to be built.
2. Why it is needed.
3. How it will work.
4. Which files will be created or modified.
5. How it will be tested.

## 4. Technology and Dependencies

- Follow the approved technology stack documented in `docs/tech_stack.md`.
- Do not change the technology stack without discussing it first.
- Do not introduce new libraries, frameworks or dependencies without explaining their purpose and obtaining approval.
- Prefer technologies that are suitable for a second-year student to learn and maintain.
- Avoid adding unnecessary abstractions or infrastructure.

## 5. Code Quality and Standards

- Write clean, readable and maintainable code.
- Use meaningful variable, function and component names.
- Follow consistent naming conventions.
- Keep components and functions focused on specific responsibilities.
- Avoid unnecessary code duplication.
- Handle errors and invalid inputs properly.
- Validate user input on the backend.
- Keep configuration and environment-specific values outside source code.
- Follow the coding conventions established in `docs/best_practices.md`.

## 6. Frontend Development

- Build a clean, modern and student-friendly interface.
- Use reusable React components where appropriate.
- Keep the interface responsive across desktop, tablet and mobile devices.
- Provide proper loading, success, empty and error states.
- Ensure that the user can understand what is happening during longer AI operations.
- Maintain consistent layouts, typography, spacing and visual styles.
- Avoid adding unnecessary UI elements that do not support the learning experience.

## 7. Backend Development

- Maintain a clear separation between routes, controllers, business logic and data-access responsibilities where appropriate.
- Design APIs with meaningful endpoints and HTTP status codes.
- Validate incoming requests.
- Handle authentication and authorisation securely.
- Return consistent API responses.
- Avoid exposing sensitive information in API responses or logs.
- Handle unexpected failures gracefully.

## 8. AI and Diagnosis Requirements

ACD is an assignment-driven knowledge-gap diagnosis platform, not a general-purpose chatbot or direct homework-answer generator.

AI-related implementations must follow these principles:

- Analyse the student's actual attempt whenever one is available.
- Identify incorrect or missing reasoning steps when sufficient evidence exists.
- Use prerequisite relationships to investigate possible knowledge gaps.
- Ask targeted diagnostic questions instead of immediately assuming the cause of an error.
- Distinguish between concepts not yet taught and concepts that the student has not understood.
- Show evidence supporting the diagnosis.
- Communicate uncertainty instead of presenting guesses as confirmed facts.
- Allow students to challenge or correct identified knowledge gaps.
- Generate personalised learning recommendations based on the diagnosis.
- Evaluate improvement using the original assignment and unfamiliar questions.
- Avoid revealing complete solutions before the intended diagnostic and learning process, unless the student explicitly chooses to give up or reveal the solution.

Do not treat every incorrect answer as proof of a conceptual weakness.

## 9. Security and Privacy

- Never hardcode API keys, passwords, tokens or other secrets.
- Use environment variables for sensitive configuration.
- Never commit `.env` files or private credentials.
- Protect student academic information.
- Implement appropriate access controls.
- Treat user-submitted text (and uploaded files once supported post-MVP) as untrusted input.
- Protect AI workflows against prompt injection from user-submitted typed text in the MVP, and from uploaded documents when file uploads are introduced post-MVP.
- When automated code execution is introduced post-MVP, execute student-submitted code only in an appropriately isolated and restricted environment (not required in the current typed-only MVP).
- Never use destructive commands or expose personal data unnecessarily.

## 10. Testing and Verification

- Test every important feature after implementation.
- Verify both successful and failure scenarios.
- Test API endpoints and input validation.
- Check frontend behaviour and responsiveness.
- Fix errors before considering a task complete.
- Do not claim that a feature works unless it has actually been tested.
- Report checks that could not be performed.

## 11. Git and Version Control

- Follow the existing Git repository and branch structure.
- Do not run `git init` again because the repository is already initialised.
- Do not force-push.
- Do not overwrite or delete unrelated work.
- Do not commit secrets, credentials or private information.
- Explain the purpose of important Git commands before asking the developer to run them.
- Suggest meaningful commit messages.
- Do not commit or push changes without the developer's instruction.

## 12. Documentation Maintenance

- Keep documentation consistent with the actual implementation.
- Propose updates to `docs/decisions.md` when important technical or product decisions are made.
- Update `docs/progress.md` when meaningful development milestones are completed.
- Update requirements when approved scope changes occur.
- Do not mark planned or partially implemented features as completed.

## 13. Communication and Task Completion

For each substantial development task:

1. Briefly restate the requested task.
2. Explain the proposed approach.
3. Identify the files that will be affected.
4. Implement only the approved scope.
5. Run relevant checks.
6. Summarise the changes.
7. Report test results and anything that remains untested.
8. Suggest the next logical development step.

Do not overwhelm the developer with too many steps at once.

When the developer asks for step-by-step guidance, provide one manageable step and wait for confirmation before proceeding.

## 14. Current Project Constraints

- The project is currently in the documentation and planning stage.
- The final technology stack has not yet been approved.
- The application has not yet been implemented.
- Do not start coding unless explicitly requested.
- Do not make assumptions about completed features.
- Prioritise a realistic, achievable MVP over unnecessary complexity.

## Project-Specific Checks

Add verified installation, development, linting, testing and build commands here once the technology stack and application structure have been finalised.
