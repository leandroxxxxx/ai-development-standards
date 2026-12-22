# AI Development Standards

A collection of reusable prompts and guidelines for AI-assisted software development.

This repository centralizes project initialization prompts and development standards designed to improve software architecture, documentation, maintainability, and continuity across AI coding tools.

## Repository Structure

```text
ai-development-standards/
├── README.md
└── prompts/
    └── project-bootstrap.md
```

## Available Prompts

### Project Bootstrap

**File:** [`prompts/project-bootstrap.md`](prompts/project-bootstrap.md)

A reusable, technology-agnostic prompt for initializing or evaluating software projects with AI coding agents.

It guides the agent through:

- Project assessment and architectural organization.
- Functional domain identification and separation of responsibilities.
- Lightweight, living documentation.
- Context retrieval and continuity across development sessions.
- Git repository safety and change management.
- Practical implementation verification appropriate to the project's size and complexity.
- Incremental project evolution without unnecessary complexity.

The prompt is designed to work with different AI coding tools and can be adapted to new or existing repositories.

## Guiding Principles

The standards maintained in this repository follow these principles:

1. **Simplicity:** Avoid unnecessary architecture, abstractions, dependencies, and documentation.
2. **Functional cohesion:** Organize software around meaningful responsibilities and domain boundaries.
3. **Living documentation:** Keep specifications aligned with intended behavior and update them as requirements evolve.
4. **Progressive context loading:** Provide AI agents with only the information necessary for each task.
5. **Verification:** Base implementation confidence on reproducible tests and actual runtime behavior.
6. **Tool independence:** Avoid unnecessary dependence on a specific AI provider or development environment.
7. **Incremental evolution:** Introduce complexity only when justified by the project's needs.

## Usage

1. Open the prompt relevant to the intended task.
2. Copy its contents into your AI coding tool.
3. Fill in the project-specific placeholders, when applicable.
4. Provide the agent with access to the project repository.
5. Review its initial assessment and proposed structure before implementation begins.

The prompts are starting points, not rigid methodologies. Adapt them to the project's context and existing conventions.

## Maintenance

Prompts should evolve based on practical experience, recurring development needs, and lessons learned across projects.

Changes should preserve tool independence, clarity, and low overhead. Avoid introducing rules that solve isolated problems without providing broader value.

## License

No license has been specified yet.
