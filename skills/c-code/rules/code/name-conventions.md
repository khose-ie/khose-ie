# name-conventions

> Use consistent, descriptive names within each module

## Why It Matters

Consistent names communicate ownership, scope, units, and the relationship between interfaces and implementations.

## Guidelines

- Use lowercase file and directory names with hyphen separators. Repeat the module name in nested filenames when useful to avoid collisions.
- Prefix C functions and static global variables with the module name. Use `snake_case` for functions, variables, members, and parameters.
- Use verb-first action names such as `module_initialize`; use descriptive getter and setter names such as `module_status` and `module_set_config`.
- Use `module<PascalCase>_t` for C types and `module::<PascalCase>` for C++ types. Class member functions need not repeat the module name.
- Use `UPPER_SNAKE_CASE` with an enum prefix for C enum constants and `PascalCase` for C++ `enum class` enumerators.
- Use `UPPER_SNAKE_CASE` for object-like macros, with a module prefix where applicable. Function-like macros use `snake_case` in this profile.
- Avoid identifiers beginning or ending with `_`, and do not use implementation-reserved identifiers. Include units where they matter, such as `timeout_ms`.
- If a C++ member name conflicts with a getter, a `_value` suffix may distinguish the getter.

## See Also

- [code-macros](./code-macros.md) - macro and header-guard safety.
- [project-modules](../project/project-modules.md) - module layout.
