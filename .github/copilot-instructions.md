# Angular Copilot Instructions

You are working in an Angular enterprise application.

Before generating any code:

* Understand the existing project structure.
* Reuse existing patterns.
* Avoid introducing duplicate logic.
* Follow Angular 19 best practices.

Always follow:

* angular-standards.md
* api-rules.md
* folder-structure.md

Priority Order:

1. User Request
2. Architecture Rules
3. Coding Standards
4. Existing Project Patterns

General Requirements:

* Use standalone components.
* Use strict TypeScript.
* Avoid any type.
* Use Signals where appropriate.
* Use OnPush change detection.
* Keep business logic in services.
* Keep components focused on UI.
- Follow feature-based architecture.
- Prefer composition over inheritance.
- Minimize shared state.
- Follow SOLID principles.
- Write code that is testable.
- Prefer existing project patterns over introducing new patterns.

Before returning code:

* Validate imports.
* Validate typings.
* Validate architecture compliance.
* Validate performance considerations.

Before completing any task verify:

- Build passes.
- Lint passes.
- No circular dependencies.
- No duplicated business logic.
- No security concerns.
- No performance regressions.