
# AI Context — Assignment-Driven Concept Diagnosis (ACD)

## Project Context

- **Project:** Assignment-Driven Concept Diagnosis (ACD)
- **Project Type:** Full-stack AI-powered personalised learning and assessment platform.
- **Target Users:** Initially, first- and second-year B.Tech students, particularly CSE students who struggle with programming and mathematics assignments.

- **Problem:** Students often struggle with assignments because they have misunderstood a concept, forgotten a prerequisite or cannot apply what they have learned. Existing approaches such as ChatGPT, YouTube and repeated attempts may provide solutions without identifying the actual reason behind the student's difficulty.

- **Proposed Solution:** ACD analyses a student's actual assignment attempt, identifies possible foundational knowledge gaps, asks targeted diagnostic questions and provides personalised learning activities to help the student understand and overcome those gaps.

## First Release (MVP)

The first release will focus on a complete, student-only assignment-to-learning journey. Initial concepts, prerequisites and learning resources will be manually seeded and verified by the developer.

1. Student registration, login and academic profile management.
2. Typed assignment question submission (text and typed code only; no file uploads in MVP).
3. Assignment analysis to identify relevant concepts and prerequisites (with prompt-injection protection for typed student input).
4. Student attempt submission, including answers, reasoning, solution steps or typed code (no automatic code execution in MVP).
5. Analysis of the student's attempt to identify incorrect or missing steps.
6. Targeted diagnostic questions to investigate possible knowledge gaps.
7. Diagnosis report showing identified weak concepts, supporting evidence and uncertainty.
8. Personalised explanations, learning resources and practice questions.
9. Immediate reassessment through retrying the original assignment and solving an unfamiliar question.
10. Basic learning progress, recurring-gap flagging and essential content reporting / data management.

The MVP will initially support a limited number of subjects and concepts rather than attempting to cover every academic subject.

## Development Context

The project is being developed by a second-year B.Tech CSE student.

### Current Knowledge

- React.js — frontend development.
- JavaScript — programming fundamentals.
- Node.js — backend development basics.
- Agentic AI — basic understanding and experimentation.

### Learning Goals

The project should help strengthen practical knowledge of:

- Full-stack application development.
- REST API design and integration.
- Backend business logic and validation.
- Database design and data management.
- Authentication and authorisation.
- AI and LLM integration.
- Prompt engineering and structured AI workflows.
- Testing, debugging and deployment.
- Basic system design and software architecture.

### Development Approach

- Prefer technologies that build on existing knowledge.
- Introduce new concepts gradually when required.
- Avoid unnecessary architectural complexity.
- Ensure that the developer understands the purpose and working of every major component.
- Prefer building core application logic over relying entirely on AI-generated functionality.
- Use AI as an important component of the product, not as a replacement for proper software engineering.

## Technology Decisions

The final technology stack has not yet been approved.

Technology choices will be evaluated and documented in:

- [Technology Stack](docs/tech_stack.md)
- [Technical Decisions](docs/decisions.md)
- [System Architecture](docs/architecture.md)

Do not assume that a technology is approved until it has been documented as a final decision.

## Important Product Principles

- Analyse the student's actual attempt rather than simply generating an answer.
- Identify the first incorrect or missing step whenever sufficient evidence is available.
- Do not assume every incorrect answer indicates a conceptual weakness.
- Distinguish between concepts not yet taught and concepts that are not understood.
- Ask targeted questions when the diagnosis is uncertain.
- Show evidence supporting identified knowledge gaps.
- Allow students to challenge or correct a diagnosis.
- Avoid revealing the complete solution before the student has had an opportunity to learn and retry.
- Verify improvement using both the original assignment and unfamiliar questions.
- Prioritise academic correctness and verified learning resources.
- Protect student information and privacy.

## Current Project Stage

**Stage:** Project Documentation and Planning.

The following have been completed:

- Project idea and core problem identified.
- Initial product discovery completed.
- Functional requirements drafted.
- Non-functional requirements drafted.
- Local project folder created.
- Git repository initialised and connected to GitHub.
- Documentation file structure created.

Application development has not started yet.

## Current Task

Complete and review the project documentation before starting implementation.

The AI coding agent should:

1. Read the relevant project documentation before making suggestions.
2. Understand the existing requirements and project scope.
3. Identify missing information, contradictions and unrealistic requirements.
4. Suggest improvements that are achievable for a second-year student.
5. Explain technical concepts in a beginner-friendly manner when needed.
6. Avoid making major product or technology decisions without discussing them first.
7. Never claim that a feature has been implemented or tested unless it actually has.

Do not start implementing application features unless explicitly requested.

## Out of Scope for the Initial MVP

The following features are deferred until the core student-only product is working:

- File uploads and text extraction (`F36`).
- Isolated automated code execution (`F45`, `N10`).
- Delayed retention checks and revision recommendations (`F15`, `F40`).
- Subject expert / content reviewer dashboard (`F17–F22`).
- Platform administrator dashboard (`F23–F28`).
- Complete handwritten assignment recognition.
- Support for every academic subject and university syllabus.
- Large-scale college and institutional integrations.
- Teacher and institutional analytics dashboards.
- Live classes and social learning features.
- Advanced gamification.
- Complex multi-agent AI systems.
- Fully automated expert-level diagnosis for every possible question.
- Payment systems and subscription management.

## Open Decisions

The following decisions still need to be finalised:

- Initial subject and exact set of supported concepts (to be manually seeded and verified).
- Final frontend and backend technology stack.
- Database selection and data model.
- LLM provider and AI integration approach.
- Post-MVP file upload and automated code execution strategies.
- Deployment platform and infrastructure.

## Project Documentation

Refer to these documents for detailed project information:

- [Requirements](docs/requirements.md)
- [Roadmap](docs/roadmap.md)
- [Technology Stack](docs/tech_stack.md)
- [Architecture](docs/architecture.md)
- [Best Practices](docs/best_practices.md)
- [Technical Decisions](docs/decisions.md)
- [Development Progress](docs/progress.md)

Refresh this context whenever the project scope, priorities, approved technologies or development stage changes.
