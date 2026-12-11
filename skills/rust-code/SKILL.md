---
name: rust-code
description: >
  Implements software features, modules, and refactors in idiomatic, production-ready Rust.
  Use when writing or modifying Rust code, resolving ownership or borrow-checker errors, designing APIs with traits and generics, handling errors with Result/thiserror/anyhow, writing async Rust with Tokio, improving performance, or running cargo, clippy, fmt, and test workflows.
  Also use when the user mentions Rust, Cargo, ownership, borrow checker, lifetimes, async Rust, clippy, or idiomatic Rust.
license: MIT
metadata: 
  version: 1.0.0
  author: Khose-ie<khose-ie@outlook.com>
---

# Rust Code Skill

The skill provides a comprehensive guide to write idiomatic, high-quality and production-ready Rust code.
It covers topics such as ownership and borrowing, lifetimes, error handling, async programming, performance optimization, and best practices for using `Cargo`, `Clippy`, and `Rustfmt`.

Rust could be divided into two parts: general Rust (with std) and embedded-specific Rust (no-std).
Always use no-std for embedded mcu development and use std for embedded Linux development or general-purpose applications.
Some rules are common, some rules are only for std, some rules are only for no-std. Rules only for std are marked as `#only-for-std`, and rules only for no-std are marked as `#only-for-no-std`, rules for common without any marks.



The skill mainly includes the following parts:

- Setup, includes the check and installation guide of compiler toolchains, package management toolkit, static analysis tools and unit testing tools. Please refer to `setup.md`.

- Rules, includes the rules in Rust programming, including code best practices (ownership and borrowing, memory optimization, concurrency and async), API design and error handling, documentation, project organization, static analysis and testing. Please refer to `rules.md`.



## Mandatory Rust Project Bootstrap Gate

Before writing any Rust source code, the AI MUST inspect and complete the following checklist.

| Check | Requirement |
| --- | --- |
| Toolchain | `rust-toolchain.toml` exists and defines required rustfmt/clippy components |
| Formatting | Root `rustfmt.toml` exists; if provided by this skill, copy it unchanged unless documented otherwise |
| Git attributes | Root `.gitattributes` exists and is copied from skill assets when absent |
| Workspace | Root `Cargo.toml` and members are valid |
| Ignore | `target/` is ignored |
| Tools | `cargo`, `rustfmt`, and `clippy` are available |

Rules:

1. This checklist is blocking. MUST NOT start source-code implementation until every applicable item is present or explicitly waived by the user.
2. Before editing source code, report the checklist result as:
   - `PASS`: all required items exist
   - `FIXED`: missing items were added
   - `BLOCKED`: a required item cannot be completed
3. After bootstrap, use the project-defined toolchain:
   - `cargo fmt --all`
   - `cargo test --workspace`
   - `cargo clippy --workspace --all-targets -- -D warnings`
4. Never interpret “run rustfmt” as satisfying the project configuration requirement.
5. Before final delivery, verify:
   - `rust-toolchain.toml`
   - `rustfmt.toml`
   - `.gitattributes`
   - `.gitignore`
   still exist and the formatting check passes.



## Rule Retrieval

This skill provides Rust language reference knowledge. It does not control the implementation workflow. When another skill, such as `software-implementation`, controls the implementation process, follow that skill's stages and use this skill only to obtain Rust-specific knowledge.

When retrieving rules:

1. Determine the task category and target environment (common, std, no_std, or a specific package/target).
2. Consult `rules.md` to identify the directly related rule files.
3. Read only the directly related rule files and their `See Also` references that are necessary for the task.
4. Do not load the entire rule collection unless the task requires a broad review.
5. Prefer project conventions and higher-priority repository instructions when they conflict with a general Rust rule.
6. Apply environment-specific rules only to their applicable target:
   - Rules marked `#only-for-std` apply to std and embedded Linux contexts.
   - Rules marked `#only-for-no-std` apply to bare-metal or embedded MCU contexts.
   - Rules without an environment mark apply to both contexts unless their implementation is unavailable.



## Task to Rule Mapping

Use this mapping to locate the most relevant rules before reading detailed rule files:

| Task | Primary Rule Categories |
| --- | --- |
| Diagnose ownership, borrowing, lifetime, move, copy, clone, or reference issues | Code: Ownership, Memory Management, Lifetime |
| Add or refactor collections, iterators, pattern matching, closures, macros, or control flow | Code: Collections, Memory Management, Pattern Match, Closure, Macros, Control Flow |
| Design public APIs, traits, generics, builders, newtypes, conversions, or operator behavior | Design: API Design, Name Rules, Trait, Type |
| Handle `Result`, `Option`, custom errors, `?`, error context, panics, or error documentation | Design: Error Handling; Code: Pattern Match; Documentation |
| Implement or debug async or concurrent operations | Code: Async Rust, Concurrency, Closure, Memory Management |
| Change Cargo packages, features, workspaces, MSRV, dependencies, or build scripts | Setup; Project; Static Analysis |
| Organize modules, binaries, library entry points, visibility, or prelude modules | Project |
| Improve Rust documentation, comments, examples, links, or public API docs | Documentation |
| Add unit, integration, property, mock, async, snapshot, or benchmark tests | Test |
| Address Clippy, rustfmt, metadata, lint configuration, or CI static-analysis failures | Static Analysis |
| Work with unsafe code, FFI, `Send`/`Sync`, `MaybeUninit`, or Miri | Code: Unsafe Rust; Static Analysis; Documentation |
| Optimize CPU, memory, allocation, collections, or hot paths | Code: Memory Management, Number Safety, Concurrency; Static Analysis: Performance |
| Add secure handling for secrets, personal data, permissions, or sensitive information | Code: Security; Design: API Design |
