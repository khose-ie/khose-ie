# C and C++ Rules and Best Practices

These rules describe the default embedded MCU style profile and common C/C++ practices. Follow the project and target requirements when they differ.

## Code

- [`code-macros`](./rules/code/code-macros.md) - Write safe, explicit macros and prefer functions when appropriate.
- [`control-flow`](./rules/code/control-flow.md) - Validate inputs and keep control flow and cleanup explicit.

### Formatting

- [`format-style`](./rules/code/format-style.md) - Use consistent indentation, braces, pointer spacing, and expression layout.
- [`format-block-line`](./rules/code/format-block-line.md) - Separate control-flow blocks and logical statement groups with blank lines.

### Naming

- [`name-conventions`](./rules/code/name-conventions.md) - Name files, modules, types, functions, and variables consistently.

### Memory and Types

- [`memory-and-types`](./rules/code/memory-and-types.md) - Make buffer bounds, lifetimes, units, and allocation constraints explicit.

### Concurrency and Embedded

- [`embedded-concurrency`](./rules/code/embedded-concurrency.md) - Make ISR/task synchronization and timing constraints explicit.

## Design

- [`api-and-errors`](./rules/design/api-and-errors.md) - Define ownership, status codes, timeouts, and error propagation.

## Documentation

- [`doc-comments`](./rules/doc/doc-comments.md) - Document public interfaces and non-obvious behavior.

## Project

- [`project-modules`](./rules/project/project-modules.md) - Keep module interfaces, implementation, dependencies, and generated code boundaries clear.

## Static Analysis

- [`analysis-format-and-lint`](./rules/static-analysis/analysis-format-and-lint.md) - Use project-configured formatting and static analysis.

## Test

- [`test-relevant-behavior`](./rules/test/test-relevant-behavior.md) - Test success paths, failures, boundaries, and target-specific behavior.
