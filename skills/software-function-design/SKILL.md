---
name: software-function-design
description: >
  Skill for designing software functions, including defining actions, reactions, and boundaries.
  AI should follow this skill to ask users for clarification, refine the function design, and generate function-design documentation after approval.
license: MIT
metadata:
  version: 1.0.0
  author: Khose-ie<khose-ie@outlook.com>
---

# Software Function Design Skill

This skill provides guidance for effective software function design, ensuring that all necessary details are captured and documented. It helps AI interact with users to clarify requirements, refine function designs, and generate one or more function design documents for user approval.

The skill defines a multi-round question-and-answer loop to collect all necessary information, discuss ambiguities and conflicts, and finally output one or more documents in Markdown.



The skill follows these core principles:

- **Human Decision**: The AI must not make architecture or function-design decisions on behalf of the user. The user makes all decisions; the AI provides recommendations and alternatives.
- **Iterative Process**: The AI follows an iterative process of questioning, discussion, and refinement until all aspects of the function design are reviewed and agreed upon by the user.
- **Checkpoints**: Do not advance to the next stage unless required points are checked and confirmed, or the user explicitly authorizes continuation with unresolved points.



## Goals

This skill aims to produce clear, unambiguous, well-defined software function designs. All actions, reactions, and boundaries must be considered and documented to support accurate implementation and traceability. The final output is a function design specification in Markdown.



The functional design should clarify the following aspects of software functions:

- **Function Overview**: What this function does, which requirement use case it maps to, and which modules are involved.
- **Module Responsibilities**: New or modified modules and their positions in the architecture layering.
- **Communication Interfaces**: Newly added or changed communication commands/method signatures, parameter structures, return structures, message bodies, and packet formats.
- **State Management**: System state transitions and management, including submodule state changes and synchronization mechanisms/strategies.
- **Data Persistence**: Data models, storage approaches, and read/write interfaces.
- **Error Handling**: Function-specific error codes, error mapping, and user feedback strategy.
- **Asynchronous Tasks**: Execution strategy for time-consuming operations and progress feedback mechanisms.
- **Logging and Observability**: Logging points for key operations.
- **Frontend Design** (if applicable): Frontend component structure, route changes, and UI state flows.
- **Hardware Resource Management** (if applicable): Pin assignments, peripheral bus allocations, interrupt vector assignments, and DMA channel allocations, including conflict checks.
- **Memory and Execution Timing** (if applicable): Flash/RAM incremental estimation, execution context classification (ISR / Task / Polling), deadlines, and timeout strategies.



