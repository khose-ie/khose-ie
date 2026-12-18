# control-flow

> Make validation, failure, and cleanup paths explicit

## Why It Matters

Clear branches and resource handling reduce hidden failures and incomplete cleanup.

## Guidelines

- Validate public function arguments at entry where the contract requires validation. Use guard returns to avoid deep nesting when they do not bypass cleanup.
- Check and propagate dependent-layer errors; never return success after a failed operation or silently replace a failure with a fallback.
- In the default style profile, avoid `goto`. Structure resource ownership and cleanup so every exit releases acquired resources; use a structured single-exit block when appropriate.
- Prefer short, single-purpose functions. If a function requires more than five parameters, add a brief comment explaining why or group related parameters when appropriate.
- Avoid unrelated refactoring while fixing behavior.

## See Also

- [api-and-errors](../design/api-and-errors.md) - API failure semantics.
- [format-block-line](./format-block-line.md) - visual separation of control flow.
