# clippy

Clippy is Rust's static analysis and lint toolkit.

## How to check

Run:

```shell
cargo clippy --version
```

## How to install

Install Clippy for the toolchain used by the project:

```shell
rustup component add clippy --toolchain stable
```

Replace `stable` with the project's toolchain when needed.

## How to use

Run Clippy for the workspace and all targets:

```shell
cargo clippy --workspace --all-targets
```

Treat warnings as errors (for example in CI):

```shell
cargo clippy --workspace --all-targets -- -D warnings
```

Review and fix diagnostics according to project coding rules.