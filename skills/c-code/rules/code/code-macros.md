# code-macros

> Keep macros predictable and prefer typed functions

## Why It Matters

Macro substitution does not provide normal type checking, and repeated evaluation can change program behavior.

## Bad

```c
#define add_one(x) x + 1
```

## Good

```c
#define add_one(x) ((x) + 1)
```

## Guidelines

- Parenthesize macro values used in expressions, each parameter occurrence, and the complete function-like macro expression where applicable.
- Avoid macros that depend on hidden state or introduce side effects. Do not pass side-effecting expressions to a macro that may evaluate an argument more than once.
- Prefer `static inline` functions for type safety and predictable argument evaluation. Avoid multiline function-like macros unless necessary.
- Use unique include guards such as `MODULE_A_H` and `MODULE_A_HPP`; identifiers beginning with an underscore followed by an uppercase letter are reserved by C and C++.

## See Also

- [name-conventions](./name-conventions.md) - macro naming.
- [project-modules](../project/project-modules.md) - header organization.
