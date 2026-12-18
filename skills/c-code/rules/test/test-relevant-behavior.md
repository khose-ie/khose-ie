# test-relevant-behavior

> Test the behavior and failure paths affected by a change

## Why It Matters

Focused tests protect interface contracts and catch regressions without assuming a host test covers hardware behavior.

## Guidelines

- Start with the narrowest applicable tests; cover success, invalid input, boundaries, error propagation, and cleanup when relevant.
- Use the project's existing test framework, mocks, simulator, and build configuration.
- Distinguish host tests from target, timing, interrupt, and hardware-in-the-loop validation. Report when required target validation was not performed.
- Expand the test scope when shared interfaces, concurrency, or platform behavior is affected.

## See Also

- [api-and-errors](../design/api-and-errors.md) - observable error contracts.
- [embedded-concurrency](../code/embedded-concurrency.md) - hardware and timing assumptions.
