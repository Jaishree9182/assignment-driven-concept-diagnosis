# Progress Log — Assignment-Driven Concept Diagnosis (ACD)

Add the newest entry first. Keep planned work separate from completed work.

## 30 December 2026 — Documentation Review and Student-Only MVP Alignment

- **Completed:**
  - Completed a read-only review of all ten Markdown documentation files.
  - Revised and aligned the **student-only MVP scope**: typed assignment questions and typed code submissions only, with initial concepts, prerequisites and learning resources manually prepared and verified by the developer.
  - Updated `docs/requirements.md` to defer post-MVP features and simplify non-functional requirements to realistic student-MVP targets.
  - Updated `docs/roadmap.md` to map every MVP requirement ID to Phases 1–7, exclude `N10` from the MVP range, and list all deferred IDs in *Later Versions*.
  - Aligned `AI_CONTEXT.md` and `README.md` with the revised MVP scope and project status.
  - Simplified `docs/architecture.md` to a lean **10-entity MVP core** and clearly separated post-MVP workflows and entities.
  - Added `D15 — Revised Student-Only MVP Scope` in `docs/decisions.md` and fixed the `Open Decisions` heading and grouping.
  - Reviewed `docs/tech_stack.md` alternatives and trade-offs without finalising any technology choices; fixed the `decisions.md` link.
  - Updated `docs/best_practices.md` with prompt-injection protection for typed student input, illustrative naming notes, and realistic AI testing (manual review of 15–20 sample diagnoses).

- **Explicitly deferred to Post-MVP:**
  - File uploads, OCR and text extraction (`F36`).
  - Isolated automated code execution (`F45`, `N10`).
  - Subject expert / content reviewer dashboard (`F17–F22`) and platform administrator dashboard (`F23–F28`).
  - Delayed retention checks and revision recommendations (`F15`, `F40`).

- **Evidence:**
  - Updated files: `README.md`, `AI_CONTEXT.md`, `docs/requirements.md`, `docs/roadmap.md`, `docs/architecture.md`, `docs/decisions.md`, `docs/tech_stack.md`, `docs/best_practices.md`, `docs/progress.md`.
  - No application code has been written, tested or deployed.
  - Updated documentation changes have not yet been committed or pushed to GitHub.

- **Still untested / pending:**
  - Final consistency and link verification across all ten Markdown files.
  - Review and commit of all documentation changes to GitHub.
  - Selection of the initial subject and supported concepts.
  - Finalisation of the technology stack, database and AI provider.

- **Blocker:**
  - Initial subject and exact concepts to seed are not yet selected.
  - Technology stack, database, authentication approach and AI provider are not yet finalised.

- **Next action:**
  - Verify consistency across all ten documentation files, review the diffs, and commit/push the updated documentation when approved.
  - Owner: Project Developer.

- **Related decisions:** D01–D15.

---

## 30 December 2026 — Project Documentation and Planning

- **Completed:**
  - Finalised the initial project direction: Assignment-Driven Concept Diagnosis (ACD).
  - Defined the target audience and core problem.
  - Drafted the functional and non-functional requirements.
  - Created the decision log.
  - Documented the proposed technology choices and trade-offs.
  - Drafted the architecture and data model.
  - Documented engineering practices.
  - Prepared the initial development roadmap.
  - Created the project folder and connected the GitHub repository.
  - Created the ten Markdown documentation files.

- **Evidence:**
  - Project repository: https://github.com/Jaishree9182/assignment-driven-concept-diagnosis
  - Local project structure created.
  - Initial README commit and GitHub push completed.
  - Documentation drafts prepared for the project files.

- **Still untested:**
  - Verify that all ten Markdown files contain their latest saved content.
  - Check consistency between requirements, decisions, architecture and roadmap.
  - Verify Markdown links and formatting.
  - Commit and push the completed documentation.
  - Technology choices have not been finalised or tested.

- **Blocker:**
  - Initial subject and supported concepts are not finalised.
  - Technology stack, database and AI provider still need evaluation.
  - Diagnosis accuracy and content validation approach need to be established.

- **Next action:**
  - Complete and verify `docs/progress.md`, review all ten documentation files, then commit and push the documentation to GitHub.
  - Owner: Project Developer.

- **Related decisions:** D01–D14.

---

## Planned Work

1. Complete the documentation and verify that all files are saved.
2. Review the requirements and confirm the MVP boundaries.
3. Select the initial subject and limited concept set.
4. Evaluate and finalise the technology stack.
5. Review the architecture against the selected stack.
6. Commit and push the completed documentation.
7. Begin application setup only after the planning stage is approved.
