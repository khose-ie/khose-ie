# rustc

`rustc` is the Rust language compiler.

## How to check

Run:

```shell
rustc --version
```

Example output:

```shell
rustc 1.96.0 (ac68faa20 2026-05-25)
```

## How to install

`rustc` is normally installed together with `rustup`.

If needed, install it manually:

```shell
rustup component add rustc
```

## How to use

Compile a standalone Rust source file:

```shell
rustc main.rs -o main
```

This creates an executable named `main`. For Cargo projects, use Cargo commands instead.