---
name: "function-design"
description: "Detailed design for a single vertical software feature."
version: "1.0"
---

# [Feature-Name] Function Design

[This document defines the end-to-end design of one software feature.]
[Describe the complete vertical flow across the involved modules, while module design documents remain responsible for horizontal module structure.]



| Module | Description |
| :--- | :--- |
| Module | Describe how this module participates in this function. |



### Purpose

[Describe what the feature completes and the value it provides.]



### Scope and Boundaries

[Define included behavior, excluded behavior, assumptions, and boundary conditions.]



### Acceptance Criteria

- [Acceptance criterion 1]
- [Acceptance criterion 2]
- [Acceptance criterion 3]



## Trigger and End-to-End Flow

### Trigger

[Describe the user action, external event, schedule, or system event that starts the feature.]



### Normal Flow

| Step | Actor/Module | Input | Action | Output |
| :--- | :--- | :--- | :--- | :--- |
| 1 | [Actor/Module] | [Input] | [Action] | [Output] |
| 2 | [Actor/Module] | [Input] | [Action] | [Output] |



### Cross-Module Sequence

```mermaid
sequenceDiagram
    participant A as [Module-A]
    participant B as [Module-B]
    participant C as [Module-C]
    [Actor]->>A: [Trigger]
    A->>B: [Call/Event]
    B->>C: [Call/Event]
    C-->>B: [Result]
    B-->>A: [Result]
    A-->>[Actor]: [Result]
```



### Exceptional and Boundary Flows

| Scenario | Trigger Condition | Detection | Handling | Final Outcome |
| :--- | :--- | :--- | :--- | :--- |
| [Scenario] | [Condition] | [Where detected] | [Strategy] | [Outcome] |
| Timeout | [Deadline exceeded] | [Where timeout is observed] | [Cancel/retry/fail strategy] | [Timeout result] |
| Cancellation | [User/system cancels] | [Cancellation request] | [Cleanup and compensation] | [Cancelled result] |
| Repeated/Concurrent Invocation | [Duplicate or concurrent trigger] | [Idempotency/concurrency check] | [Deduplicate/reject/serialize] | [Single consistent outcome] |



## Module Responsibilities

[For this feature, identify each involved module and its responsibility. Module design documents define the module horizontally; this section shows how modules participate vertically in the feature.]

| Module | Responsibility in This Feature | Depends On | Produces |
| :--- | :--- | :--- | :--- |
| [Module-A] | [Responsibility] | [Dependencies] | [Output/Event] |
| [Module-B] | [Responsibility] | [Dependencies] | [Output/Event] |



## Interface Contracts

[Define the interfaces used or introduced by this feature.]

| Interface | Producer | Consumer | Input | Output | Error Contract | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| [Interface-Name] | [Module] | [Module] | [Schema/Type] | [Schema/Type] | [Error code/type] | [Constraints] |



## State Management

[Describe feature-level state and state transitions across modules.]

| State | Owner | Entry Condition | Exit Condition | Observers/Dependents |
| :--- | :--- | :--- | :--- | :--- |
| [State-A] | [Module/Service] | [Condition] | [Condition] | [Modules/UI] |



```mermaid
stateDiagram-v2
    [*] --> [Initial-State]
    [Initial-State] --> [Processing-State]: [Trigger]
    [Processing-State] --> [Completed-State]: [Success]
    [Processing-State] --> [Failed-State]: [Failure]
    [Failed-State] --> [Initial-State]: [Reset/Retry]
```



## Persistent Data

[Define feature-specific persistent data changes and access rules.]

| Data Item | Owner Module | Storage | Read/Write Pattern | Migration/Retention | Constraints |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [Data-X] | [Module] | [DB/File/External API] | [Access pattern] | [Policy] | [Constraints] |



## Error Handling

[Describe feature-specific error categories, mapping, propagation, and user-visible behavior.]

| Scenario | Error Code/Type | Source Module | Detection Point | Handling Strategy | User Feedback |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [Scenario] | [Code/Type] | [Module] | [Point] | [Retry/Fallback/Fail-fast] | [Message/UI] |



