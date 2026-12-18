# format-block-line

> Separate control-flow blocks and logical statement groups with a single blank line

## Why It Matters

Blank lines make the structure of a function easier to scan by separating control flow, state updates, actions, and exit paths. Consistent grouping improves readability without changing Rustfmt's indentation or brace formatting.

## Bad

```rust
fn update(state: &mut State) -> Result<(), Error>
{
    state.count += 1;
    state.ready = true;
    notify(state);
    if state.ready
    {
        state.run()?;
    }
    Ok(())
}
```

The state updates, action, control-flow block, and return path run together without visual separation.

## Good

```rust
fn update(state: &mut State) -> Result<(), Error>
{
    state.count += 1;
    state.ready = true;

    notify(state);

    if state.ready
    {
        state.run()?;
    }

    Ok(())
}
```

## Guidelines

- Separate a standalone `if`/`else`, `match`, `for`, `while`, or `loop` block from the statements immediately before and after it with one blank line.
- Treat an `if`/`else if`/`else` chain as one control-flow block. Do not insert blank lines between its branches.
- When a group of consecutive assignments or state updates is followed by a function call that performs an action, insert one blank line before the call.
- When a group of consecutive assignments or function calls is immediately followed by `return`, insert one blank line before `return` to separate the exit path.
- Apply these separations to statement groups, not to expressions. Do not split a chained expression, a condition from its body, a function-call argument list, or a construct whose layout is required by the syntax.
- Use at most one blank line between these logical groups.

## Notes

These are source-layout conventions; Rustfmt formats syntax but does not enforce this semantic grouping. Follow any more specific formatting convention already established by the project.

## See Also

- [lint-rustfmt-check](../static-analysis/lint-rustfmt-check.md) - check formatting consistently in CI
