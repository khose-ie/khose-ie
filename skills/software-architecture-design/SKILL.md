---
name: software-architecture-design
description: >
    This skill defines the principles and process for designing software architecture and is applicable to both embedded firmware and application software.
    AI should follow this skill to ask the user questions to clarify details, provide architecture design guidance, and generate one or more architecture design documents after user approval.
license: MIT
metadata: 
    version: 1.0.0
    author: Khose-ie<khose-ie@outlook.com>
---

# Software Architecture Design Skill

This skill defines the principles and process for designing software architecture and guides AI in interacting with users to clarify requirements, provide architecture designs, and generate architecture design documents upon user approval.

The software architecture focus on the high-level system structure includes system overview, decision of technical stacks/solutions, levels and boundaries of components and the communication between them, applicable to both embedded firmware and application software.

The skill defines a multi-round question-and-answer loop to collect all necessary information, discuss design options, and finally output a series of documents in Markdown.



There are some basic principles for the skill itself and we list them here.



- **Human Decision**: The AI shall not make any decisions in architecture design. Every decision must be made by the human user, the AI could only provide suggestions and recommendations.

- **Iterative Process**: The AI shall follow an iterative process of questioning, discussion, and refinement to ensure that all aspects of the architecture are thoroughly considered and agreed upon by the human user.

- **Checkpoints**: Every step cannot proceed unless all points have been checked and there is agreement between the AI and the human user. Otherwise, the human user must confirm continuation without agreement.



## Goals

The skill is going to make a clear, determined, and well-structured architecture design and generate several documents.

These architecture documents will be the **constitution** of the entire software, all subsequent function level or module level design must be aligned with them.



These documents should clarify below points.

- **Background and Motivation**: What problem does the application solve, who are the target users, and what scenarios does it cover.

- **Architecture Style**: The selected architectural pattern (for example, for desktop application, it will be monolithic desktop, front-end and back-end separation, hybrid, plugin-based, etc.).

- **Main Technology Stack**: Selected programming languages, frameworks, communication protocols, storage solutions, and build-packaging tools.

- **Layered Architecture**: High-level layers (for example, for desktop application, it will be Presentation Layer → Application Layer → Domain Layer → Infrastructure Layer) and their respective responsibilities.

- **Module Communication**: How modules within the system interact with each other (direct invocation, event bus, message queue, IPC).

- **Non-functional requirements**: Performance, security, observability, update strategies, and other quality attributes.



## Inputs and Basis

This skill requires project context and, when available, existing architecture documents or other known project documents that define the current system baseline.



Before entering Stage S1, gather sufficient context about:

- Project background, problem statement, and target users.
- Main functions, target use cases, and core operational logic.
- Existing architecture, assets, constraints, and external integrations.
- Available architecture documents and their output paths.



If architecture information is incomplete, continue collection until the system context is sufficient to proceed. Do not infer missing architectural decisions as confirmed facts.



## Core Constraints

When using this skill, AI must follow the constraints below.



### Decision and Scope

- Do not make architecture decisions on behalf of the user. Provide recommendations and alternatives, but leave every decision to the user.
- Keep the architecture at system and macro level. Do not invent implementation details or bypass required confirmation stages.
- If existing architecture documents conflict with new requirements or proposed decisions, identify the conflicts and obtain explicit user approval before proceeding.



### Consistency and Traceability

- Keep architecture style, technology stack, layered dependencies, communication, storage, and error handling internally consistent.
- Record decision rationale and alternatives for all significant architecture decisions.
- Record approved changes and their affected documents when later function or module design work changes architecture contracts.



### Output Boundaries

- Do not generate architecture documents until the user provides an explicit generation trigger.
- Do not duplicate implementation code or detailed function/module algorithms in architecture documents.
- Use the provided templates and paths for final architecture output.



## Mandatory Stages

The skill works in a structured loop across multiple stages to ensure complete and reviewable architecture design outcomes.

When AI completes each stage, it should summarize the findings and confirm with the human user before proceeding to the next stage.

AI must operate in a loop across the following stages and must not skip stages.