## Asynchronous and Time-Critical Behavior

[Describe operations that exceed direct-call latency targets, progress updates, deadlines, retries, and cancellation.]

| Operation | Execution Model | Trigger | Deadline/Timeout | Progress | Cancellation/Retry |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [Operation] | [Async/Thread/ISR/Task/Polling] | [Trigger] | [Value] | [Mechanism] | [Policy] |



## Frontend Behavior

[Include this section for user-facing features.]

| View/Component | State | Trigger | Result | Route/Navigation |
| :--- | :--- | :--- | :--- | :--- |
| [Component] | [Loading/Success/Error/etc.] | [Trigger] | [Result] | [Route] |



## Hardware and Embedded Constraints

[Include this section for embedded-firmware features.]

| Resource/Constraint | Allocation | Limit | Conflict Check | Failure Strategy |
| :--- | :--- | :--- | :--- | :--- |
| [Peripheral/Pin/IRQ/DMA/Memory] | [Allocation] | [Limit] | [Conflict] | [Strategy] |



## Security and Permission Requirements

| Operation | Required Permission/Trust Boundary | Validation | Audit/Logging |
| :--- | :--- | :--- | :--- |
| [Operation] | [Permission/Boundary] | [Validation] | [Audit] |



## Observability

| Signal | Name | Producer | Trigger | Purpose | Sampling/Retention |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Log/Metric/Trace/Event | [Name] | [Module] | [Trigger] | [Purpose] | [Policy] |



## Architecture and Module Change Impact

[Record only changes required for this feature.]

| Document | Change Type | Added/Modified Definition | Impacted Modules | Confirmation |
| :--- | :--- | :--- | :--- | :--- |
| [architecture/communication/persistent-data/configuration] | [Add/Update/No change] | [Definition] | [Modules] | [Confirmed] |
| [module-design document] | [Add/Update/No change] | [Definition] | [Module] | [Confirmed] |

Any architecture-level style, dependency, or cross-module communication change requires returning to the architecture-design skill before implementation.



## Global Architecture Synchronization Checklist

[Fill this section when architecture synchronization triggers are met.]

### Is synchronization required?

- [ ] No
- [ ] Yes

### Trigger conditions hit

- [ ] Reusable common component introduced
- [ ] New global enum/error code/event/shared contract introduced
- [ ] Linker script / interrupt vector table / RTOS global configuration changed
- [ ] Other architecture-level trigger: [Describe]

### Documents to synchronize

| Document Path | Change Type | Items to Add/Update | Draft Content Ready | User Confirmed |
| :--- | :--- | :--- | :--- | :--- |
| [architecture document path] | [Add/Update] | [Item list] | [Yes/No] | [Yes/No] |

### Embedded hardware conflict report (required when conflict exists)

| Resource Type | Resource ID | Existing Owner | New Request Owner | Conflict Description | Proposed Resolution | User Decision |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| [GPIO/Peripheral/IRQ/DMA/etc.] | [ID] | [Owner] | [Owner] | [Description] | [Resolution options] | [Decision] |

If this table contains unresolved conflicts, stop generation and output only the conflict report.



## Risks and Open Questions

- [Risk-1]
- [Risk-2]
- [Open question-1]



## Appendix - Decision Records

- Q: [Decision question]
  A: [User decision]
- Q: [Alternative choices]
  A: [Selected option and rationale]



## To be Discussed

[List of items or topics that are still to be determined or need further discussion. If everything has been decided, don't keep this section.]

- [Specific the item or topic that has been mentationed but still requires discussion or confirmation, or marked by the user with TBD.]



## Acceptance Checklist

- [ ] Normal and exceptional flows are documented.
- [ ] Success, failure, timeout, cancellation, retry, and repeated invocation outcomes are covered.
- [ ] All involved modules and vertical cross-module responsibilities are identified.
- [ ] Interface, state, persistence, and error contracts are confirmed.
- [ ] Architecture/module change impacts are explicitly recorded.
- [ ] Acceptance criteria and non-functional targets are measurable.