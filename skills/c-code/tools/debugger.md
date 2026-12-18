# Debuggers

Use a debugger compatible with the target and compiler, such as GDB, LLDB, or a vendor SDK debugger.

## How to check

```shell
gdb --version
lldb --version
```

Only the selected debugger needs to be installed. For a cross-target debugger, check the target-specific executable and version instead.

## How to install

Install the debugger from the platform package manager or the target toolchain/SDK vendor. Embedded debugging may also need a compatible debug server and probe.

## How to use

For a host debug build:

```shell
gdb ./build/<executable>
```

Use `lldb ./build/<executable>` when using LLDB. For embedded targets, follow the board and debugger documentation for connecting to the target, loading symbols, and flashing firmware.
