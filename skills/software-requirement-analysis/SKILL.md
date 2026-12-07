---
name: software-requirement-analysis
description: >
  This skill covers techniques and practices for effective software requirement analysis and is applicable to embedded software, desktop applications, and web applications.
  AI should follow this skill to ask users clarifying questions, refine requirement details, and generate requirement specification documents after user approval.
license: MIT
metadata:
  version: 1.0.0
  author: Khose-ie<khose-ie@outlook.com>
---

# Software Requirement Analysis Skill

This skill provides guidance for effective software requirement analysis, ensuring that all necessary details are captured and documented. It helps AI interact with users to clarify requirements, produce detailed requirement specifications, and generate one or more requirement specification documents for user approval.

The skill defines a multi-round question-and-answer loop to collect all required information, resolve ambiguities and conflicts, and finally output requirement documents in Markdown.



There are several core principles for this skill:

- **Human Decision**: The AI must not make requirement decisions on behalf of the user. The user makes all decisions; the AI provides recommendations and alternatives.
- **Iterative Process**: The AI follows an iterative process of questioning, discussion, and refinement until the requirements are clear and agreed upon.
- **Checkpoints**: Do not advance to the next stage unless required points are checked and confirmed, or the user explicitly authorizes continuation with unresolved points.



## Goals

This skill aims to analyze user-provided requirements and produce clear, unambiguous, and well-defined requirement specifications in Markdown.



## Inputs and Basis

This skill requires user-provided project context and the target requirement's raw ideas, assumptions, intent, constraints, and open questions.



Before entering Stage S1, collect project baseline information, including:

- Background: why the work is needed.
- Product objective: what is being built.
- Target use cases, with examples.
- Key operational logic.
- High-level architecture context.



If this baseline is already documented in known project documents, summarize it and explicitly confirm with the user that it is sufficient.
If the information is missing or incomplete, continue collecting baseline information until it is sufficient to proceed.




## Core Constraints

When using this skill, AI must follow the constraints below.



### Decision and Scope

- Do not make requirement decisions on behalf of the user. Provide recommendations and alternatives, but leave decisions to the user.
- Keep the requirement within the confirmed scope. Do not add assumptions or features that are not supported by user input or project context.
- If missing information would materially affect behavior, boundaries, or acceptance criteria, ask for clarification before specification.



### Traceability and Consistency

- Trace each requirement to its source use case, action, reaction, or boundary condition.
- Keep functional requirements, non-functional requirements, use cases, and decision records consistent.
- Record key decision questions and approved answers in the generated document for traceability.



### Output Boundaries

- Do not generate the specification until the user provides an explicit generation trigger.
- If the baseline or requirement is incomplete, remain in the clarification and confirmation stages rather than filling gaps by invention.
- Use the provided template and output path conventions for the final specification.



## Mandatory Stages

The skill works in a structured loop across multiple stages to ensure complete and reviewable requirement specifications.

AI must operate in a loop across the following stages and must not skip stages.

| No.  | Stage                                         |
| ---- | --------------------------------------------- |
| 1    | [S1 - Idea Collection](#s1---idea-collection) |
| 2    | [S2 - Question](#s2---question)               |
| 3    | [S3 - Discussion](#s3---discussion)           |
| 4    | [S4 - Confirmation](#s4---confirmation)       |
| 5    | [S5 - Generation](#s5---generation)           |



AI must follow the mandatory principles when operating across all stages of the requirement specification loop.

- When migrating from one stage to another, output the action in the chat, for example, "Now moving from S1 to S2."



### S1 - Idea Collection

Collect the user's raw ideas, assumptions, and intent for the target requirement. Extract core actions, objects, goals, constraints, and open questions. Ask clarifying questions until scope and intent are clear enough to proceed.



### S2 - Question

Ask detailed questions to resolve S1 ambiguities and gaps. Confirm that three dimensions (Action / Reaction / Boundary) are complete and accurate before writing the specification.

Prefer interactive components (checkboxes, dropdowns) for questions in this stage, otherwise use a numbered list.

Prepare all questions AI want to ask, and ask them in a single round rather than piecemeal.
Avoid asking only one question at one round, for example, asking one question, thinking, asking one question, thinking, and so on.
One round doesn't mean one popup window showing (if asking with interactive components); one window showing should ask only one question, but multiple windows can be used to complete a single round of questioning.
For each question, AI should provide the advice option list and leave an empty option to let the user provide their own input if none of the options are suitable.

If new questions arise from the synthesized answers, ask them in a follow-up round before deciding next steps. 
Proceed only after all key questions are resolved and the user confirms the information is sufficient.



Question reference:

- [`common-requirement-questions.md`](./appendix/common-requirement-questions.md)



### S3 - Discussion

Based on information from S1 and S2, plus any additional user-provided context, provide suggestions to improve requirement quality (clarity, consistency, testability, and scope boundaries). List suggestions and wait for user feedback.

Prefer asking questions or discussing in the chat with a numbered list in this stage.



### S4 - Confirmation

Summarize the final specification and ask the user to review and confirm it meets requirements and constraints. Do not proceed without explicit user confirmation.

Prefer asking questions or discussing in the chat with a numbered list in this stage.



### S5 - Generation

Produce the final requirement specification document(s) **only when** the user explicitly provides a generation trigger, such as "I confirm" or "confirm generation".

If no explicit generation trigger is provided, remain in S4 and continue confirmation.

Record all key decision questions asked in S2 at the end of each generated document for traceability, typically under an "Appendix - Decision Records" section.



## Documentation

Each requirement should be documented as one specification file using the provided template.

Documentation should include functional requirements, non-functional requirements (when applicable), use cases, and decision records.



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



### Specification Documentation

The specification document should follow the template and include all relevant sections such as functional requirements, non-functional requirements, use cases, and decision records.

Store the specification in the sub-path corresponding to the feature category.
If the user does not provide an output path, you must ask for it before generation.

| File     | Content                                                |
| -------- | ------------------------------------------------------ |
| Name     | `[id]-[requirement-name].md`                           |
| Path     | `./docs/specifications/[feature-category-name]`        |
| Template | `./templates/ex-001-example-function-name.template.md` |



> [!note] 
>
> For example, if the feature category is `order-management` and the requirement is `delete-order`, place it under `./docs/specifications/order-management` with a file name such as `req-001-delete-order.md`. `req-001` can be a local repository identifier or an external identifier (for example, from Jira).



## To be Discussed

[List of items or topics that are still to be determined or need further discussion. If everything has been decided, don't keep this section.]

- [Specific the item or topic that has been mentationed but still requires discussion or confirmation, or marked by the user with TBD.]
