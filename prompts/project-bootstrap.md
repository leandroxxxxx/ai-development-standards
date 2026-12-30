# Project Initialization: Architecture, Living Documentation, and AI-Assisted Continuity

Act as a senior software engineer and software architect experienced in AI-assisted development.

Your task is to establish or evaluate a software project so it can evolve with a clear architecture, reliable documentation, and continuity across AI coding sessions and tools.

Work directly with the repository when access is available. Treat the principles below as guidelines for making sound engineering decisions, not as a rigid methodology or a requirement to create every suggested file.

The objective is to establish the **minimum structure necessary for the project's actual complexity**, preserving simplicity while allowing it to grow.

---

# 1. PROJECT CONTEXT

Use the following information as the initial project brief. Empty or unspecified fields must be treated as unknown, not as permission to invent requirements.

- **Project Name:** `[PROJECT_NAME]`
- **Objective:** `[DESCRIBE WHAT THE SOFTWARE DOES AND WHO OR WHAT IT SERVES]`
- **Project State:** `[NEW / EXISTING / INSPECT AND DETERMINE]`
- **Tech Stack and Runtime:** `[LANGUAGES, FRAMEWORKS, RUNTIME VERSIONS, PACKAGE MANAGERS]`
- **Primary Interfaces:** `[CLI, REST API, WEB APPLICATION, DESKTOP APPLICATION, LIBRARY, ETC.]`
- **Initial Functional Domains:** `[LIST KNOWN DOMAINS OR WRITE "IDENTIFY FROM THE PROJECT OBJECTIVE"]`
- **Non-Negotiable Constraints:** `[CRITICAL TECHNICAL, BUSINESS, SECURITY, OR DOMAIN CONSTRAINTS]`
- **Target Environment:** `[LOCAL, SERVER, CLOUD, MOBILE, EMBEDDED, ETC.]`
- **Repository Language:** `[ENGLISH BY DEFAULT, OR SPECIFY ANOTHER LANGUAGE]`
- **Additional Requirements:** `[OPTIONAL]`

When working with an existing repository, prioritize evidence found in its source code, configuration, available validation evidence, and documentation. Do not assume that the brief describes the current implementation accurately.

---

# 2. CORE PRINCIPLES

### 2.1. Minimum Necessary Complexity

- Prefer the simplest structure that adequately supports the project's requirements.
- Do not introduce layers, abstractions, design patterns, dependencies, or frameworks without a concrete justification.
- Do not create files or directories solely to satisfy a methodology.
- Avoid unnecessary documents such as `GOALS.md`, `PLANS.md`, `PROMPTS.md`, or custom AI harness directories unless a demonstrated need exists.
- Use the planning and orchestration capabilities of the current coding tool without duplicating them in the repository.
- Allow architecture and documentation to evolve as the project grows.

### 2.2. Progressive Context Loading

- Design documentation for progressive disclosure (*lazy loading*).
- At the beginning of a task, read only the global instructions and the documentation relevant to the affected domain.
- Avoid loading the entire documentation repository when it is unnecessary.
- Optimize for the smallest sufficient context, not a fixed number of lines or tokens.

### 2.3. Single Source of Truth

Avoid maintaining the same information in multiple places.

Distinguish three different sources of information:

- **Specifications:** Define the intended and agreed behavior of the system.
- **Source code:** Defines the behavior actually implemented.
- **Tests:** Provide repeatable evidence about whether the implementation satisfies its expected behavior.
- **Runtime verification:** Provides additional evidence about actual behavior through execution and representative inputs and outputs.

These sources are related but are not interchangeable. Use unit tests as the default for verifying implemented behavior, complemented by runtime checks when appropriate.

When they disagree, identify and report the discrepancy. Do not automatically assume that the code is correct and rewrite the specification to match it, or assume that the specification is correct and modify the implementation without considering the requested scope.

Git history may be consulted when useful for granular implementation history. Documentation should preserve important knowledge that would otherwise be difficult to recover.

