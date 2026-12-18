# api-and-errors

> Define API ownership and failure semantics explicitly

## Why It Matters

Callers need to know who owns data, how long it remains valid, and which failures require action.

## Guidelines

- Keep APIs minimal and cohesive. Document initialization and deinitialization, buffer ownership and lengths, lifetime, and concurrency assumptions.
- Return explicit status codes or use the project's established error model. In the default C style profile, use `<MODULE>_RET_OK` and `<MODULE>_RET_ERR_*` constants.
- Propagate meaningful errors from dependent layers. Do not hide a failed operation behind a success-shaped return value.
- Specify timeouts, retry limits, and units. Do not assume a hardware operation succeeded merely because it was requested.
- Keep error paths compatible with resource cleanup and the existing module contract.

## See Also

- [control-flow](../code/control-flow.md) - validation and cleanup.
- [memory-and-types](../code/memory-and-types.md) - buffers and ownership.
