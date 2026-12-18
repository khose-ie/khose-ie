# project-modules

> Keep interfaces, implementation, and dependencies within clear boundaries

## Why It Matters

Clear ownership and visibility reduce accidental coupling and keep module changes manageable.

## Guidelines

- Place public interfaces in headers and implementations in source files. Keep module-local helpers `static` or otherwise private where possible.
- In the default style profile, put static helpers before public functions. Group includes as standard library, third-party, then local headers; preserve required header self-containment and project conventions.
- Keep configuration, adapters, and tests near their module when repository conventions allow. Avoid new cross-layer dependencies without a task-related need.
- Treat vendor, BSP, generated, and third-party code as read-only unless explicitly included in the task.
- Do not rename or move project modules as unrelated cleanup.
- Use the [C](../../templates/c-module-template.h) and [C++](../../templates/c++-module-template.hpp) templates as structural examples, not as production-ready drivers; replace placeholder behavior and align with the target project.

## See Also

- [name-conventions](../code/name-conventions.md) - module naming.
- [api-and-errors](../design/api-and-errors.md) - interface contracts.
