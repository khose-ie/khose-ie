# format-style

> Keep C and C++ layout consistent and readable

## Why It Matters

Consistent formatting makes module boundaries, control flow, and changes easier to review.

## Bad

```c
int module_start (const moduleCfg_t *cfg){
  if(cfg==NULL) return MODULE_RET_ERR_INVALID_ARG;
  return MODULE_RET_OK;
}
```

## Good

```c
moduleRet_t module_start(const moduleCfg_t* cfg)
{
    if (cfg == NULL)
    {
        return MODULE_RET_ERR_INVALID_ARG;
    }

    return MODULE_RET_OK;
}
```

## Guidelines

- Use four spaces for indentation, Allman braces, and `type* ptr` pointer spacing in the default style profile.
- Keep the return type on the same line as the function name. Use spaces around binary operators and between a control keyword and `(`.
- Parenthesize sub-expressions in compound conditions when this improves clarity. Use braces for control blocks.
- Indent `case` labels; enclose each case body and its `break` in braces.
- Avoid mixing styles within a file. Follow an existing project formatter and its established conventions.

## See Also

- [format-block-line](./format-block-line.md) - separate logical statement groups.
- [analysis-format-and-lint](../static-analysis/analysis-format-and-lint.md) - check formatting with project tools.
