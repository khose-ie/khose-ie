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



### Workspace Configuration

Use a Cargo workspace when a repository contains multiple related packages that should share a build context and dependency resolution.

Create a workspace root at the repository root with a `Cargo.toml` containing a `[workspace]` table:

```toml
[workspace]
members = [
    "crates/app",
    "crates/core",
]
resolver = "3"
```



A workspace can also include packages under a path glob:

```toml
[workspace]
members = ["crates/*"]
exclude = ["crates/experimental"]
resolver = "3"
```

Use `resolver = "3"` for projects using a current compatible Rust toolchain. For an existing workspace, keep its established resolver unless the project intentionally performs an MSRV or dependency-resolution upgrade.



Every member package must contain its own `Cargo.toml`:

```toml
[package]
name = "app"
version = "0.1.0"
edition = "2024"

[dependencies]
core = { path = "../core" }
serde = { workspace = true }
```



To share dependency versions across workspace members, declare them in the workspace root:

```toml
[workspace.dependencies]
serde = "1"
tokio = { version = "1", features = ["rt-multi-thread", "macros"] }
```



Member packages opt into workspace dependencies with `workspace = true`:

```toml
[dependencies]
serde = { workspace = true }
tokio = { workspace = true }
```



Add a workspace package automatically by running the relevant cargo command inside a `crates/` subdirectory:

```shell
cargo new crates/<package-name>
cargo init --lib crates/<package-name>
```

The workspace automatically discovers the package if it matches a `members` glob or if it is added beneath a virtual manifest. If an explicit `members` list is used, add the package path to that list.



Verify workspace membership and resolved metadata:

```shell
cargo metadata --no-deps --format-version 1
cargo tree --workspace
```



For workspace-level operations:

```shell
cargo check --workspace --all-targets
cargo build --workspace
cargo test --workspace
cargo fmt --workspace --all
cargo clippy --workspace --all-targets
```



Use `-p <package-name>` to limit an operation to one member:

```shell
cargo check -p <package-name>
cargo test -p <package-name>
cargo run -p <package-name>
cargo clippy -p <package-name>
```



When a workspace package is intended for publication, ensure its package metadata is complete and publish packages in dependency order:

```shell
cargo package -p <package-name>
cargo publish -p <package-name>
```

### Crates.io Dependency Patches

Use `[patch.crates-io]` in the workspace root `Cargo.toml` to replace a crates.io dependency with a local checkout or a different registry source for development and testing.

It always be used in the workspace that the workspace has many crates will be publish to crates.io, and you want to dependent crates in this workspace with `crate = "1.0"` instead of `crate = { path = "../other/crate" }`.
This ensures that the workspace members use the published version of the crate rather than a local path dependency.

Replace a crates.io dependency with a local package:

```toml
[patch.crates-io]
serde = { path = "../vendor/serde" }
```

Replace a dependency with a Git revision:

```toml
[patch.crates-io]
serde = { git = "https://github.com/serde-rs/serde", branch = "master" }
```

Cargo applies the patch to dependencies with the matching crate name. A patch does not change package names or versions unconditionally: the patched source must provide the requested crate name, and its package version must satisfy the dependency requirement.

Patch configuration can also be added to `.cargo/config.toml`, but putting it in the workspace `Cargo.toml` keeps the override visible to all packages and reproducible for workspace contributors.

Before merging or publishing, remove temporary patches and verify dependency resolution with no local overrides:

```shell
cargo update
cargo tree --workspace
```

Do not commit a local `[patch.crates-io]` intended only for debugging. Publishing a package with a committed local patch may make the published package unusable outside the workspace and can affect the crate's metadata and resolver behavior.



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
