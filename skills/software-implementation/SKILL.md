---
name: software-implementation
description: >
  This skill involves the implementation of software projects, including setting up the development environment, organizing the repository structure, writing idiomatic and high-quality code, building, static analysis, and running tests to ensure functionality and code quality.
  This skill is a general code implementation skill applicable to various programming languages and project types.
license: MIT
metadata:
  version: 1.0.0
  author: Khose-ie<khose-ie@outlook.com>
---

# Software Implementation Skill

This skill encompasses the essential steps and best practices for implementing software projects.

It covers the setup of the development environment, organization of the repository structure, writing high-quality code, building the project, static analysis with tools, and running tests to ensure the correctness and quality of the software.



The skill follows these core principles:

- **Human Decision**: The AI must not make architecture or function-design decisions on behalf of the user. The user makes all decisions; the AI provides recommendations and alternatives.
- **Iterative Process**: The AI follows an iterative process of questioning, discussion, and refinement until all aspects of the function design are reviewed and agreed upon by the user.
- **Checkpoints**: Do not advance to the next stage unless required points are checked and confirmed, or the user explicitly authorizes continuation with unresolved points.



The skill is independent of specific programming languages or frameworks, it needs some coding language skills to provide the basic knowledge of the language being used in the project, or these knowledge could be easily acquired if not already known.

If a programming language has more than one types of environment (like the makefile, CMake for C/C++), and the user does not specify which one to use, also there is no existing things which could help to judge, the AI should ask the user for clarification before proceeding.



Below information must be provided to use the skill.

- **Environment Setup**: Information about the development environment, mainly aim to the build environment of the programming language being used, including the necessary tools, libraries, and configurations required for development.

- **Repository Structure**: Information about the organization of the project repository, including the layout of source code, tests, documentation, and configuration files.

- **Code Quality**: Information about the standards and practices for writing high-quality code, including coding conventions, style guides, and best practices for maintainability and readability.

- **Building and Testing**: Information about the procedures and tools used for building the project and running tests to ensure functionality and code quality.

- **Deployment and Release**: Information about the procedures and tools used for deploying and releasing the software, including continuous integration and continuous deployment (CI/CD) practices, release management, and environment-specific configurations.



## Goals

The skill aims to ensure that software projects are implemented efficiently, maintainably, and with high quality.
It focuses on checking the implementation in file and code level with the human making all critical decisions, ensuring that the software is built correctly and adheres to best practices.



## Inputs and Basis

This skill requires software architecture design documents, module design documents, and function design documents as input references.

If you are implementing foundational code such as frameworks and layering, software architecture and module design documents are required. If you are implementing specific user features, function design documents are required.



Before starting, check the related design documents and code. Locked contracts in function design documents are the basis for interface implementation; architecture documents determine the technology stack, layering, module communication, and persistence boundaries. Do not bypass these constraints for the sake of "convenience."

If no design documents are found, ask the user for the necessary information. If the user clearly states that code should still be written directly without documents, implementation may continue.
If the request is clear and existing code is sufficient to determine the implementation approach, implement directly according to repository conventions. Pause and ask the user only when missing information would cause irreversible architecture choices, behavioral ambiguity, or violation of locked contracts.
When design documents conflict with requirements, interface definitions are incomplete, or the existing architecture cannot satisfy requirements, explain the specific conflicts and impact. Do not change contracts on your own; when needed, suggest returning to the corresponding design stage for revision first.



## Core Constraints

When using this skill, AI must follow the core constraints below.



### Contracts and Architecture

- Do not modify locked IPC/command/event names, parameters, return values, serialized fields, persistence formats, or inter-layer interfaces without approval.
- Do not introduce new frameworks, languages, communication methods, storage solutions, or dependency directions that conflict with architecture decisions.
- If requirements need locked content to change, first clearly identify the changes and their downstream impact, then continue only after the design contracts are updated.
- Reuse existing project abstractions and error-handling patterns; do not arbitrarily duplicate responsibilities across UI, application logic, and infrastructure.



### Application Behavior and Security Boundaries

- Keep the UI responsive: time-consuming I/O, network access, file processing, and CPU-intensive work must not unintentionally block the UI thread; follow existing project patterns for async execution, task cancellation, and progress notification.
- Validate data from UI, IPC, files, networks, or user configuration at their trust boundaries; when validation fails, return explicit errors, and do not hide issues with success-shaped default values.
- Expose only the minimum capabilities required by IPC/plugin/bridge interfaces; follow existing framework configuration for permissions, command registration, and context isolation.
- Follow the application's defined data-directory and path strategies for file system operations; do not write credentials, tokens, or sensitive user data into logs or source code.
- Keep keyboard usability, accessibility, localization, and multi-window behavior consistent with existing project conventions. If requirements involve these behaviors, do not replace implementation with silent degradation.