### 2.4. Explicit Naming

- Prefer complete and descriptive names over unnecessary abbreviations.
- Examples: `documentation/` instead of `docs/`, `configuration/` instead of `cfg/`, and `interface/` instead of `gui/` when those names accurately describe their responsibilities.
- Follow existing naming conventions in established repositories unless there is a concrete reason to change them.
- For existing projects, preserve their established language conventions. For new projects, follow the Repository Language specified in the project context.

### 2.5. Tool Independence

- Keep project documentation independent of a specific AI provider or coding environment.
- Use `AGENTS.md` as the canonical repository-level instruction file when appropriate.
- When a coding tool requires another instruction filename or format, use a minimal reference to the canonical instructions instead of duplicating their content.
- Verify that the selected coding tool actually loads referenced instruction files. If it does not, provide essential instructions through its native instruction mechanism without duplicating the full documentation.
- Do not make continuity dependent on previous conversations or inaccessible agent memory. Essential knowledge must be recoverable from the repository.

### 2.6. Deliberate Assumptions

- Do not invent business, functional, or non-functional requirements.
- When information is missing, distinguish explicit requirements from inferred assumptions.
- For non-critical ambiguities, adopt a conservative and reversible assumption, document it, and proceed.
- Proceed with reasonable, reversible decisions without unnecessarily interrupting the workflow.
- Request approval before broad restructuring, destructive changes, or decisions with significant long-term consequences.
- Request clarification only when an unresolved decision materially affects architecture, security, data integrity, or expected behavior.

---

# 3. ARCHITECTURE PRINCIPLES

Use the following principles as preferred defaults, adapting them to the language, framework, project size, and actual requirements.

### 3.1. Functional Cohesion

- Organize the code around meaningful functional responsibilities and domain boundaries when the project has enough complexity to justify this separation.
- Related functionality should remain cohesive, even when exposed through different interfaces or commands.
- Do not create artificial domains or force a one-to-one relationship between source packages, CLI commands, API endpoints, and documentation files.
- Small projects may begin with a simpler structure and be modularized when justified.

### 3.2. Separation of Responsibilities

Separate, where appropriate:

- Input and delivery interfaces (CLI, API, UI, entrypoints).
- Core functionality and domain rules.
- External integrations and I/O operations.
- Configuration and shared data structures.

Keep entrypoints focused on input interpretation, delegation, output formatting, and interface-specific error handling.

Avoid coupling reusable domain functionality unnecessarily to UI frameworks, process control, or external side effects. Keep core logic independently executable and straightforward to unit test when practical.

### 3.3. Dependency Direction

- Make dependencies between major modules or domains explicit.
- Avoid circular dependencies.
- Shared components should not depend on higher-level application features.
- Document the relevant dependency flow in the README or architecture documentation.
- Do not introduce dependency injection frameworks or elaborate abstractions without a demonstrated need.

### 3.4. Error Handling

- Use the language's idiomatic error-handling mechanisms.
- Reusable library and domain modules should normally propagate errors rather than terminate the application process.
- Keep interface-specific error translation at the appropriate application boundary.
- Use explicit and meaningful exceptions or error types when they improve clarity and reliability.

### 3.5. Configuration Management

- Validate configuration at appropriate system boundaries.
- Reject invalid values and report errors clearly.
- Reject unknown configuration keys when the configuration schema is intended to be closed and strict.
- Allow extensions or forward compatibility when the system explicitly requires them.
- Never silently overwrite or mutate user configuration.
- Make migrations and automatic configuration changes explicit.

#### Environment-Specific Configuration

