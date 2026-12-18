# format-block-line

> Separate control-flow blocks and logical statement groups with a single blank line

## Why It Matters

Blank lines distinguish state updates, actions, control flow, and exit paths.

## Bad

```c
state->count += 1U;
state->ready = true;
module_notify(state);
if (state->ready)
{
    module_run(state);
}
return MODULE_RET_OK;
```

## Good

```c
state->count += 1U;
state->ready = true;

module_notify(state);

if (state->ready)
{
    module_run(state);
}

return MODULE_RET_OK;
```

## Guidelines

- Separate an `if`/`else`, `switch`, `while`, `do`/`while`, or `for` block from surrounding statements with one blank line. Keep `if`/`else` branches together.
- Separate consecutive assignments from a following action call, and separate consecutive assignments or calls from a following return.
- Do not add blank lines between a control condition and its body, inside an expression, or where syntax requires tokens to remain together.
- Use at most one blank line between logical groups.

## See Also

- [format-style](./format-style.md) - default layout conventions.
- [control-flow](./control-flow.md) - explicit control and cleanup paths.
