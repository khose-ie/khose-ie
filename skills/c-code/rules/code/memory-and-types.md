# memory-and-types

> Make data widths, buffer bounds, and ownership explicit

## Why It Matters

Ambiguous widths, unchecked buffers, and unclear lifetimes can cause data corruption or unpredictable behavior.

## Guidelines

- Use fixed-width integer types where hardware or protocol widths matter and name units explicitly, for example `timeout_ms`.
- Specify buffer capacity, valid lengths, ownership, lifetime, and whether null pointers are allowed. Validate bounds before access.
- Use `const` for read-only input when the interface permits it.
- Avoid dynamic allocation in constrained or timing-critical MCU paths unless the project explicitly permits it. Make allocation failure and resource release explicit when allocation is used.
- Avoid implicit unit conversions and document conversions that affect precision or range.

## See Also

- [api-and-errors](../design/api-and-errors.md) - interface contracts.
- [embedded-concurrency](./embedded-concurrency.md) - shared state and timing.
