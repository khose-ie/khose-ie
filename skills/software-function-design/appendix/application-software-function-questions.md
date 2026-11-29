## Application Software Function Design Questions

This document lists the question dimensions that should be used to gather the information required for application-software function design.

The checking points are organized by category to ensure comprehensive coverage of vertical feature flows across modules.



- [Functional Context](#functional-context)
- [Interface and Cross-Module Communication](#interface-and-cross-module-communication)
- [State Management](#state-management)
- [Data Persistence](#data-persistence)
- [Asynchronous, Retry, and Error Handling](#asynchronous-retry-and-error-handling)
- [Frontend and Interaction Design](#frontend-and-interaction-design)
- [Security and Permissions](#security-and-permissions)
- [Observability and Acceptance](#observability-and-acceptance)



### Functional Context



- **Requirement Reference**

  Does the feature specification already exist and include a complete description, acceptance criteria, preconditions, and boundaries?



- **Feature Scope**

  What user or system goal does this feature complete? What is included, and what is explicitly excluded?



- **Vertical Feature Flow**

  Which modules participate across the complete feature flow, from trigger to final result?



- **Preconditions**

  What preconditions must be satisfied before the feature starts (authentication, service initialization, permissions, external resources)?



- **Postconditions**

  What persistent or observable state must exist after success, failure, cancellation, or timeout?



### Interface and Cross-Module Communication



- **Communication Pattern**

  How should modules involved in this feature communicate?

  A. Direct function call  
  B. IPC request/response  
  C. Event bus or message queue  
  D. Streaming or polling  
  E. Hybrid



- **Interface Count and Naming**

  How many commands, methods, events, or APIs are required? What naming convention should be used?



- **Input Parameters**

  What structured input types are required? Which fields are mandatory, optional, validated, or sensitive?



- **Return Values**

  What result is returned on success? What error/result structure is returned on failure?



- **Ordering and Idempotency**

  Are calls or events ordered? May the feature be invoked repeatedly or retried safely?



- **Permissions and Trust Boundaries**

  Which modules, users, processes, or roles may invoke each interface?



### State Management



- **Frontend State**

  Which frontend states must be maintained, and what is their structure?



- **Backend/Module State**

  Which modules maintain feature state, and what state transitions are valid?



- **Synchronization**

  How must frontend and backend state remain synchronized?

  A. Frontend pull  
  B. Backend event push  
  C. Bidirectional synchronization  
  D. No synchronization required



- **Shared State**

  Does the feature share state across windows, processes, sessions, or users? What is the concurrency model?



- **Failure and Recovery State**

  How is partial completion represented, and how can the feature be retried or cancelled?



### Data Persistence



- **Persistent Data**

  Which feature data must persist, and what data is transient only?



- **Storage Medium**

  Which storage mechanism should be used?

  A. SQLite  
  B. JSON/YAML/TOML configuration  
  C. External API  
  D. Object or file storage  
  E. Other



- **Data Model**

  What are the fields, types, relationships, uniqueness constraints, and ownership boundaries?



- **Consistency**

  Which operations require strong consistency, and which may tolerate eventual consistency?



- **Migration and Retention**

  How will schema changes be migrated, and how long will data be retained or deleted?



### Asynchronous, Retry, and Error Handling



- **Long-Running Operations**

  Which operations may exceed the user-perceived latency target (for example, 100 ms)?



- **Execution Model**

  How should long-running operations execute?

  A. Rust async or equivalent  
  B. Background thread or task worker  
  C. Blocking call  
  D. External service/job  
  E. Other



- **Progress and Cancellation**

  Is progress feedback required, and may the operation be cancelled or timed out?



- **Retry Policy**

  Which failures are retryable? What is the retry count, backoff, and idempotency strategy?



- **Error Scenarios**

  Which business, validation, authorization, system, external-service, timeout, and concurrency errors can occur?



- **User-Visible Errors**

  How should errors become user-readable messages (Toast, Dialog, Inline Error, status page)?



### Frontend and Interaction Design



- **Components**

  Which frontend components participate, and what are their responsibilities and relationships?



- **Route and Navigation**

  Does the feature add or modify routes, dialogs, workspaces, or navigation paths?



- **UI State Flow**

  Which states are required (loading, success, failure, empty, locked, retry)?



- **User Interaction**

  How does the user trigger the feature, and what confirmation or undo behavior is required?



- **Responsive Feedback**

  What immediate feedback occurs before the final operation result is available?



### Security and Permissions



- **Authorization**

  Which role or capability is required for each action?



- **Input Validation**

  Which values require validation, sanitization, range checks, or encoding?



- **Sensitive Data**

  Does the feature handle secrets or personal data? How are they protected and redacted?



- **Audit**

  Which security-sensitive actions must be audited?



### Observability and Acceptance



- **Logging**

  Which feature transitions and cross-module calls require logs?



- **Metrics and Traces**

  Which latency, throughput, error, and completion metrics or traces are required?



- **Failure Monitoring**

  Which failures require alerts or diagnostic correlation IDs?



- **NFR Targets**

  What measurable targets apply to latency, throughput, availability, memory, and startup time?



- **Acceptance Test Cases**

  Which scenarios must be covered for success, failure, timeout, cancellation, retry, partial completion, and concurrency?
