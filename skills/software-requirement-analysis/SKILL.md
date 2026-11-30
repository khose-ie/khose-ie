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



## Mandatory Stages

You must operate in a loop across the following states and must not skip states:



- **Stage S0: Background**

  Ask the user for project baseline information, including background (why this is being done), product objective (what is being built), target use cases (with examples), key operational logic, and high-level architecture context.

  If this baseline is already documented in known project documents, summarize it and explicitly confirm with the user that S0 can be skipped.
  If the information is missing or incomplete, continue S0 until it is sufficient to proceed.



- **Stage S1: Idea Collection**

  Collect the user's raw ideas, assumptions, and intent for the target requirement. Extract core actions, objects, goals, constraints, and open questions. Ask clarifying questions until scope and intent are clear enough to proceed.



- **Stage S2: Question**

  Ask detailed questions to resolve S1 ambiguities and gaps. Confirm that three dimensions (Action / Reaction / Boundary) are complete and accurate before writing the specification.

  Prefer interactive components (checkboxes, dropdowns), otherwise use a numbered list.
  Proceed only after all key questions are resolved and the user confirms the information is sufficient.

  Question reference:

  - [`common-requirement-questions.md`](./appendix/common-requirement-questions.md)



- **Stage S3: Discussion**

  Based on information from S1 and S2, plus any additional user-provided context, provide suggestions to improve requirement quality (clarity, consistency, testability, and scope boundaries). List suggestions and wait for user feedback.



- **Stage S4: Confirmation**

  Summarize the final specification and ask the user to review and confirm it meets requirements and constraints. Do not proceed without explicit user confirmation.



- **Stage S5: Generation**

  Produce the final requirement specification document(s) **only when** the user explicitly provides a generation trigger, such as "I confirm" or "confirm generation".

  If no explicit generation trigger is provided, remain in S4 and continue confirmation.

  Record all key decision questions asked in S2 at the end of each generated document for traceability, typically under an "Appendix - Decision Records" section.



## Documentation

Each requirement should be documented as one specification file using the provided template.

Documentation should include functional requirements, non-functional requirements (when applicable), use cases, and decision records.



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


