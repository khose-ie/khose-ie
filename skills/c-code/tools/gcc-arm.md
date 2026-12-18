# Arm GNU Toolchain

The Arm GNU Toolchain provides GCC-based cross-compilers for Arm targets. Select the variant matching the target and ABI: `arm-none-eabi` is commonly used for bare-metal 32-bit Arm and Cortex-M firmware, while Arm Linux targets require a matching Linux-targeted toolchain.

## How to check

For a bare-metal `arm-none-eabi` toolchain:

```shell
arm-none-eabi-gcc --version
arm-none-eabi-g++ --version
arm-none-eabi-gcc -dumpmachine
```

Check the compiler selected by the project's build configuration as well as the executable on `PATH`. Toolchain prefixes vary by target; do not assume `arm-none-eabi` produces Linux executables.

## How to install

Install the project-approved version from the [Arm GNU Toolchain downloads](https://developer.arm.com/downloads/-/arm-gnu-toolchain-downloads), the platform package manager, or the target SDK provider. Select the archive for the host operating system and the correct target variant, then make its `bin` directory available on `PATH`.

Verify the version and prefix after installation. Some package managers distribute C and C++ support separately.

## How to use

Use the project's build system and toolchain file so CPU, ABI, include paths, linker script, startup code, and SDK settings match the board. To compile a C source file without linking:

```shell
arm-none-eabi-gcc -mcpu=cortex-m4 -mthumb -std=c11 -Wall -Wextra -c example.c -o example.o
```

`cortex-m4` is an example, not a default for every board. Select the target's actual CPU and ABI flags; a complete firmware image also needs the project's startup code, linker script, libraries, and device-specific configuration.
