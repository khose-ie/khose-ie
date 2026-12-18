# clang-tidy

`clang-tidy` checks C and C++ code for configurable diagnostics and potential defects.

## How to check

```shell
clang-tidy --version
```

## How to install

Install the project-approved LLVM/Clang tools from the platform package manager or LLVM distribution. Match the tool version and target support to the project's build.

## How to use

```shell
clang-tidy -p build path/to/file.c
```

The build directory should contain `compile_commands.json` with the correct flags and include paths. For supported CMake generators, configure with `-DCMAKE_EXPORT_COMPILE_COMMANDS=ON`. Use the project `.clang-tidy` configuration and investigate diagnostics before suppressing them.
