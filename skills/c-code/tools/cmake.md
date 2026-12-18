# CMake and CTest

CMake generates build files; CTest runs tests registered by the project.

## How to check

```shell
cmake --version
ctest --version
```

## How to install

Install CMake from the platform package manager or the official CMake distribution. Install the generator and compiler required by the project separately.

## How to use

```shell
cmake -S . -B build
cmake --build build
ctest --test-dir build --output-on-failure
```

Use existing presets, toolchain files, and configuration options when provided. Multi-configuration generators may require `--config <configuration>` for both build and test commands.
