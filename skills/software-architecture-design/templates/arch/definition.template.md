---
name: "definition"
description: "Common definition documentation for the [Product-Name] application."
version: "1.0"
created: "2024-06-05"
updated: "2024-06-05"
---

# [Product-Name] Common Definition

[Provide detailed definitions of the system-level definitions like the ERROR types, interfaces, and data structures. This document serves as a reference for the development team to understand the precise specifications and constraints of each element within the architecture.]

[This document could be expanded to include other system-level definitions according to the requirement of different product, not only errors, interfaces and data structures.]

## Errors

[Define all error types used within the system, including their names, descriptions, and any associated error codes or categories. This section should provide a comprehensive reference for understanding how errors are represented and handled across the architecture.]

[Mandatory placement rule]
This is the ONLY canonical section for all error semantics, including:
- error model and hierarchy
- error fields
- error code/category conventions
- error trait method semantics (e.g., code/message/description)

If the same content appears in other sections, this section is authoritative.- If other sections mention errors, they MUST reference this section and MUST NOT redefine.



[Example of defining a custom result type and error enumeration in Rust]
```rust
type AppResult<T> = std::result::Result<T, AppError>;

enum AppError {
    Common(CommonAppError),
    Os(OsAppError),
    /// Represents an error originating from the core application logic.
}
```


## Interfaces

[Define all interfaces used within the system, including their names, parameters, return values, and any constraints or requirements. This section should provide a comprehensive reference for understanding how different components interact through defined interfaces.]

[Mandatory placement rule]
This section is ONLY for cross-module/service API contracts.
Do NOT define error semantics here.
Error traits may be referenced, but their semantics MUST remain in `## Errors`.



## Data Structures

[Define all data structures used within the system, including their names, fields, types, and any constraints or requirements. This section should provide a comprehensive reference for understanding how data is organized and represented across the architecture.]

[Mandatory placement rule]
Define data structures only.
Do NOT define or reinterpret error model/fields/codes/categories/trait semantics.



## To be Discussed

[List of items or topics that are still to be determined or need further discussion. If everything has been decided, don't keep this section.]

- [Specific the item or topic that has been mentationed but still requires discussion or confirmation, or marked by the user with TBD.]