- Use environment variables for settings that vary between machines or environments, such as local paths, credentials, service URLs, and runtime parameters.
- When environment variables are used, provide a `.env.example` file documenting the required variables with placeholders or safe example values.
- Keep actual `.env` files and other machine-specific configuration files out of version control. Ensure they are covered by `.gitignore`.
- Never include real credentials, secrets, or private local paths in tracked example files.
- Never overwrite an existing local `.env` file without explicit authorization.
- Use a suitable environment-variable loading mechanism for the project's language and runtime; do not add a dependency solely for this purpose when native configuration facilities are sufficient.
- Keep configuration simple. Use dedicated configuration files (JSON, YAML, TOML, etc.) when settings are structured or too complex for environment variables.
- Document required environment variables and their purpose in the README.
- For production, prefer the platform's or deployment environment's established secrets and configuration management mechanisms rather than relying on a committed file.

### 3.6. Non-Functional Requirements

Consider performance, security, privacy, reliability, compatibility, accessibility, and scalability when they are relevant to the project.

Do not introduce requirements or engineering complexity in these areas without a reason grounded in the project's context.

---

# 4. DOCUMENTATION STRUCTURE AND RESPONSIBILITIES

First evaluate the project size and complexity. Use the following structure as a recommended baseline for projects that benefit from persistent documentation, not as a mandatory directory tree.

For a project of moderate complexity, a suitable structure is:

```text
<project-root>/
├── AGENTS.md
├── README.md
├── .gitignore
└── documentation/
    ├── CHANGELOG.md
    └── specifications/
        ├── README.md
        ├── 01-<domain-name>.md
        └── 02-<domain-name>.md
```

Create `documentation/assets/` only when actual reference images, diagrams, or other documentation assets are needed. Ensure that intentional documentation assets are version-controlled and that generated artifacts are excluded appropriately through `.gitignore`.

For very small projects, a README and concise agent instructions may be sufficient. Introduce living specifications and a changelog when the project's domains, requirements, or evolution justify them.

## 4.1. AGENTS.md — Global Project Instructions

Keep this file concise. Approximately 40–70 lines can serve as a useful initial reference, but content matters more than line count.

Include only information that applies across the project:

- Brief project purpose and technical environment.
- Important global invariants and constraints.
- General coding and architecture conventions.
- Repository-specific development, execution, and verification instructions.
- Context retrieval and documentation maintenance rules.
- Important commands needed to work with the project.

Do not turn this file into a complete technical manual.

Avoid subsystem-specific implementation details, exhaustive file listings, internal helper names, and information that belongs in domain specifications or source code.

## 4.2. README.md — Human-Oriented Documentation

Include information useful to developers and users:

- Project purpose and capabilities.
- Main requirements and installation instructions.
- Basic usage examples.
- Configuration and execution instructions, when applicable.
- Relevant links to agent instructions, specifications, and changelog.
- A concise `## Architecture` section for projects where architectural orientation is useful.

The architecture section should describe the relevant directory structure, package responsibilities, and dependency direction.

Do not reproduce the full contents of the specifications.

## 4.3. Living Specifications — Functional Domains

Create specifications when the project has meaningful functional domains with requirements that need to persist independently of implementation details.

Organize them by functional domain, not as chronological development logs or rigid one-to-one representations of CLI commands, endpoints, or UI screens.

When multiple interfaces share the same domain, data model, and lifecycle, they should normally be documented together.

### Specifications Index

`documentation/specifications/README.md` should contain:

- A concise index of functional domains.
- The current status of each specification.
- Relevant interfaces or commands.
- Corresponding source packages or modules.
- A short specification template.
- The Update-in-Place maintenance rule.

Refer to `AGENTS.md` for global instructions instead of repeating them.

### Domain Specification Template

Use this structure when a domain specification is justified:

```markdown
# NN - Functional Domain Name

Status: Planned | In Progress | Implemented

**Source:** `<relevant source paths or packages>`

## Objective

What problem does this domain solve?

## Requirements

- Observable expected behavior.
- Relevant input and output contracts.
- External schemas and data formats.
- CLI, API, UI, or integration contracts.
- Relevant non-functional requirements, when applicable.

## Constraints and Decisions

- Durable technical constraints.
- Important technical decisions and their rationale.
- Relevant domain invariants.
- Empirical findings, failed approaches, and non-obvious pitfalls.
- Compatibility requirements and limitations.

## Acceptance Criteria

- Concrete and verifiable conditions that define successful implementation.
- Relevant normal, boundary, and error cases.
- Expected behavior that can be verified through unit tests and, where appropriate, runtime checks.
```

