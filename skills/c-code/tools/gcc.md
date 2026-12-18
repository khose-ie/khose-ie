# GCC

GCC compiles C and C++ for supported platforms. Use the compiler version, language standard, and target required by the project.

## How to check

```shell
gcc --version
g++ --version
gcc -dumpmachine
```

These commands inspect the executables on `PATH`, which may differ from the compiler selected by the project's build system. On macOS, `gcc` may invoke Apple Clang; check the version output. Some GCC installations use versioned names such as `gcc-14` and `g++-14`.

## How to install

Install the project's required GCC version through the platform package manager or the toolchain provider. For example, on Debian or Ubuntu:

```shell
sudo apt install build-essential
```

On macOS, GCC can be installed with Homebrew using `brew install gcc`; use the installed versioned executable names where applicable. Follow the project instructions when a specific version is required.

## How to use

Prefer the project build system so include paths, flags, and link options remain consistent. For standalone host examples:

```shell
gcc -std=c11 -Wall -Wextra -o example example.c
g++ -std=c++17 -Wall -Wextra -o example example.cpp
```

Choose the language standard and options required by the project. For an Arm cross-compiler, see [Arm GNU Toolchain](./gcc-arm.md).
