---
id: "[requirement-id]"
name: "Requirement Name" # A short summary, e.g., "Delete Order"
description: "[Short description of the requirement]"
submitter: "[submitter name, optional]"
status: "backlog"  # optional values: backlog, implemented, outdated
---

# [REQUIREMENT-ID] - [Feature Category]: [Requirement Name]

**Summary**
[Describe the core objective in one short and unambiguous sentence.]



**Description**
[Provide a detailed description of the requirement, including context, purpose, scope, and constraints.]
[If content is parallel in nature, use a list for clarity.]



## Definitions (Optional)
[Provide definitions introduced by this requirement, such as UI terms or error codes.]
[Domain-wide terminology that already exists does not need to be repeated here.]



## Functional Cases

[Describe use cases in detail.]

> [!important]
> Use cases are reference scenarios for requirement understanding and do not replace complete test design.

| ID | Use Case | Description |
| :--- | :--- | :--- |
| 01 | [Action Name](#case-01-action-name) | Short description of CASE-01 |
| 02 | [Action Name](#case-02-next-action-name) | Short description of CASE-02 |



### CASE-01: [Action Name]

[Provide a brief overview of this use case.]



**Conditions**:
[Precise trigger conditions, including required system or data state.]



**Normal Flow**:

1. [Step one]
2. [Step two]
3. [...]



**Exceptional Flows**:

- **When [Condition A]** →
  [System reaction, for example rollback and return error message]

- **When [Condition B]** →
  [System reaction]



**Constraints**:

- **Concurrency**: [Concurrency rule, for example optimistic locking and retry guidance]



### CASE-02: [Next Action Name]

[Repeat the same structure]



## Performance and Stability (Optional)

[Provide performance and stability requirements if applicable.]
[If not applicable, this section can be omitted.]

- **Performance**: Response time < 500ms (P95)
- **Performance**: Throughput > 1000 req/s



## Security and Scalability (Optional)

[Provide security and scalability requirements if applicable.]
[If not applicable, this section can be omitted.]

- **Security**: Role checks required: `[Admin / Normal User / Specific Permission Code]`
- **Scalability**: [Add specific requirements if any]



## Appendix - Decision Records

[Store key selected-choice answers confirmed during clarification (primarily from S2, then confirmed in S3/S4) for traceability.]



- Q: [Question 1]
  A: [User's confirmed answer]



- Q: [Question 2]
  A: [User's confirmed answer]
