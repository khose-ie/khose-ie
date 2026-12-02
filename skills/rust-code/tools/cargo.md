# cargo

`cargo` is Rust's package management and build toolkit.

## How to check

Run:

```shell
cargo --version
```

Example output:

```shell
cargo 1.96.0 (30a34c682 2026-05-25)
```

## How to install

`cargo` is normally installed together with `rustup`.

If needed, install it manually:

```shell
rustup component add cargo
```

## How to use

From a directory containing `Cargo.toml`:

```shell
cargo build
cargo run
cargo test
```

Cargo resolves dependencies from `Cargo.toml` and records resolved versions in `Cargo.lock`.