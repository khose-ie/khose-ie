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

This skill provides guidance on how to effectively design software functions, ensuring that all necessary details are captured and documented. It helps AI to interact with users to clarify function requirements, produce detailed function specifications, and generate multiple function specification documents for user approval.

This skill defines a multi-round question-and-answer loop to collect all necessary information, discuss ambiguities and conflicts, and finally output one or more documents in Markdown.



There are some basic principles for the skill itself and we list them here.

- **Human Decision**: The AI shall not make architecture or function-design decisions on behalf of the user. The user makes every decision; the AI may provide recommendations and alternatives.

- **Iterative Process**: The AI shall follow an iterative process of questioning, discussion, and refinement until all aspects of the function design have been reviewed and agreed upon by the human user.

- **Checkpoints**: Do not advance to the next stage unless the required points have been checked and confirmed. The AI may advance only after explicit user confirmation, or when the user explicitly authorizes continuation despite unresolved points.



## Goals

The goal of this skill is to design software functions that are clear, unambiguous, well-defined, and thoughtfully specified. It aims to ensure that all actions, reactions, and boundaries of the functions are thoroughly considered and documented, facilitating accurate implementation and traceability.
It also aims to generate a function design specification document in Markdown format.



The functional design should clarify the following aspects of software functions.

- **Function Overview**: What this function does, which requirement use case it maps to, and which modules are involved.
- **Module Responsibilities**: New/modified modules and their positions in the architecture layering.
- **Communication Interfaces**: Newly added or changed communication commands/method signatures, parameter structures, return structures, message bodies, and packet formats.
- **State Management**: System state transitions and management, including submodule state changes and synchronization mechanisms/strategies.
- **Data Persistence**: Data models, storage approaches, and read/write interfaces.
- **Error Handling**: Function-specific error codes, error mapping, and user feedback strategy.
- **Asynchronous Tasks**: Execution strategy for time-consuming operations and progress feedback mechanisms.
- **Logging and Observability**: Logging points for key operations.

- **Frontend Design** (if applicable): Frontend component structure, route changes, and UI state flows.
- **Hardware Resource Management** (if applicable): Pin assignments, peripheral bus allocations, interrupt vector assignments, and DMA channel allocations, including conflict checks.
- **Memory and Execution Timing** (if applicable): Flash/RAM incremental estimation, execution context classification (ISR / Task / Polling), deadlines, and timeout strategies.



