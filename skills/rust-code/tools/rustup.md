# rustup

`rustup` is Rust's language and toolchain management toolkit. It installs Rust, manages multiple toolchains, adds targets, and installs components.

## How to check

Run:

```shell
rustup --version
```

Example output:

```shell
rustup 1.29.0 (28d1352db 2026-03-05)
info: This is the version for the rustup toolchain manager, not the rustc compiler.
info: the currently active `rustc` version is `rustc 1.96.0 (ac68faa20 2026-05-25)`
```

To check installed toolchains:

```shell
rustup toolchain list
```

## How to install

Install rustup from the Rust official installer:

```shell
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
```

Install a toolchain:

```shell
rustup toolchain install <toolchain>
```

## How to use

Common commands:

```shell
rustup update
rustup target add aarch64-unknown-linux-gnu
rustup component add clippy --toolchain stable
```

Set default or project-specific toolchain:

```shell
rustup default stable
rustup override set nightly
```

Remove a directory override:

```shell
rustup override unset
```

> [!IMPORTANT]
>
> Many projects use nightly Rust with `rustfmt`. Install the nightly toolchain for your target architecture when required.