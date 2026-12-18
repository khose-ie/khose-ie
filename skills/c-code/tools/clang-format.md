# clang-format

`clang-format` formats C and C++ source using the project's formatting configuration.

## How to check

```shell
clang-format --version
clang-format --dry-run --Werror path/to/file.c
```

Use a version compatible with the project's configuration and CI.

## How to install

Install the project-approved LLVM/Clang tools from the platform package manager or LLVM distribution.

## How to use

```shell
clang-format -i path/to/file.c
```

Format only intended files. If the project has no formatting configuration, ask the maintainer which configuration to use instead of silently adopting a default.
