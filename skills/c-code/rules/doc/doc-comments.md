# doc-comments

> Document contracts and non-obvious rationale in English

## Why It Matters

Callers and maintainers need accurate interface contracts and explanations of hardware or protocol decisions.

## Guidelines

- In the default style profile, use Doxygen file headers with `@file`, `@author`, `@date`, and `@brief`.
- Document functions, function-like macros, classes, structs, enums, macros, and global variables with Doxygen comments. Explain parameters, return values, ownership, and failure conditions where applicable.
- Inside functions and field definitions, comment non-obvious behavior and rationale rather than restating the code.
- Follow existing project documentation requirements where they differ.

## See Also

- [api-and-errors](../design/api-and-errors.md) - API contracts.
- [project-modules](../project/project-modules.md) - interface organization.