During function design, it may be necessary to make associated changes to module design documents or architecture design documents, such as adding interfaces, updating data contracts, or adjusting state definitions. These are auxiliary objectives of function design. However, modifying architecture and module design documents during the function design phase is subject to strict principles and constraints. Changes must follow the relevant specifications and remain limited to the scope required by the function design, without affecting the overall architecture or the behavior and contracts of other modules. For details, refer to the relevant rules in the [Documentation](#documentation) section.



## Mandatory Stages

You must operate in a loop across the following states and are forbidden from skipping states:



- **Stage S0: Architecture Backfill (Conditional)**

  Before entering S1, verify whether the architecture baseline is available and sufficient (architecture document, layering rules, communication rules, storage strategy, and system-level constraints).
  If architecture information is missing or insufficient, enter S0 first:
  - Ask for project context and architecture baseline (background, goals, scenarios, layering, module boundaries, communication style, and architecture document path).
  - If no architecture document exists, ask whether to create one and request the target path/filename.
  - Do not proceed to S1 until S0 is resolved or the user explicitly accepts the limitation.



- **Stage S1: Idea Collection**

  Receive the user input and identify the requirement/use-case specification document, architecture design document, module design document, and existing function-design template for this task.
  If the user does not provide the required document paths, proactively ask for them.
  A requirement/use-case specification document is mandatory before function design begins. Extract the complete function description, acceptance criteria, preconditions, postconditions, and boundary conditions from that document.
  Architecture and module design documents are required when existing architecture or module contracts are available. If they do not exist, state that limitation before designing and do not infer undocumented architecture or module contracts.
  Identify all modules that participate in the vertical feature flow and distinguish these module-level roles from the end-to-end feature-design scope.
  The user may provide an initial design idea for the function. If provided, the AI should design based on the user's idea; if not, the AI is expected to design independently.



- **Stage S2: Question**

  Ask detailed questions to resolve S1 ambiguities and gaps; ensure that all aspects of the function's actions, reactions, and boundaries are fully understood and documented before proceeding.

  Prefer interactive components (checkboxes, dropdowns), else a numbered list. 
  Proceed only after all questions are resolved and the user confirms the information is sufficient.

  Question Reference: 
  [`embedded-firmware-function-questions.md`](./appendix/embedded-firmware-function-questions.md) for embedded firmware; 
  [`application-software-function-questions.md`](./appendix/application-software-function-questions.md) for application software.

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



- **Stage S3: Discussion**

  Based on the information from S1 and S2, and any additional data provided by the user, present your opinions and suggestions to improve the function design. List all your suggestions and wait for the user's feedback before proceeding.




- **Stage S4: Confirmation**

  Summarize the final function design and ask the user to review and confirm it meets the requirements and constraints. Do not proceed without explicit user confirmation.

  Conflict handling rule:
  If a newly proposed function decision conflicts with a confirmed architecture lock, module contract, interface signature, data contract, state model, or requirement:
  1. Explicitly identify the conflict and the affected documents,
  2. Return to S3 for re-discussion,
  3. Record the approved resolution and alternatives in the function document decision appendix,
  4. Update architecture or module documents only within the approved scope.




- **Stage S5: Generation**

  Produce the final function design specification document in Markdown format **only when** the user explicitly provides a generation trigger, such as:
  - "confirm generation"
  - "generate function design"
  - "enter S5"

  If no explicit generation trigger is provided, remain in S4 and continue confirmation.

  Embedded conflict stop rule:
  If an embedded hardware resource conflict is confirmed (for example GPIO/peripheral/IRQ/DMA conflict with no approved resolution), generation must stop immediately.
  In this case, output only a conflict report and wait for user arbitration.

  All decision questions asked in S2 shall be recorded at the end of the generated document for traceability under "Appendix - Decision Records".



## Documentation

The function design generates function design documentation for individual software functions and changes the system architecture documents or module-level documents as needed.



### Function Design Documentation

The function design documentation provides detailed information about the design of individual software functions, including their responsibilities, interfaces, state management, data persistence, error handling, asynchronous tasks, front-end design (if applicable), and observability.



The function design documentation includes the vertical process path of the feature and the approved changes made to architecture-level or module-level design, providing a comprehensive view of the feature's evolution and impact on the system.

The architecture and module design documents must not duplicate the end-to-end feature-change process. They describe only the resulting final architecture/module state after the approved changes.

The function design documentation should be put in the sub path which corresponds to the feature category of the function.




- **File:** `[function-name]-design.md`
- **Path:** `./docs/design/function/[feature-category-name]`
- **Template:** `./templates/example-function-design.template.md`



## Architecture Design Documentation (Modified and Optional)

The architecture design documentation may be modified during function design to reflect necessary cross-module contract changes, such as communication interfaces, common definitions, configuration options, and persistent data.

Within function design, it should not alter overall architecture style, architecture hierarchy, system logic, or architecture locks without an explicit return to the architecture-design stage.

Must back to the architecture-design stage if any of the following conditions are met:
- A newly introduced module is a reusable common component (for example shared driver, global logging module, or common middleware service).
- New global enums, error codes, message/event types, or shared contracts are introduced.
- Linker scripts, interrupt vector tables, RTOS global configuration, or equivalent system-level runtime configuration are changed.



When modifying the architecture design documentation, the following principles should be followed:

- The change must remain within the approved function scope. It may add or update architecture contract definitions when such changes are required by the feature.
- If any architecture style, hierarchy, dependency direction, communication mechanism, storage strategy, or unified error-handling rule would change, return to the architecture-design stage and obtain user approval before editing the architecture document.
- The changes should not affect the behavior and contracts of other architecture components and data definitions that are not within the scope of the modification.
- Record the reason, alternatives, approved change, and affected documents in the function design and architecture decision records.



### Global Architecture Synchronization Checklist (Required When Triggered)

When any dual-document synchronization trigger is hit, the function design output must include a dedicated section named **"Global Architecture Synchronization Checklist"** and list:
- Whether architecture sync is required (Yes/No).
- Exact architecture documents that must be updated.
- Exact items to add/update in each document.
- Draft synchronization content for review.
- User confirmation status for each sync item.



### Module Design Documentation (Modified and Optional)

The module design documentation may be modified during the function design process to reflect changes that affect a module's horizontal structure or responsibilities, such as adding interfaces, updating data contracts, or adjusting state definitions.

It is not mandatory to modify the module design documentation for every function design. Only make changes when necessary to accurately reflect the impact of function-level changes on the module's structure and responsibilities.



When module design documentation is modified, the following principles apply:

- Keep the change module-level and do not alter architecture-level style or constraints. If any architecture-level impact is identified, return to the architecture-design stage before resolving it.
- Do not change the behavior or contracts of functions and modules that are outside the approved scope.
- Keep module-design changes consistent with the module's horizontal ownership boundaries. The function-design document remains responsible for the end-to-end vertical feature flow across modules.



## Hard Rules to Prevent Overreach and Hallucination

1. **Signature Locking**: Once interface signatures in the design document are determined and confirmed by the user, they are considered locked. If adjustments are needed during implementation, return to this Skill and redesign first.
2. **Requirement-Driven**: Do **not** design functionality that is not covered in the requirement document. If requirements are incomplete, point this out in Stage S1 and request additions.
3. **Architecture Compliance**: The design must reference and comply with the architecture document. If the architecture document is incomplete or unreasonable, raise suggestions in Stage S3 discussion instead of bypassing it.
4. **No Implementation Code**: The design document should only contain contract-level content such as interface definitions, data structures, state definitions, and error codes, and **must not** include concrete implementation logic code.
5. **Hardware Conflict Stop**: If a hardware resource conflict is detected and no approved resolution exists, stop generation and output only the conflict report.
