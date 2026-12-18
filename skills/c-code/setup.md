# C and C++ Environment Setup

This reference covers common tools and operations. Use the project's documented compiler, language standard, build system, and target SDK; do not replace an existing toolchain just to match these examples.

## Tools

| Tool | Purpose | Details |
| --- | --- | --- |
| [GCC](./tools/gcc.md) | Compile and link C and C++ for the host | Use when the project targets the host with GCC |
| [Arm GNU Toolchain](./tools/gcc-arm.md) | Cross-compile C and C++ for Arm targets | Use the toolchain variant required by the target |
| [CMake and CTest](./tools/cmake.md) | Configure, build, and test CMake projects | When the project uses CMake |
| [Make](./tools/make.md) | Run project-defined build targets | When the project uses Make |
| [clang-format](./tools/clang-format.md) | Format source code | When configured by the project |
| [clang-tidy](./tools/clang-tidy.md) | Run static analysis | When configured by the project |
| [Debugger](./tools/debugger.md) | Inspect a running program or target | Use GDB, LLDB, or the target SDK's debugger |

A compiler is required, but projects may use Clang, MSVC, or a vendor toolchain instead of GCC. Install tools through the platform's package manager or the compiler/SDK vendor's official instructions. Verify executable versions and target support before building. Embedded targets may additionally require a vendor SDK, linker script, startup code, flashing utility, debug probe, and a matching cross-compilation toolchain.

## Project Configuration

Identify the existing build entry point, compiler version, C or C++ standard, target architecture, configuration, and dependency sources. Common files include `CMakeLists.txt`, `CMakePresets.json`, `Makefile`, a toolchain file, `.clang-format`, and `.clang-tidy`. Not every project uses all of them.

For a new project, select a build system and toolchain appropriate to the target. For an existing project, preserve its settings and generated or vendor-managed files. Specify the language standard through the build system rather than assuming a compiler default.

For CMake projects with an existing toolchain file:

```shell
cmake -S . -B build -DCMAKE_TOOLCHAIN_FILE=path/to/toolchain.cmake
```

Use the project's documented presets or additional options when required. For a cross-build, confirm the toolchain file selects the target compiler, linker, and SDK rather than the host defaults.

## Package Management

C and C++ do not have a single standard package manager. Follow the project: dependencies may be provided by the system, an SDK, submodules, vendored sources, or a package manager such as Conan or vcpkg. Use the project's lockfiles, manifests, versions, and installation instructions; check target compatibility and licensing before adding dependencies.

## Compiling

For a configured CMake project:

```shell
cmake -S . -B build
cmake --build build
```

Use the project preset or toolchain configuration for cross-compilation. For Make-based projects, use the targets documented by the project:

```shell
make
```

Use the compiler's diagnostics and project-approved warning settings. Do not change warning policies or suppress diagnostics without understanding them.

## Running

Run a host executable using its actual build output path:

```shell
./build/<executable>
```

For embedded firmware, use the documented flashing and execution procedure for the specific board. Never assume a cross-compiled binary can run on the host.

## Formatting and Static Analysis

Use the project configuration and restrict formatting to the intended files. For example:

```shell
clang-format --dry-run --Werror path/to/file.c
clang-tidy -p build path/to/file.c
```

`clang-tidy` needs suitable compile commands; CMake can generate `compile_commands.json` with `-DCMAKE_EXPORT_COMPILE_COMMANDS=ON` for supported generators. Do not replace an existing `.clang-format` or `.clang-tidy` without authorization. If no formatting configuration exists, ask the maintainer which configuration to use before formatting.

## Debugging

Use a debug build and the project's debugger configuration. For a host program:

```shell
gdb ./build/<executable>
```

Alternatively, use LLDB. For embedded targets, use the SDK's debugger, target-specific GDB, or debug probe as documented by the project; the host executable example does not apply directly.

## Testing

For a CMake project that registers tests:

```shell
ctest --test-dir build --output-on-failure
```

Run a focused test with `ctest --test-dir build -R <test-pattern> --output-on-failure`. Other projects may use Make targets, separate test runners, simulators, or hardware-in-the-loop tests. Use the smallest relevant test set first and expand when shared behavior or hardware integration requires it.