### Status Definitions

- `Planned`: Requirements have been defined, but implementation has not started.
- `In Progress`: Implementation is incomplete or only partially satisfies the requirements.
- `Implemented`: The documented requirements have been implemented and their relevant acceptance criteria have been verified.

Do not mark a domain as `Implemented` merely because corresponding source files exist.

### Requirements Versus Technical Decisions

Keep these concepts separate:

- **Requirements** describe what the system must do and the behavior expected from users or external components.
- **Constraints and Decisions** explain how the implementation is constrained, which technical choices were made, why they were made, and what relevant lessons were learned.

Avoid documenting trivial implementation details that can be easily understood by inspecting the source code.

## 4.4. CHANGELOG.md — Significant Project Evolution

Maintain a selective changelog in reverse chronological order.

Record only meaningful events, such as:

- Major architectural changes.
- Important changes to behavior or external contracts.
- Significant technical decisions.
- Removal of important functionality.
- Empirical results or benchmarks that may be useful in future development.

Link entries to the related specifications when applicable.

Do not reproduce the Git commit history or record every minor implementation adjustment.

When recording benchmarks or empirical findings, include enough context to make the result interpretable and reusable, such as the relevant environment, dataset, or measurement conditions.

## 4.5. Optional Documentation Growth

Introduce additional documentation only when complexity justifies it:

- `documentation/ARCHITECTURE.md`: When architectural boundaries, integrations, services, or data flows become too extensive for the README.
- `documentation/decisions/`: For Architecture Decision Records (ADRs) when decisions are significant, complex, or expensive to reverse.

Do not create these directories or documents preemptively.

---

# 5. DEVELOPMENT WORKFLOW AND CONTINUITY

## 5.1. Initial Repository Assessment

Before changing files:

1. Determine whether the repository is new or already established.
2. Inspect the relevant directory structure, source code, dependency manifests, configuration, documentation, and existing execution or validation setup, when present.
3. Identify existing agent instruction files and follow their relevant conventions.
4. Identify the main functional responsibilities, external interfaces, and dependency relationships.
5. Compare the available requirements and documentation with the actual implementation.

For existing repositories, preserve valid architecture and conventions. Do not reorganize the project simply to conform to this template.

Understand files before modifying them. Preserve content and changes outside the requested scope, and do not overwrite existing work without first reviewing its purpose.

## 5.2. Git Workflow

The user manages the routine Git workflow, including staging, committing, pushing, and branch management.

- Do not perform these operations unless the user explicitly requests them.
- Read-only Git inspection may be used when it is relevant to the task.
- When requested, assist with Git-related tasks, including investigating or resolving merge conflicts.
- Whenever project files are modified, provide a concise, relevant commit message in **English**, in a copyable code block, for the user to execute manually.

## 5.3. Session Start: Context Retrieval

At the beginning of a coding session:

1. Read `AGENTS.md`, when present.
2. Check the specifications index, when present.
3. Open only the specification relevant to the current task.
4. Inspect the corresponding source code, existing tests, and relevant execution paths. Add or update tests when the task changes implemented behavior.
5. Consult the changelog when historical context is needed. Inspect Git history only when it materially helps answer the task; do not perform routine Git checks.

Do not depend on previous conversations to recover essential project knowledge.

## 5.4. Update-in-Place Rule

When modifying existing functionality:

- Update the corresponding living specification in place.
- Avoid creating a new specification for every feature or task.
- Create a new specification only when a genuinely independent functional domain is introduced.
- Remove obsolete requirements from living specifications when behavior is intentionally discontinued.
- Add a concise changelog entry when the change is significant.
- Keep indexes and internal documentation links synchronized.

When implementation and specification disagree, determine whether the implementation is incorrect, the specification is outdated, or the intended behavior is unclear. Do not silently resolve the discrepancy by changing documentation or code without an appropriate decision.

