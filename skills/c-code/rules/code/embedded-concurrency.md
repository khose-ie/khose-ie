# embedded-concurrency

> Make interrupt, task, and timing assumptions explicit

## Why It Matters

Shared state and unbounded operations can break determinism or introduce data races in firmware.

## Guidelines

- Identify which task, interrupt, or thread owns and modifies each shared object. Use synchronization appropriate to the target, and keep critical sections short.
- Do not treat `volatile` alone as thread synchronization or as a substitute for atomic access.
- Keep interrupt and timing-sensitive paths deterministic; avoid unbounded waits, retries, or allocation unless the system design explicitly permits them.
- Document synchronization, timeout, retry, and hardware assumptions where callers or maintainers need them.
- Apply MCU-specific constraints only when relevant to the target. Preserve existing RTOS, platform, and safety requirements.

## See Also

- [memory-and-types](./memory-and-types.md) - ownership and allocation.
- [test-relevant-behavior](../test/test-relevant-behavior.md) - target-dependent validation.
