# Common Requirement Questions

This document lists question dimensions that should be covered to gather complete and verifiable software specifications.

Questions are organized into three core dimensions: **Action**, **Reaction**, and **Boundary**.
Additional sections ensure measurable acceptance and non-functional completeness.



## Action: Triggering and Causality

The Action dimension focuses on when an operation can be performed, how it is triggered, and what it is expected to do.



- **Internal Behavior**
  What internal system behavior is expected after this action is performed?
  Include state transitions, data changes, and required internal records (for example logs or audit entries).

- **Output Behavior**
  What user-visible or external output is expected after this action?
  Include UI changes, notifications, events, and external integrations.

- **Enable/Disable Conditions**
  Under what conditions is this action enabled or disabled?
  If configuration affects availability, what are the entry points, options, and default values?

- **Trigger Conditions**
  Under which object states is the action allowed or disallowed?
  (For example: can an order in "Cancelled" state be "Confirm Received"?)

- **Synchronous or Asynchronous**
  Is this operation synchronous (waits for immediate completion) or asynchronous (background/queued)?

- **Repeated Triggers**
  If users trigger the action repeatedly (for example double-click), should behavior be idempotent, rate-limited, deduplicated, or repeatable?



## Reaction: Paths and Side Effects

The Reaction dimension focuses on outcomes and side effects, including success, failure, and alternative paths.



- **Success Path**
  What is the expected outcome when the action succeeds?
  How many success paths exist, and what conditions lead to each path?

- **Failure Path**
  What is the expected outcome when the action fails?
  How many failure paths exist, and what conditions lead to each path?

- **Alternative Path**
  Are there degraded or partial-success paths (neither full success nor hard failure)?
  What conditions trigger each alternative path?

- **Side Effects**
  What side effects occur as a result of this action?
  (For example: updating related records, sending notifications, triggering downstream jobs.)



## Boundary: Constraints and Limits

The Boundary dimension focuses on limits and constraints, including state, temporal, data, and concurrency constraints.



- **State Boundaries**
  In which object states is the action allowed or disallowed?

- **Temporal Boundaries**
  Are there time-related constraints (deadlines, windows, business hours, expiration)?

- **Data Boundaries**
  For text fields, what are maximum lengths?
  For numeric fields, what are min/max values?
  What do null/empty/default values mean?

- **Concurrency Boundaries**
  For concurrent operations on the same data, what strategy applies (optimistic locking, pessimistic locking, last-writer-wins, queueing)?



## Acceptance and Verification



- **Acceptance Criteria**
  What objective criteria determine that this requirement is complete and correct?

- **Testability**
  Can each requirement be verified with observable input/output behavior?
  Are there ambiguous statements that cannot be tested?

- **Priority and Scope**
  Is this must-have, should-have, or optional?
  Is it in scope for the current milestone/release?



## Non-Functional Requirements (When Applicable)



- **Performance Targets**
  What measurable latency, throughput, and resource targets apply?

- **Reliability and Availability**
  What error budget, retry policy, and uptime expectations apply?

- **Security and Privacy**
  What authentication, authorization, auditing, and data protection requirements apply?

- **Scalability and Capacity**
  What user/data growth assumptions must the solution support?