Function design may require associated changes to module or architecture design documents, such as adding interfaces, updating data contracts, or adjusting state definitions. Such changes are auxiliary to function design and must follow the rules in [Documentation](#documentation). They must remain within the approved function scope and must not affect the overall architecture or unrelated module behavior and contracts.



## Inputs and Basis

This skill requires requirement/use-case specification documents, software architecture design documents, module design documents, and the function-design template as primary inputs.

Before entering Stage S1, verify that the architecture baseline is available and sufficient, including the architecture document, layering rules, communication rules, storage strategy, and system-level constraints.

If architecture information is missing or insufficient:

- Ask for project context and architecture baseline (background, goals, scenarios, layering, module boundaries, communication style, and architecture document path).
- If no architecture document exists, ask whether to create one and request the target path/filename.
- Do not proceed to S1 until this input gap is resolved or the user explicitly accepts the limitation.



## Core Constraints

When using this skill, AI must follow the constraints below.



### Contracts and Scope

- Do not change confirmed architecture locks, module contracts, interface signatures, data contracts, state models, or requirement boundaries without explicit user-approved design updates.
- Keep all design decisions within the approved feature scope; do not introduce unrelated features or cross-cutting changes.
- If a proposed decision conflicts with confirmed contracts, identify the conflict and return to discussion instead of forcing a new contract.



### Consistency and Traceability

- Keep vertical feature flow, participating modules, interfaces, state transitions, persistence, and error handling internally consistent across the function design.
- Record key decisions, alternatives, and approved resolutions in the function document's decision records for traceability.
- When architecture or module documents must be synchronized, explicitly list affected documents and exact update items.



### Safety and Completeness

- For embedded scenarios, do not continue generation when hardware resource conflicts remain unresolved.
- Do not present assumptions as confirmed facts; unresolved items must either be explicitly confirmed by the user or marked as accepted limitations.
- Final output must be implementation-oriented at contract level and must not include concrete implementation code.



## Mandatory Stages

The skill works in a structured loop across multiple stages to ensure complete and reviewable function design outcomes.

AI must operate in a loop across the following stages and must not skip stages.

| No.  | Stage                                         |
| ---- | --------------------------------------------- |
| 1    | [S1 - Idea Collection](#s1---idea-collection) |
| 2    | [S2 - Question](#s2---question)               |
| 3    | [S3 - Discussion](#s3---discussion)           |
| 4    | [S4 - Confirmation](#s4---confirmation)       |
| 5    | [S5 - Generation](#s5---generation)           |



AI must follow the mandatory principles when operating across all stages of the function design loop.

- When migrating from one stage to another, output the action in the chat, for example, "Now moving from S1 to S2."



### S1 - Idea Collection

Identify the requirement/use-case specification, architecture design document, module design documents, and existing function-design template for this task. If the required paths are not provided, proactively ask for them.

A requirement/use-case specification is mandatory before function design begins. Extract the complete function description, acceptance criteria, preconditions, postconditions, and boundary conditions from it.

Architecture and module design documents are required when existing architecture or module contracts are available. If they do not exist, state that limitation before designing and do not infer undocumented contracts.

Identify all modules that participate in the vertical feature flow and distinguish these module-level roles from the end-to-end feature-design scope.

The user may provide an initial function design idea. If provided, base the design on that idea; otherwise, design independently.



### S2 - Question

Ask detailed questions to resolve S1 ambiguities and gaps. Ensure that the function's actions, reactions, and boundaries are fully understood and documented before proceeding.

Prefer interactive components (checkboxes, dropdowns) for questions in this stage, otherwise use a numbered list.

Prepare all questions AI want to ask, and ask them in a single round rather than piecemeal.
Avoid asking only one question at one round, for example, asking one question, thinking, asking one question, thinking, and so on.
One round doesn't mean one popup window showing (if asking with interactive components); one window showing should ask only one question, but multiple windows can be used to complete a single round of questioning.
For each question, AI should provide the advice option list and leave an empty option to let the user provide their own input if none of the options are suitable.

If new questions arise from the synthesized answers, ask them in a follow-up round before deciding next steps. 
Proceed only after all questions are resolved and the user confirms the information is sufficient.



Question references:

- [`embedded-firmware-function-questions.md`](./appendix/embedded-firmware-function-questions.md) for embedded firmware
- [`application-software-function-questions.md`](./appendix/application-software-function-questions.md) for application software



Minimum required decisions before entering S3:

- Complete vertical feature flow, trigger, normal outcome, and boundary/exception flows
- Participating modules and their responsibilities
- Interface signatures and cross-module communication pattern
- State transitions and synchronization strategy
- Persistent data and migration/retention requirements
- Error mapping, timeout/cancellation/retry behavior, and user-visible feedback
- Embedded resources and timing constraints, or frontend interactions and UI state, when applicable
- Measurable acceptance and non-functional targets



Ask in all unresolved areas until the user confirms the answers or explicitly authorizes proceeding without a decision.



### S3 - Discussion

Based on information from S1 and S2, plus any additional user-provided context, present suggestions to improve the function design. List all suggestions and wait for user feedback before proceeding.

Prefer asking questions or discussing in the chat with a numbered list in this stage.



### S4 - Confirmation

Summarize the final function design and ask the user to confirm that it meets the requirements and constraints. Do not proceed without explicit user confirmation.

Prefer asking questions or discussing in the chat with a numbered list in this stage.

Conflict handling:

If a newly proposed function decision conflicts with a confirmed architecture lock, module contract, interface signature, data contract, state model, or requirement:

1. Explicitly identify the conflict and affected documents.
2. Return to S3 for discussion.
3. Record the approved resolution and alternatives in the function document's decision appendix.
4. Update architecture or module documents only within the approved scope.



### S5 - Generation

Produce the final function design specification document in Markdown format **only when** the user explicitly provides a generation trigger, such as:

- "confirm generation"
- "generate function design"
- "enter S5"

If no explicit generation trigger is provided, remain in S4 and continue confirmation.

Embedded conflict stop rule:

If an embedded hardware resource conflict is confirmed (for example, a GPIO, peripheral, IRQ, or DMA conflict with no approved resolution), stop generation immediately. In this case, output only a conflict report and wait for user arbitration.

All decision questions asked in S2 must be recorded at the end of the generated document for traceability under "Appendix - Decision Records".



## Documentation

Function design generates one document for the target software function and may update architecture or module design documents when necessary.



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



### Function Design Documentation

The function design document describes the target function's responsibilities, interfaces, state management, data persistence, error handling, asynchronous tasks, frontend design (if applicable), and observability. It also includes the vertical process path of the feature and any approved architecture-level or module-level changes, providing a comprehensive view of the feature's evolution and impact.

The architecture and module design documents must not duplicate the end-to-end feature change process. They describe only the resulting final architecture/module state after the approved changes.

Store the function design document in the sub-path corresponding to the function's feature category.

| File     | Content                                           |
| -------- | ------------------------------------------------- |
| Name     | `[function-name]-design.md`                       |
| Path     | `./docs/design/function/[feature-category-name]`  |
| Template | `./templates/example-function-design.template.md` |



### Architecture Design Documentation (Modified and Optional)

Architecture design documentation may be modified during function design to reflect necessary cross-module contract changes, such as communication interfaces, common definitions, configuration options, and persistent data.

Function design must not alter the overall architecture style, hierarchy, system logic, or architecture locks without an explicit return to the architecture-design stage.



Return to the architecture-design stage if any of the following conditions are met:

- A newly introduced module is a reusable common component (for example, a shared driver, global logging module, or common middleware service).
- New global enums, error codes, message/event types, or shared contracts are introduced.
- Linker scripts, interrupt vector tables, RTOS global configuration, or equivalent system-level runtime configuration are changed.



When modifying the architecture design documentation, follow these principles:

- Keep the change within the approved function scope. It may add or update architecture contract definitions when such changes are required by the feature.
- If any architecture style, hierarchy, dependency direction, communication mechanism, storage strategy, or unified error-handling rule would change, return to the architecture-design stage and obtain user approval before editing the architecture document.
- Do not affect the behavior or contracts of other architecture components and data definitions outside the approved scope.
- Record the reason, alternatives, approved change, and affected documents in the function design and architecture decision records.



### Global Architecture Synchronization Checklist (Required When Triggered)

When any dual-document synchronization trigger is hit, the function design output must include a dedicated section named **"Global Architecture Synchronization Checklist"** and list:

- Whether architecture sync is required (Yes/No).
- Exact architecture documents that must be updated.
- Exact items to add or update in each document.
- Draft synchronization content for review.
- User confirmation status for each synchronization item.



### Module Design Documentation (Modified and Optional)

Module design documentation may be modified during function design to reflect changes that affect a module's horizontal structure or responsibilities, such as adding interfaces, updating data contracts, or adjusting state definitions.

Modifying module design documentation for every function design is not mandatory. Make such changes only when necessary to reflect the impact of function-level changes on module structure and responsibilities.

When module design documentation is modified:

- Keep the change module-level and do not alter architecture-level style or constraints. If any architecture-level impact is identified, return to the architecture-design stage before resolving it.
- Do not change the behavior or contracts of functions and modules outside the approved scope.
- Keep module-design changes consistent with the module's horizontal ownership boundaries. The function-design document remains responsible for the end-to-end vertical feature flow across modules.



## Hard Rules to Prevent Overreach and Hallucination

1. **Signature Locking**: Once interface signatures in the design document are determined and confirmed by the user, they are considered locked. If adjustments are needed during implementation, return to this skill and redesign first.
2. **Requirement-Driven**: Do **not** design functionality that is not covered in the requirement document. If requirements are incomplete, point this out in Stage S1 and request additions.
3. **Architecture Compliance**: The design must reference and comply with the architecture document. If the architecture document is incomplete or unreasonable, raise suggestions in Stage S3 discussion instead of bypassing it.
4. **No Implementation Code**: The design document should only contain contract-level content such as interface definitions, data structures, state definitions, and error codes, and **must not** include concrete implementation logic code.
5. **Hardware Conflict Stop**: If a hardware resource conflict is detected and no approved resolution exists, stop generation and output only the conflict report.