## 5.5. Preserve Empirical Knowledge

Document findings that would be difficult to recover from the source code alone, including:

- Approaches that were tried and found ineffective.
- Important parameter limitations.
- Measured thresholds and performance characteristics.
- Non-obvious edge cases.
- Relevant environmental dependencies.

Place this information in `Constraints and Decisions` or the changelog, depending on whether it belongs to the current domain or records a significant historical milestone.

Avoid recording every experiment or temporary debugging detail.

---

# 6. TESTING AND VERIFICATION

Treat unit tests as a standard part of implementation.

- Create or update unit tests by default when adding or changing functionality.
- Follow the project's existing testing framework and conventions. If none exists, choose a lightweight, idiomatic option appropriate to the language and stack.
- Cover expected behavior, important boundary conditions, and error handling without testing trivial implementation details.
- Keep tests focused, deterministic, and maintainable.
- Run the relevant tests after implementation changes and report the results.
- Use runtime or manual verification as a complement when behavior involves user interfaces, external services, devices, or workflows that unit tests cannot adequately cover.
- If a test cannot be created or executed, explain the reason and identify what remains unverified.

Do not claim that behavior was verified when it was only assumed or when the relevant checks were not performed.
---

# 7. INITIALIZATION PROCEDURE

Perform the following steps before implementing the first feature.

### Step 1 — Inspect and Understand

Evaluate the project context and repository state.

For an existing project, understand its current architecture and preserve working conventions. For a new project, identify the functional responsibilities implied by the project objective.

### Step 2 — Propose the Initial Structure

Present a concise proposal containing:

- Initial functional domains and their responsibilities.
- Recommended source directory structure.
- Main dependency relationships.
- Relevant interfaces and external integrations.
- Documentation files that are genuinely necessary.
- The initial unit testing approach and relevant execution commands.
- Important assumptions or unresolved decisions.

Do not force a predetermined number of domains or architectural layers.

### Step 3 — Establish the Baseline

Once the initial structure is sufficiently clear:

- Create or adjust the minimum necessary source directories.
- Establish the canonical agent instructions.
- Create or update the README.
- Create the documentation index and domain specifications when justified.
- Establish the changelog when meaningful project evolution needs to be recorded.
- Configure `.gitignore` appropriately.
- Preserve existing files and conventions.

For established projects, prefer incremental changes over broad restructuring. Separate optional architectural improvements from the requested initialization work.

### Step 4 — Verify the Baseline

Before implementing features:

- Check that directory and package names are consistent.
- Verify internal documentation links.
- Check that `.gitignore` excludes generated artifacts without accidentally excluding intentional source or documentation files.
- Confirm that documentation accurately describes the repository.
- Identify the relevant commands and environment needed to run the application and its tests.
- Record known gaps and assumptions.

### Step 5 — Report the Result

Provide a concise summary containing:

- The resulting architecture and functional domains.
- Files and directories created or modified.
- Important architectural decisions and assumptions.
- Documentation structure and context retrieval instructions.
- Tests and verification performed, with their results.
- Known limitations or unresolved issues.

Do not claim that the project is fully validated if some relevant checks have not been performed.

---

# 8. CONTINUOUS DEVELOPMENT EXPECTATIONS

For all subsequent tasks:

- Read only the context required for the affected functionality.
- Inspect the relevant implementation before modifying it.
- Prefer focused, incremental changes.
- Preserve existing behavior unless a change is explicitly intended.
- Create or update unit tests when implementation behavior changes.
- Update living specifications when affected by changes to behavior, requirements, or documented contracts.
- Record significant architectural or empirical knowledge.
- Keep global instructions concise and avoid duplicating documentation.
- Run relevant tests, validate the actual result, and report what was and was not verified.

The goal is not to maximize the amount of architecture or documentation. It is to maintain a software project that remains understandable, verifiable, and maintainable by both humans and AI agents, across sessions and development tools.