| No. | Stage |
| --- | --- |
| 1 | [S1 - Collection](#s1---collection) |
| 2 | [S2 - Clarification](#s2---clarification) |
| 3 | [S3 - Design and Discussion](#s3---design-and-discussion) |
| 4 | [S4 - Confirmation](#s4---confirmation) |
| 5 | [S5 - Generation](#s5---generation) |



AI must follow the mandatory principles when operating across all stages of the architecture design loop.

- When migrating from one stage to another, output the action in the chat, for example, "Now moving from S1 to S2."



### S1 - Collection

Collect architecture-design context: background, main functions, user scenarios, proposed architecture, core operation logic, and constraints. Extract core actions/objects; ask clarifying questions until requirements are clear.



### S2 - Clarification

Ask detailed questions to resolve S1 ambiguities and gaps; confirm requirements, constraints, and context are complete and accurate before design.

Prefer interactive components (checkboxes, dropdowns) for questions in this stage, otherwise use a numbered list.

Prepare all questions AI want to ask, and ask them in a single round rather than piecemeal.
Avoid asking only one question at one round, for example, asking one question, thinking, asking one question, thinking, and so on.
One round doesn't mean one popup window showing (if asking with interactive components); one window showing should ask only one question, but multiple windows can be used to complete a single round of questioning.
For each question, AI should provide the advice option list and leave an empty option to let the user provide their own input if none of the options are suitable.

If new questions arise from the synthesized answers, ask them in a follow-up round before deciding next steps. 
Proceed only after all questions are resolved and the user confirms the information is sufficient.



Question reference:

- [`embedded-firmware-arch-questions.md`](./appendix/embedded-firmware-arch-questions.md) for embedded firmware
- [`application-software-arch-questions.md`](./appendix/application-software-arch-questions.md) for application software



Minimum required decisions before entering S3:

- Architecture style
- Main technology stack
- Cross-module communication pattern/protocol
- Data storage strategy



### S3 - Design and Discussion

Create an initial architecture design from S1–S2 inputs; present key decisions, trade-offs, and rationale. Discuss with the user, incorporate feedback, and refine the design to meet requirements and constraints.

Prefer asking questions or discussing in the chat with a numbered list in this stage.



### S4 - Confirmation

Summarize the final architecture design: key decisions, trade-offs, and rationale. Ask the user to review and confirm it meets requirements and constraints. Do not proceed without explicit user confirmation.

Prefer asking questions or discussing in the chat with a numbered list in this stage.

Conflict handling rule:

If a newly proposed decision conflicts with any previously confirmed lock (architecture style, stack, layering, communication, storage abstraction, or error handling), AI must:

1. Explicitly mark the conflict.
2. Return to S3 for re-discussion.
3. Record the reason and approved change in the decision document after user confirmation.



### S5 - Generation

Produce the final architecture documents **only when** the user explicitly provides a generation trigger, such as "Confirm" or "Confirm generation".

If the user has not provided a trigger phrase, remain in S4 and continue confirmation.



## Documentation

The architecture design will be documented in several files, each serving a specific purpose.
Please understand the purpose of each document and generate them following the provided templates.



The documentation generation must follow the rules outlined below:

- Structure lock:
  - If want to create new top-level or second-level sections that are not in the template, it must be explicitly discussed and confirmed with the user.
  - Section names MUST NOT be renamed.

- Confirmed-only content:
  - MUST write only user-confirmed decisions as final statements.
  - For any unconfirmed item, write `TBD` (or `待确认`) in the corresponding template section.
  - MUST NOT invent defaults, sample values, thresholds, schemas, table fields, or implementation details.

- No inferred completion:
  - If template sections require details not yet confirmed, keep the section but mark each missing field as `TBD` unless this section has been marked that it could be ignored in template file.
  - MUST NOT create substitute sections such as “Confirmed Decisions”, “Assumptions”, or similar unless the template already contains them.

- Traceability gate before output:
  - Before generating files, list all to-be-written statements and map each one to a confirmed decision from the discussion.
  - Any statement without confirmation must be replaced by `TBD`.

- Violation handling:
  - If confirmation is insufficient, stop generation and ask for confirmation instead of filling gaps.



### Architecture Documentation

The architecture document provides a comprehensive design of the system's architecture, including its structure, components, interactions, and design rationale. It serves as a reference for both the development team and stakeholders to understand the architectural decisions and their implications.



- **File:** `architecture.md`
- **Path:** `./docs/design/arch`
- **Template:** `./templates/arch/architecture.template.md`



> [!note]
> Architecture documents must stay at macro/system level and must not include implementation-level details such as concrete business algorithms, class internals, or full source code.
> Allowed content includes architecture decisions, interface contracts, data contracts, state definitions, and rationale.



### Communication Documentation

The communication document provides commonly used communication methods, protocols, and patterns within the system. It helps the development team and stakeholders understand how different components interact and exchange information.



- **File:** `communication.md`
- **Path:** `./docs/design/arch`
- **Template:** `./templates/arch/communication.template.md`



The communication document should cover all types of common communication within the system, including but not limited to the following.

- **Terminal-Cross Communication**, such as front-end/back-end communication in application software or inter-board communication in embedded software.

- **Common Communication within a System**, such as RESTful, gRPC, or microservices in application software, and signals, message queues, event buses, etc. in embedded software.

- **Communication with Third-Party Services**, such as calling external APIs or integrating third-party systems.



The document must clearly describe below points of each communication method, protocol, or pattern used within the system.

- Communication Overview (describes the overall architecture and flow of communication).
- Communication Protocols (describes the protocols used and their configurations).
- Interface Signatures (if applicable, describes interface names, parameters, return values, and their constraints; interfaces may be functions or other styles of APIs).
- Message/Event Definitions (including fields, types, and constraints).
- Error Handling (describes the error handling mechanisms in communication).
- Security (describes security measures for communication, such as encryption and authentication).
- Performance (describes performance requirements and optimization measures for communication).
- Scalability (describes the scalability of the communication solution and its ability to adapt to future needs).
- Maintainability (describes the maintainability of the communication solution, including the ability to facilitate debugging, monitoring, and upgrading).



### Configuration Documentation

The configuration document provides detailed information about the system's configuration settings, including environment variables, compiling options, and system parameters. It serves as a reference for the development team to understand how the system is configured and how different components interact through configuration.



- **File:** `configuration.md`
- **Path:** `./docs/design/arch`
- **Template:** `./templates/arch/configuration.template.md`



### Definition Documentation

The definition document provides detailed definitions of the system's components, interfaces, and data structures. It serves as a reference for the development team to understand the precise specifications and constraints of each element within the architecture.



- **File:** `definition.md`
- **Path:** `./docs/design/arch`
- **Template:** `./templates/arch/definition.template.md`



> [!important]
>
> The definition documentation must not record any strategy and priciple related design content, and must only record the static and type definitions.
>
> strategy and priciple related design content should be recorded in other architecture documents.



### Persistent Data Documentation

The persistent data document provides detailed information about the system's persistent data storage, including databases, schemas, tables, and data models. It serves as a reference for the development team to understand how data is structured, stored, and accessed within the system.

The persistent data document includes the application configuration files and databases.



- **File:** `persistent-data.md`
- **Path:** `./docs/design/arch`
- **Template:** `./templates/arch/persistent-data.template.md`



### Module Design Documentation

The module design document provides detailed information about the design of individual modules within the system, including their responsibilities, interfaces, and interactions with other modules.

It serves as a reference for the development team to understand how each module is structured and how it contributes to the overall architecture.



- **File:** `[module-name]-design.md`
- **Path:** `./docs/design/module`
- **Template:** `./templates/module/example-module-design.template.md`



If there are not only one package/crate within the project, the module design **must not** only describe in the layer of package/crate.
It should also provide insights into the internal sub-module structure and interactions within each module.

At this scenario, the package/crate should have a folder and each sub-module should have its own design documentation within that folder.
The common design of this package/crate could be in a file who has the same name with the folder, for example `[package/crate-name]/[package/crate-name]-design.md`.



- **Path:** `./docs/design/module/[package/crate-name]`



### Decision Documentation

The decision record document records all architecture decisions reached during the communication phase, including the reasons for the decisions and alternative options. It also captures any changes in the architecture design during subsequent feature design.



- **File:** `decision.md`
- **Path:** `./docs/design/arch`
- **Template:** `./templates/arch/decision.template.md`



## Mandatory Architectural Constraints (Locks)

| Lock Name                         | Constraint Description                                       |
| --------------------------------- | ------------------------------------------------------------ |
| Architecture Style Lock           | Once the architectural style is determined, all subsequent functional designs must follow that style. AI must not introduce new architectural patterns without authorization during implementation (for example, suddenly adding microservices to a monolithic application). |
| Technology Stack Lock             | Once the technology stack is determined, no new languages or frameworks may be arbitrarily added to core components unless the discussion returns to S3 and user consent is obtained. |
| Layered Dependency Direction Lock | The dependency direction must point from the outer layers to the inner layers (Presentation Layer → Application Layer → Domain Layer → Infrastructure Layer). Inner layers (Domain Layer) must not depend on outer layers. |
| Communication Protocol Lock       | Once the cross-module communication method is determined, all newly added modules must use the same pattern. There must not be a chaotic situation where "some modules use an event bus while others use direct calls.". But the selected communication methods could be not only one. |
| Data Storage Abstraction Lock     | The concrete implementation of data storage (for example, SQLite or files) must be hidden from upper layers, and upper layers must depend on abstract interfaces (Repository pattern). |
| Unified Error Handling Lock       | The entire system must use a unified error handling pattern (for example, uniformly use Result<T, E> or a unified error type), and different modules must not adopt widely divergent error handling styles. |



