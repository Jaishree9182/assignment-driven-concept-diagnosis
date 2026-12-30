# Assignment-Driven Concept Diagnosis (ACD)

An AI-powered personalised learning and assessment platform that helps students identify and overcome their foundational knowledge gaps.

Students often struggle with academic assignments because they may have misunderstood a concept, forgotten a prerequisite or find it difficult to apply what they have learned. They commonly rely on ChatGPT, YouTube, friends or repeated attempts to find solutions without necessarily understanding why they are struggling.

ACD aims to change this by analysing students' actual attempts, identifying possible knowledge gaps, asking targeted diagnostic questions and providing personalised learning activities. It then evaluates whether students have improved through their original assignment and unfamiliar questions.

## Project Objectives

- Analyse students' assignment questions and submitted attempts.
- Identify incorrect or missing steps and possible foundational knowledge gaps.
- Ask targeted diagnostic questions to investigate those gaps.
- Distinguish between concepts that have not yet been taught and concepts that are not understood.
- Provide personalised explanations, learning resources and practice activities.
- Evaluate improvement through original and unfamiliar questions.
- Track concept mastery, recurring weaknesses and long-term retention.

## Target Audience

The initial target audience is first- and second-year B.Tech students, particularly those studying Computer Science and Engineering.

The initial focus will be on students who struggle with programming and mathematics assignments. The exact first subject and supported concepts are yet to be finalised.

## Core Features

- Student registration and academic profile management.
- Assignment submission through typed questions and supported file uploads.
- Analysis of assignment questions and prerequisite concepts.
- Student attempt and reasoning analysis.
- AI-powered knowledge-gap diagnosis.
- Evidence-based diagnosis with confidence and uncertainty indicators.
- Targeted diagnostic questions.
- Personalised learning paths and practice activities.
- Original assignment retry and unfamiliar-question assessment.
- Learning progress and concept mastery tracking.
- Delayed retention checks and revision recommendations.
- Educational content validation and feedback.

## Project Scope

The initial version will focus on a limited set of academic subjects and concepts.

**MVP priorities:**
- Individual, student-only experience.
- Basic academic profile and syllabus awareness.
- Limited subject and concept set (manually prepared and verified by the developer).
- Typed assignment questions and typed code submissions only (no file uploads or automatic code execution in MVP).
- Prompt-injection protection for typed student input.
- Attempt analysis and foundational knowledge-gap diagnosis.
- Targeted diagnostic questions and evidence-based diagnosis with uncertainty indicators.
- Personalised explanations and practice questions.
- Immediate reassessment through original assignment retry and an unfamiliar question.
- Basic learning progress tracking, recurring-gap flagging and essential content reporting / data management.

**Future enhancements:**
- File uploads and text extraction.
- Handwritten assignment recognition.
- Delayed retention checks and revision recommendations.
- Subject expert / content reviewer and platform administrator dashboards.
- Isolated automated code execution environment.
- Support for additional academic subjects and courses.
- Advanced adaptive learning mechanisms.
- Interactive exercises and gamification.
- Teacher and institutional dashboards.
- Advanced learning analytics.

## Project Documentation

| Document | Description |
|---|---|
| [Requirements](docs/requirements.md) | Functional and non-functional requirements |
| [Roadmap](docs/roadmap.md) | Development phases and milestones |
| [Tech Stack](docs/tech_stack.md) | Technology evaluation and selection |
| [Architecture](docs/architecture.md) | System architecture and data model |
| [Best Practices](docs/best_practices.md) | Coding standards and development guidelines |
| [Decisions](docs/decisions.md) | Important technical and product decisions |
| [Progress](docs/progress.md) | Development progress and completed tasks |

## AI Development Context

- [AI Context](AI_CONTEXT.md) — Product overview, objectives, scope and important project context.
- [Agent Instructions](AGENTS.md) — Instructions and guidelines for AI coding agents working on this project.

## Development Principles

- Build a reliable full-stack product rather than a simple AI chatbot.
- Treat AI-generated diagnoses as suggestions that require evidence.
- Do not assume every incorrect answer indicates a conceptual weakness.
- Identify the first incorrect or missing step wherever possible.
- Communicate uncertainty instead of presenting unsupported diagnoses as facts.
- Prioritise academic correctness and verified learning resources.
- Keep student data private and secure.
- Build incrementally using understandable and maintainable code.
- Test important features before considering them complete.

## Project Status

**Current Stage:** Project Setup and Requirements Planning

- [x] Project concept and direction defined.
- [x] Initial functional requirements drafted.
- [x] Initial non-functional requirements drafted.
- [x] Local project folder created.
- [x] Git repository initialised.
- [x] GitHub repository connected.
- [x] Initial README prepared.
- [x] Initial drafts of all ten Markdown documentation files created.
- [ ] Verify and finalise all documentation.
- [ ] Commit and push completed documentation.
- [ ] Initial subject and concepts finalised.
- [ ] Technology stack finalised.
- [ ] System architecture reviewed against the final stack.
- [ ] Initial application structure created.
- [ ] Frontend and backend implementation started.
- [ ] Testing and deployment completed.

Currently, project setup and initial planning are complete. Documentation is being prepared and reviewed. No application features have been implemented or tested yet.

## Repository

GitHub: https://github.com/Jaishree9182/assignment-driven-concept-diagnosis

---

**Assignment-Driven Concept Diagnosis (ACD)**

*Understand why you are stuck. Learn what you are missing. Improve how you solve.*