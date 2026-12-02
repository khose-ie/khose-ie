# rustfmt

`rustfmt` is Rust's code formatting toolkit.

## How to check

Check that Rustfmt is available from nightly:

```shell
rustfmt +nightly --version
```

Check formatting without modifying files:

```shell
cargo +nightly fmt --all -- --check
```

The command exits successfully when files are already formatted.

## How to install

After installing the nightly toolchain, add Rustfmt:

```shell
rustup component add rustfmt --toolchain nightly
```

If the project uses another toolchain, replace `nightly` with that toolchain.

## How to use

From the workspace root (where `Cargo.toml` exists):

```shell
cargo +nightly fmt --all
```

Rustfmt uses `rustfmt.toml` or `.rustfmt.toml` when present. Follow project formatting configuration.