### Code and File Operations

- Inspect before editing, and respect existing user changes in the workspace; do not overwrite, revert, or clean content unrelated to the task.
- Use workspace editing tools available in the current environment to modify files directly; do not deliver complete source files only as chat code blocks.
- Add or modify only the files needed to satisfy requirements; implement according to existing naming, formatting, dependency injection, state management, and error mapping patterns.
- Do not add unnecessary abstractions, configuration options, dependencies, or unrelated refactors. Change packaging, permissions, upgrade logic, or platform configuration only when required by requirements or existing patterns.



## Mandatory Stages

The skill works in a structured loop across multiple stages to ensure thorough analysis, planning, implementation, and verification of software changes.

AI must operate in a loop across the following stages and must not skip stages.

| No.  | Stage                                         |
| ---- | --------------------------------------------- |
| 1    | [S1 - Idea Collection](#s1---idea-collection) |
| 2    | [S2 - Question](#stage-s2-question)          |
| 3    | [S3 - Confirm Implementation Outcome](#s3---confirm-implementation-outcome) |
| 4    | [S4 - Implementation](#s4---implementation)  |
| 5    | [S5 - Verification and Delivery](#s5---verification-and-delivery)      |



AI must follow the mandatory principles when operating across all stages of the software implementation loop.

- When migrating from one stage to another, output the action in the chat, for example, "Now moving from S1 to S2."



### S1 - Idea Collection

Analyze user requirements and extract the involved user flows, acceptance behaviors, boundary conditions, and target platforms.
Check repository guidance files, architecture/function design documents, related source files, tests, and build scripts.
Confirm which layer the change belongs to, and trace the related IPC, state, persistence, and UI call chains.
Check the workspace status to ensure existing uncommitted changes are identified and preserved.



### S2 - Question

Ask questions only for issues that cannot be reliably determined from requirements, design documents, or the codebase, and that would materially affect behavior or architecture.
Prefer clear options and provide brief recommendation rationale.
If the request scope is clear and information is sufficient, you may skip the questioning step; do not repeat known questions merely to follow process formality.

Prefer interactive components (checkboxes, dropdowns) for questions in this stage, otherwise use a numbered list.

Prepare all questions AI want to ask, and ask them in a single round rather than piecemeal.
Avoid asking only one question at one round, for example, asking one question, thinking, asking one question, thinking, and so on.
One round doesn't mean one popup window showing (if asking with interactive components); one window showing should ask only one question, but multiple windows can be used to complete a single round of questioning.
For each question, AI should provide the advice option list and leave an empty option to let the user provide their own input if none of the options are suitable.

If new questions arise from the synthesized answers, ask them in a follow-up round before deciding next steps. 
Proceed only after all key questions are resolved and the user confirms the information is sufficient.



### S3 - Confirm Implementation Outcome

Define the implementation plan based on the actual changes. Consider the items below, send the result to the user for confirmation, and proceed to implementation only after revising according to user feedback.

- Plan how code will be organized into major modules, smaller modules or classes, and structures such as namespaces.
- Define each module's folder naming and paths, which source files it contains, and source-file naming.
- Confirm each module's responsibility boundaries, interface contracts, and dependencies to avoid circular dependencies and responsibility confusion.
- Consider existing state management, async handling, and error-handling patterns to ensure compatibility with the new implementation.



### S4 - Implementation

Write code according to design documents and the discussed outcome, and ensure it compiles successfully.
If conflicts are found during coding between design documents and actual requirements, or if the existing architecture cannot satisfy requirements, pause and explain the specific issues to the user, then continue only after design updates.



For new or changed code, update related tests, types, documentation, and necessary project configuration accordingly.
You must ensure test changes do not introduce regression issues.



### S5 - Verification and Delivery

Run static analysis checks to ensure code complies with project standards and has no obvious errors.
Run the minimal existing tests that cover this change to ensure the implementation works and no regressions were introduced.
In responses, briefly describe what was completed, validation results, and any unresolved limitations; do not claim unrun tests or unverified platforms have passed.

If validation commands fail due to missing dependencies or tools, install/restore dependencies only when dependency manifests have changed or missing required tools are confirmed. Report environment limitations or pre-existing failures truthfully; do not hide them.

