# analysis-format-and-lint

> Use the project's configured formatter, compiler diagnostics, and analyzers

## Why It Matters

Consistent checks can expose formatting drift and defects before integration.

## Guidelines

- Use the project's approved compiler version, warning flags, `.clang-format`, `.clang-tidy`, and analysis commands.
- Run formatting checks on the relevant files and targeted analysis with the correct target compile commands.
- If no formatting configuration exists, ask the maintainer which configuration to use before formatting. Do not replace project configuration without authorization.
- Investigate warnings and analysis findings instead of broadly suppressing them. Expand checks when the change affects shared code.

## See Also

- [clang-format](../../tools/clang-format.md) - formatting commands.
- [clang-tidy](../../tools/clang-tidy.md) - static-analysis commands.
