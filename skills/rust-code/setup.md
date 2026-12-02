# Rust Environment Setup

This document defines how to set up and operate a Rust development environment. It covers toolchain installation, project initialization, package management, building, running, formatting, static analysis, debugging, and testing.



## Required Tools

Install and maintain the following tools:

| Tool | Purpose | Details |
| --- | --- | --- |
| [`rustup`](./tools/rustup.md) | Install and manage Rust toolchains, targets, and components | Required |
| [`rustc`](./tools/rustc.md) | Compile Rust source code | Normally installed by `rustup` |
| [`cargo`](./tools/cargo.md) | Manage packages, dependencies, builds, executions, and tests | Required |
| [`rustfmt`](./tools/rustfmt.md) | Format Rust source code | Add for the active toolchain |
| [`clippy`](./tools/clippy.md) | Run built-in Rust lints and static analysis | Add for the active toolchain |



Before implementation, verify the tools according to the instructions in their respective documentation.

On Windows, macOS, or Linux, prefer installing Rust through `rustup`. When the project defines a toolchain in `rust-toolchain.toml`, `rustup` automatically selects or downloads the required toolchain.



## Project Configuration

A Rust package is initialized from a directory containing `Cargo.toml`.



### Check Before Initialization

- If `Cargo.toml` exists, the project is already initialized.
- If only source directories or files exist, add a Cargo package configuration.
- If the directory does not exist, create one with Cargo.



Initialize the current directory:

```shell
cargo init
```



Create a new package in a new directory:

```shell
cargo new <project-directory>
```



Create a library instead of a binary package:

```shell
cargo init --lib
```



### Toolchain Configuration

For reproducible builds, define the project's toolchain in `rust-toolchain.toml`:

```toml
[toolchain]
channel = "stable"
components = ["rustfmt", "clippy"]
```



Use a named or dated toolchain only when the project explicitly requires one:

```shell
rustup toolchain install nightly
rustup component add rustfmt clippy --toolchain nightly
```

Avoid changing the global default toolchain solely for one project; use `rustup override set` or a project-local `rust-toolchain.toml` instead.



### Repository Configuration

Create or verify the following project-level configuration files:

- `Cargo.toml`: Package metadata, dependencies, features, targets, and build settings.
- `rustfmt.toml`: Rustfmt formatting behavior.
- `.gitattributes`: Git text and line-ending behavior.
- `rust-toolchain.toml`: Project-specific Rust toolchain and components.



Copy the repository-provided formatting and Git configuration from the skill directory when they do not already exist:

```shell
cp skills/rust-code/assets/rustfmt.toml ./rustfmt.toml
cp skills/rust-code/assets/.gitattributes ./.gitattributes
```



If an existing project configuration differs, preserve it and only update it when it conflicts with the project's requirements or repository conventions.

The repository's `rustfmt.toml` enables nightly-only formatting options and `AlwaysNextLine` brace style. Use the configured nightly toolchain when formatting this project:

```shell
cargo +nightly fmt --all
```



## Package Management

Cargo manages dependencies and package metadata through `Cargo.toml`. `Cargo.lock` records resolved versions for applications and should normally be committed. Library projects may also commit `Cargo.lock` when workspace or reproducibility requirements call for it.



Add a dependency:

```shell
cargo add <dependency-name>
```



Add a dependency with a specific feature set:

```shell
cargo add <dependency-name> --features <feature-1>,<feature-2>
```



Update dependencies within the constraints in `Cargo.toml`:

```shell
cargo update
```



Remove a dependency:

```shell
cargo remove <dependency-name>
```



Inspect the resolved dependency graph:

```shell
cargo tree
```

Before adding a dependency, check whether the project already provides equivalent functionality and whether the dependency is compatible with its Rust version, target platform, feature model, and license requirements.



## Compiling and Checking



Use `cargo check` for a fast type and borrow-check pass without producing the final executable:

```shell
cargo check
```



Check all workspace packages, targets, and features:

```shell
cargo check --workspace --all-targets --all-features
```



Build the package for development:

```shell
cargo build
```



Build an optimized release binary:

```shell
cargo build --release
```



For a specific package in a workspace:

```shell
cargo check -p <package-name>
cargo build -p <package-name>
```



Build output is written to `target/` by default.



## Running

Run the default binary package:

```shell
cargo run
```



Pass command-line arguments after `--`:

```shell
cargo run -- <arguments>
```



Run a named binary or example:

```shell
cargo run --bin <binary-name>
cargo run --example <example-name>
```



Run an optimized binary:

```shell
cargo run --release
```



## Formatting

Check formatting without changing files:

```shell
cargo fmt --all -- --check
```



Format all workspace source files:

```shell
cargo fmt --all
```



If the project rustfmt configuration uses nightly-only options, use the configured nightly toolchain:

```shell
cargo +nightly fmt --all -- --check
cargo +nightly fmt --all
```



## Static Analysis

Run Clippy for the default package and targets:

```shell
cargo clippy
```



Run Clippy across the workspace and all targets:

```shell
cargo clippy --workspace --all-targets
```



Enable only project-approved lint levels. To fail on warnings in CI:

```shell
cargo clippy --workspace --all-targets -- -D warnings
```



Do not suppress diagnostics by changing lint levels or adding `allow` attributes without understanding the underlying issue.



## Debugging

For a development build, run the program and enable detailed panic backtraces:

```shell
RUST_BACKTRACE=1 cargo run
```



Enable full backtraces:

```shell
RUST_BACKTRACE=full cargo run
```



Use the environment variable temporarily or add it to the project launch configuration. Backtraces do not change runtime behavior, but they may expose internal details in logs.



For interactive debugging, run the binary under a debugger such as `lldb` or `gdb`:

```shell
cargo build
lldb target/debug/<binary-name>
```

Or use the VS Code debugging configuration provided by the project. Do not use release builds for ordinary debugging unless the issue only occurs in an optimized build.



## Testing

Run all tests in the current package:

```shell
cargo test
```



Run a test by name filter:

```shell
cargo test <test-name>
```



Run tests without hiding standard output:

```shell
cargo test -- --nocapture
```



Run unit and integration tests across all workspace packages:

```shell
cargo test --workspace
```



Run documentation tests:

```shell
cargo test --doc
```



For a CI or pre-change validation command, use the smallest relevant test set first, then expand to workspace tests when the change affects shared code.
