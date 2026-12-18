# Rust Rules and Best Practices

## Code

### Async Rust

- [`async-async-fn-bounds`](rules/code/async-async-fn-bounds.md) - Use `AsyncFn`/`AsyncFnMut`/`AsyncFnOnce` bounds instead of `F: Fn() -> Fut, Fut: Future`
- [`async-broadcast-pubsub`](rules/code/async-broadcast-pubsub.md) - Use `broadcast` channel for pub/sub where all subscribers receive all messages
- [`async-bounded-channel`](rules/code/async-bounded-channel.md) - Use bounded channels to apply backpressure and prevent unbounded memory growth
- [`async-cancel-safety`](rules/code/async-cancel-safety.md) - Ensure futures used in `tokio::select!` branches are cancellation-safe
- [`async-cancellation-token`](rules/code/async-cancellation-token.md) - Use `CancellationToken` for graceful shutdown and task cancellation
- [`async-clone-before-await`](rules/code/async-clone-before-await.md) - Clone Arc/Rc data before await points to avoid holding references across suspension
- [`async-fn-in-trait`](rules/code/async-fn-in-trait.md) - Use native `async fn` in traits (stable 1.75) instead of the `async_trait` macro
- [`async-join-parallel`](rules/code/async-join-parallel.md) - Use `join!` or `try_join!` for concurrent independent futures
- [`async-joinset-structured`](rules/code/async-joinset-structured.md) - Use `JoinSet` for managing dynamic collections of spawned tasks
- [`async-mpsc-queue`](rules/code/async-mpsc-queue.md) - Use `mpsc` channels for async message queues between tasks
- [`async-no-lock-across-await`](rules/code/async-no-lock-across-await.md) - Never hold `Mutex`/`RwLock` across `.await`
- [`async-no-lock-await`](rules/code/async-no-lock-await.md) - Never hold `Mutex`/`RwLock` across `.await`
- [`async-oneshot-response`](rules/code/async-oneshot-response.md) - Use `oneshot` channel for request-response patterns
- [`async-select-racing`](rules/code/async-select-racing.md) - Use `select!` to race futures and handle the first to complete
- [`async-spawn-blocking`](rules/code/async-spawn-blocking.md) - Use `spawn_blocking` for CPU-intensive work
- [`async-tokio-fs`](rules/code/async-tokio-fs.md) - Use `tokio::fs` instead of `std::fs` in async code
- [`async-tokio-runtime`](rules/code/async-tokio-runtime.md) - Configure Tokio runtime appropriately for your workload
- [`async-try-join`](rules/code/async-try-join.md) - Use `try_join!` for concurrent fallible operations with early return on error
- [`async-watch-latest`](rules/code/async-watch-latest.md) - Use `watch` channel for sharing the latest value with multiple observers



### Closure

- [`closure-disjoint-capture`](rules/code/closure-disjoint-capture.md) - Capture only what you use; lean on edition-2021 disjoint closure captures
- [`closure-fn-trait-bounds`](rules/code/closure-fn-trait-bounds.md) - Require the least restrictive `Fn` trait a callback needs (`FnOnce` ⊇ `FnMut` ⊇ `Fn`)
- [`closure-impl-fn-return`](rules/code/closure-impl-fn-return.md) - Return closures as `impl Fn`/`FnMut`/`FnOnce`, not `Box<dyn Fn>`
- [`closure-move-capture`](rules/code/closure-move-capture.md) - Use `move` for closures that outlive the current scope; clone before `move` to keep the original
- [`closure-static-vs-dyn`](rules/code/closure-static-vs-dyn.md) - Accept `impl Fn` (generic) for hot callbacks; use `&dyn Fn`/`Box<dyn Fn>` to cut code size or to store them



### Collections

- [`collection-binaryheap`](rules/code/collection-binaryheap.md) - Use `BinaryHeap` for a priority queue or repeated max-extraction
- [`collection-map-choice`](rules/code/collection-map-choice.md) - Pick the map by access pattern: `HashMap` (fast, unordered), `BTreeMap` (sorted / range queries), `IndexMap` (insertion order)
- [`collection-seq-choice`](rules/code/collection-seq-choice.md) - Default to `Vec`; use `VecDeque` for queue/deque behaviour; avoid `LinkedList`
- [`collection-set-membership`](rules/code/collection-set-membership.md) - Use `HashSet`/`BTreeSet` for membership tests and dedup, not linear `Vec::contains`



### Concurrency

- [`concurrency-rayon-par-iter`](rules/code/concurrency-rayon-par-iter.md) - Use rayon's `par_iter()` for CPU-bound data parallelism
- [`concurrency-scoped-threads`](rules/code/concurrency-scoped-threads.md) - Use `std::thread::scope` to borrow stack data across threads
- [`concurrency-atomic-ordering`](rules/code/concurrency-atomic-ordering.md) - Use the weakest correct memory `Ordering` for every atomic operation
- [`concurrency-thread-local`](rules/code/concurrency-thread-local.md) - Prefer `thread_local!` with `Cell`/`RefCell` over `static mut`



### Const

- [`const-block`](rules/code/const-block.md) - Use inline `const { }` blocks for compile-time evaluation and assertions
- [`const-fn`](rules/code/const-fn.md) - Make functions `const fn` when they can run at compile time
- [`const-generics`](rules/code/const-generics.md) - Parameterize over values with const generics `<const N: usize>`
- [`const-vs-static`](rules/code/const-vs-static.md) - Use `const` for an inlined value and `static` for a single addressed instance



### Control Flow

- [`control-iter-over-index`](rules/code/control-iter-over-index.md) - Prefer iterating over collections directly instead of using index-based loops

### Formatting

- [`format-block-line`](rules/code/format-block-line.md) - Separate control-flow blocks and logical statement groups with a single blank line

### Conversions

- [`convert-tryfrom-fallible`](rules/code/convert-tryfrom-fallible.md) - Implement `TryFrom` for fallible conversions instead of ad-hoc conversion functions
- [`convert-fromstr-parsing`](rules/code/convert-fromstr-parsing.md) - Implement `FromStr` to enable `str::parse` for string-to-type conversions
- [`convert-asmut-mutable`](rules/code/convert-asmut-mutable.md) - Accept `impl AsMut<T>` for flexible mutable borrowed inputs instead of concrete mutable references

### Macros

- [`macro-prefer-functions`](rules/code/macro-prefer-functions.md) - Reach for a macro only when a function or generic cannot express it
- [`macro-rules-hygiene`](rules/code/macro-rules-hygiene.md) - Rely on `macro_rules!` hygiene and use `$crate` for paths to your crate's items
- [`macro-fragment-specifiers`](rules/code/macro-fragment-specifiers.md) - Capture with precise fragment specifiers, not raw `:tt`, where you can
- [`macro-export-crate-path`](rules/code/macro-export-crate-path.md) - Export declarative macros with `#[macro_export]` and a clean import path
- [`macro-private-helpers`](rules/code/macro-private-helpers.md) - Hide macro-generated helper items behind a `#[doc(hidden)] pub mod __private`
- [`macro-proc-two-crate`](rules/code/macro-proc-two-crate.md) - Put procedural macros in a dedicated `proc-macro = true` crate and re-export from the facade
- [`macro-proc-syn-quote`](rules/code/macro-proc-syn-quote.md) - Build procedural macros with `syn`, `quote`, and `proc-macro2`
- [`macro-proc-error-spans`](rules/code/macro-proc-error-spans.md) - Report proc-macro errors as spanned compile errors, never by panicking



### Memory Management

- [`mem-avoid-format`](rules/code/mem-avoid-format.md) - Avoid `format!()` when string literals work
- [`mem-box-large-variant`](rules/code/mem-box-large-variant.md) - Box large enum variants to reduce overall enum size
- [`mem-boxed-slice`](rules/code/mem-boxed-slice.md) - Use `Box<[T]>` instead of `Vec<T>` for fixed-size heap data
- [`mem-clone-from`](rules/code/mem-clone-from.md) - Use `clone_from()` to reuse allocations when repeatedly cloning
- [`mem-compact-string`](rules/code/mem-compact-string.md) - Use compact string types for memory-constrained string storage
- [`mem-drop-order`](rules/code/mem-drop-order.md) - Know and control drop order: struct fields drop top-to-bottom, locals in reverse
- [`mem-no-collect-intermediate`](rules/code/mem-no-collect-intermediate.md) - Avoid collecting intermediate results into memory when unnecessary
- [`mem-no-dyn-alloc-trait`](rules/code/mem-no-dyn-alloc-trait.md) - Avoid dynamic allocation for trait objects when possible
- [`mem-no-excessive-clone`](rules/code/mem-no-excessive-clone.md) - Avoid excessive cloning of values, prefer borrowing or references when possible
- [`mem-no-format-hot-path`](rules/code/mem-no-format-hot-path.md) - Avoid using `format!` in performance-critical paths; prefer stack-allocated formatting or pre-allocated buffers
- [`mem-reuse-collections`](rules/code/mem-reuse-collections.md) - Clear and reuse collections instead of creating new ones in loops
- [`mem-slice-over-vec`](rules/code/mem-slice-over-vec.md) - Prefer slicing over creating new `Vec` instances when possible
- [`mem-smaller-integers`](rules/code/mem-smaller-integers.md) - Use appropriately-sized integers to reduce memory footprint
- [`mem-str-over-string`](rules/code/mem-str-over-string.md) - Prefer `&str` over `String` when possible to avoid unnecessary heap allocation
- [`mem-take-replace`](rules/code/mem-take-replace.md) - Use `mem::take` / `mem::replace` to move a value out of a `&mut` without cloning
- [`mem-with-capacity`](rules/code/mem-with-capacity.md) - Use `with_capacity()` when size is known
- [`mem-write-over-format`](rules/code/mem-write-over-format.md) - Use `write!()` into existing buffers instead of `format!()` allocations
- [`mem-zero-copy`](rules/code/mem-zero-copy.md) - Use zero-copy patterns with slices and `Bytes`

### Number Safety

- [`num-cast-try-from`](rules/code/num-cast-try-from.md) - Avoid `as` for narrowing casts; use `From` for widening and `TryFrom` for narrowing
- [`num-float-compare`](rules/code/num-float-compare.md) - Don't compare floats with `==`; use a tolerance, and `total_cmp` for ordering
- [`num-nonzero`](rules/code/num-nonzero.md) - Use `NonZero*` types to forbid zero and unlock the niche optimization
- [`num-overflow-explicit`](rules/code/num-overflow-explicit.md) - Handle integer overflow explicitly: `checked_`/`saturating_`/`wrapping_`/`overflowing_`
- [`num-saturating-clamp`](rules/code/num-saturating-clamp.md) - Bound values with `clamp` and saturating arithmetic



### Ownership

- [`own-borrow-over-clone`](rules/code/own-borrow-over-clone.md) - Prefer `&T` borrowing over `.clone()`
- [`own-slice-over-vec`](rules/code/own-slice-over-vec.md) - Accept `&[T]` not `&Vec<T>`, `&str` not `&String`
- [`own-cow-conditional`](rules/code/own-cow-conditional.md) - Use `Cow<'a, T>` for conditional ownership
- [`own-arc-shared`](rules/code/own-arc-shared.md) - Use `Arc<T>` for thread-safe shared ownership
- [`own-rc-single-thread`](rules/code/own-rc-single-thread.md) - Use `Rc<T>` for shared ownership in single-threaded contexts
- [`own-refcell-interior`](rules/code/own-refcell-interior.md) - Use `RefCell<T>` for interior mutability in single-threaded code
- [`own-mutex-interior`](rules/code/own-mutex-interior.md) - Use `Mutex<T>` for interior mutability across threads
- [`own-rwlock-readers`](rules/code/own-rwlock-readers.md) - Use `RwLock<T>` when reads significantly outnumber writes
- [`own-copy-small`](rules/code/own-copy-small.md) - Implement `Copy` for small, simple types
- [`own-clone-explicit`](rules/code/own-clone-explicit.md) - Use explicit `Clone` for types where copying has meaningful cost
- [`own-move-large`](rules/code/own-move-large.md) - Move large types instead of copying; use `Box` if moves are expensive
- [`own-lifetime-elision`](rules/code/own-lifetime-elision.md) - Rely on lifetime elision rules; add explicit lifetimes only when required


### Pattern Match

- [`pattern-let-else`](rules/code/pattern-let-else.md) - Use `let ... else` for early-return pattern extraction
- [`pattern-matches-macro`](rules/code/pattern-matches-macro.md) - Use `matches!()` for boolean pattern tests
- [`pattern-if-let-chains`](rules/code/pattern-if-let-chains.md) - Use `if let` chains to combine pattern bindings and conditions
- [`pattern-exhaustive-enum`](rules/code/pattern-exhaustive-enum.md) - Match owned enums exhaustively; avoid catch-all `_` that hides new variants
- [`pattern-at-bindings`](rules/code/pattern-at-bindings.md) - Use `@` bindings to capture a value while matching it against a pattern



### Security

- [`security-no-sensitive-data`](rules/code/security-no-sensitive-data.md) - Never log secrets or PII; redact or skip them



### Trait

- [`trait-associated-type-vs-generic`](rules/code/trait-associated-type-vs-generic.md) - Use an associated type when each impl has exactly one output type; use a generic parameter when a type can implement the trait for many input types
- [`trait-blanket-impl`](rules/code/trait-blanket-impl.md) - Use a blanket impl `impl<T: Bound> Trait for T` to give behaviour to every type that satisfies a bound
- [`trait-coherence-newtype`](rules/code/trait-coherence-newtype.md) - Respect the orphan rule; wrap a foreign type in a newtype to implement a foreign trait on it
- [`trait-default-methods`](rules/code/trait-default-methods.md) - Define a trait in terms of a few required methods plus defaulted ones built on top of them
- [`trait-dyn-vs-generic`](rules/code/trait-dyn-vs-generic.md) - Choose static dispatch (generics / `impl Trait`) vs dynamic dispatch (`dyn Trait`) deliberately
- [`trait-object-safety`](rules/code/trait-object-safety.md) - Keep a trait dyn-compatible (object-safe) when you need `dyn Trait`



### Type

- [`type-newtype-ids`](rules/code/type-newtype-ids.md) - Wrap IDs in newtypes: `UserId(u64)`
- [`type-newtype-validated`](rules/code/type-newtype-validated.md) - Use newtypes to enforce validation at construction time
- [`type-enum-states`](rules/code/type-enum-states.md) - Use enums for mutually exclusive states
- [`type-option-nullable`](rules/code/type-option-nullable.md) - Use `Option<T>` for values that might not exist
- [`type-result-fallible`](rules/code/type-result-fallible.md) - Use `Result<T, E>` for operations that can fail
- [`type-phantom-marker`](rules/code/type-phantom-marker.md) - Use `PhantomData` to express type relationships without runtime cost
- [`type-never-diverge`](rules/code/type-never-diverge.md) - Use `!` (never type) for functions that never return
- [`type-generic-bounds`](rules/code/type-generic-bounds.md) - Add trait bounds only where needed, prefer where clauses for readability
- [`type-no-stringly`](rules/code/type-no-stringly.md) - Avoid stringly-typed APIs; use enums, newtypes, or validated types
- [`type-repr-transparent`](rules/code/type-repr-transparent.md) - Use `#[repr(transparent)]` for newtypes in FFI contexts
- [`type-deref-coercion`](rules/code/type-deref-coercion.md) - Implement `Deref`/`DerefMut` only for smart-pointer and transparent wrapper types
- [`type-display-vs-debug`](rules/code/type-display-vs-debug.md) - Use `Display` for user-facing output and `Debug` for diagnostics; never swap them
- [`type-numeric-fmt`](rules/code/type-numeric-fmt.md) - Implement `LowerHex`, `UpperHex`, `Octal`, and `Binary` for numeric newtypes



### Unsafe Rust

- [`unsafe-safety-comment`](rules/code/unsafe-safety-comment.md) - Write a `// SAFETY:` comment above every `unsafe` block and a `# Safety` section in every `unsafe fn`.
- [`unsafe-minimize-scope`](rules/code/unsafe-minimize-scope.md) - Keep `unsafe` blocks as small as possible — mark only the operation that requires unsafety, not the surrounding safe code.
- [`unsafe-miri-ci`](rules/code/unsafe-miri-ci.md) - Run `cargo miri test` in CI for every crate that contains `unsafe` code.
- [`unsafe-maybeuninit`](rules/code/unsafe-maybeuninit.md) - Use `MaybeUninit<T>` for uninitialized memory; never use `mem::uninitialized()` or `mem::zeroed()` for types with validity invariants.
- [`unsafe-extern-block`](rules/code/unsafe-extern-block.md) - In Rust 2024, wrap `extern` blocks in `unsafe extern { }` and annotate each item as `safe` or `unsafe`.
- [`unsafe-send-sync-manual`](rules/code/unsafe-send-sync-manual.md) - Document the invariants when manually implementing `Send` or `Sync`; prefer letting the compiler derive them automatically.
- [`unsafe-no-mangle-unsafe`](rules/code/unsafe-no-mangle-unsafe.md) - In Rust 2024, write `#[unsafe(no_mangle)]`, `#[unsafe(export_name = "...")]`, and `#[unsafe(link_section = "...")]` — not the bare attribute forms.


## Design

### API Design

- [`api-builder-must-use`](rules/design/api-builder-must-use.md) - Mark builder methods with `#[must_use]` to prevent silent drops
- [`api-builder-pattern`](rules/design/api-builder-pattern.md) - Use Builder pattern for complex construction
- [`api-common-traits`](rules/design/api-common-traits.md) - Implement standard traits (Debug, Clone, PartialEq, etc.) for public types
- [`api-default-impl`](rules/design/api-default-impl.md) - Implement `Default` for types with sensible default values
- [`api-extension-trait`](rules/design/api-extension-trait.md) - Use extension traits to add methods to external types
- [`api-from-not-into`](rules/design/api-from-not-into.md) - Implement `From<T>`, not `Into<U>` - From gives you Into for free
- [`api-impl-asref`](rules/design/api-impl-asref.md) - Use `AsRef<T>` when you only need to borrow the inner data
- [`api-impl-fromiterator`](rules/design/api-impl-fromiterator.md) - Implement `FromIterator` and `Extend` for collection types, and `IntoIterator` for all three reference forms
- [`api-impl-into`](rules/design/api-impl-into.md) - Accept `impl Into<T>` for flexible APIs, implement `From<T>` for conversions
- [`api-must-use`](rules/design/api-must-use.md) - Mark types and functions with `#[must_use]` when ignoring results is likely a bug
- [`api-newtype-safety`](rules/design/api-newtype-safety.md) - Use newtypes to prevent mixing semantically different values
- [`api-non-exhaustive`](rules/design/api-non-exhaustive.md) - Use `#[non_exhaustive]` on public enums and structs for forward compatibility
- [`api-operator-overload`](rules/design/api-operator-overload.md) - Overload operators only when the semantics are natural and unsurprising
- [`api-parse-dont-validate`](rules/design/api-parse-dont-validate.md) - Parse into validated types at boundaries
- [`api-sealed-trait`](rules/design/api-sealed-trait.md) - Use sealed traits to prevent external implementations while allowing use
- [`api-typestate`](rules/design/api-typestate.md) - Use typestate pattern to encode state machine invariants in the type system

### Error Handling

- [`error-anyhow-app`](rules/design/error-anyhow-app.md) - Use `anyhow` for application error handling. `#std`
- [`error-context-chain`](rules/design/error-context-chain.md) - Add context with `.context()` or `.with_context()`
- [`error-custom-type`](rules/design/error-custom-type.md) - Define custom error types for domain-specific failures
- [`error-doc-errors`](rules/design/error-doc-errors.md) - Document error conditions with `# Errors` section in doc comments
- [`error-from-impl`](rules/design/error-from-impl.md) - Implement `From<E>` for error conversions to enable `?` operator
- [`error-lowercase-msg`](rules/design/error-lowercase-msg.md) - Start error messages lowercase, no trailing punctuation
- [`error-no-errors-drop`](rules/design/error-no-errors-drop.md) - Avoid dropping errors silently; handle or propagate them explicitly
- [`error-no-lazy-expect`](rules/design/error-no-lazy-expect.md) - Avoid using `lazy` `expect` messages; prefer early error handling with context
- [`error-no-panic-expected`](rules/design/error-no-panic-expected.md) - Avoid panicking in code paths where errors are expected; prefer `Result` or `Option`
- [`error-no-unwrap`](rules/design/error-no-unwrap.md) - Avoid using `unwrap`; prefer proper error handling with `Result` or `Option`
- [`error-question-mark`](rules/design/error-question-mark.md) - Use `?` operator for clean propagation
- [`error-source-chain`](rules/design/error-source-chain.md) - Preserve error chains with `#[source]` or `source()` method

### Name Rules

- [`name-acronym-word`](rules/design/name-acronym-word.md) - Treat acronyms as words in identifiers: `HttpServer`, not `HTTPServer`
- [`name-as-free`](rules/design/name-as-free.md) - `as_` prefix: free reference conversion
- [`name-consts-screaming`](rules/design/name-consts-screaming.md) - Use `SCREAMING_SNAKE_CASE` for constants and statics
- [`name-crate-no-rs`](rules/design/name-crate-no-rs.md) - Don't suffix crate names with `-rs` or `-rust`
- [`name-funcs-snake`](rules/design/name-funcs-snake.md) - Use `snake_case` for functions, methods, variables, and modules
- [`name-into-ownership`](rules/design/name-into-ownership.md) - Use `into_` prefix for ownership-consuming conversions
- [`name-is-has-bool`](rules/design/name-is-has-bool.md) - Use `is_`, `has_`, `can_`, `should_` prefixes for boolean-returning methods
- [`name-iter-convention`](rules/design/name-iter-convention.md) - Use iter/iter_mut/into_iter for iterator methods
- [`name-iter-method`](rules/design/name-iter-method.md) - Name iterator methods `iter()`, `iter_mut()`, and `into_iter()` consistently
- [`name-iter-type-match`](rules/design/name-iter-type-match.md) - Name iterator types after their source method
- [`name-no-get-prefix`](rules/design/name-no-get-prefix.md) - Omit get_ prefix for simple getters
- [`name-to-expensive`](rules/design/name-to-expensive.md) - Use `to_` prefix for expensive conversions that allocate or compute
- [`name-type-param-single`](rules/design/name-type-param-single.md) - Use single uppercase letters for type parameters: `T`, `E`, `K`, `V`
- [`name-types-camel`](rules/design/name-types-camel.md) - Use `UpperCamelCase` for types, traits, and enum names
- [`name-variants-camel`](rules/design/name-variants-camel.md) - Use `UpperCamelCase` for enum variants


## Documentation Rules

- [`doc-all-public`](rules/doc/doc-all-public.md) - Document all public items with `///` doc comments
- [`doc-module-inner`](rules/doc/doc-module-inner.md) - Use `//!` for module-level documentation
- [`doc-examples-section`](rules/doc/doc-examples-section.md) - Include `# Examples` with runnable code
- [`doc-errors-section`](rules/doc/doc-errors-section.md) - Include `# Errors` section for fallible functions
- [`doc-panics-section`](rules/doc/doc-panics-section.md) - Include `# Panics` section for functions that can panic
- [`doc-safety-section`](rules/doc/doc-safety-section.md) - Include `# Safety` section for unsafe functions
- [`doc-question-mark`](rules/doc/doc-question-mark.md) - Use `?` in examples, not `.unwrap()`
- [`doc-hidden-setup`](rules/doc/doc-hidden-setup.md) - Use `# ` prefix to hide example setup code
- [`doc-intra-links`](rules/doc/doc-intra-links.md) - Use intra-doc links to reference types and items
- [`doc-link-types`](rules/doc/doc-link-types.md) - Use intra-doc links to connect related types and functions
- [`doc-cargo-metadata`](rules/doc/doc-cargo-metadata.md) - Fill `Cargo.toml` metadata for published crates
- [`doc-crate-readme`](rules/doc/doc-crate-readme.md) - Unify the README and crate root docs with `#![doc = include_str!("../README.md")]`


## Project Rules

- [`project-avoid-mod-rs-dir`](rules/project/project-avoid-mod-rs-dir.md) - Avoid using mod.rs for multi-file modules
- [`project-bin-dir`](rules/project/project-bin-dir.md) - Put multiple binaries in src/bin/
- [`project-build-rs-minimal`](rules/project/project-build-rs-minimal.md) - Keep `build.rs` minimal, deterministic, and idempotent
- [`project-feature-additive`](rules/project/project-feature-additive.md) - Design Cargo features to be strictly additive
- [`project-flat-small`](rules/project/project-flat-small.md) - Keep small projects flat
- [`project-lib-main-split`](rules/project/project-lib-main-split.md) - Keep `main.rs` minimal, logic in `lib.rs`
- [`project-mod-by-feature`](rules/project/project-mod-by-feature.md) - Organize modules by feature, not type
- [`project-msrv-declare`](rules/project/project-msrv-declare.md) - Declare `rust-version` (MSRV) in Cargo.toml and test it in CI
- [`project-prelude-module`](rules/project/project-prelude-module.md) - Create prelude module for common imports
- [`project-pub-crate-internal`](rules/project/project-pub-crate-internal.md) - Use pub(crate) for internal APIs
- [`project-pub-super-parent`](rules/project/project-pub-super-parent.md) - Use pub(super) for parent-only visibility
- [`project-pub-use-reexport`](rules/project/project-pub-use-reexport.md) - Use pub use for clean public API
- [`project-workspace-deps`](rules/project/project-workspace-deps.md) - Use workspace dependency inheritance for consistent versions across crates
- [`project-workspace-large`](rules/project/project-workspace-large.md) - Use workspaces for large projects


## Static Analysis Rules

- [`lint-deny-correctness`](rules/static-analysis/lint-deny-correctness.md) - `#![deny(clippy::correctness)]`
- [`lint-warn-suspicious`](rules/static-analysis/lint-warn-suspicious.md) - Enable clippy::suspicious for likely bugs
- [`lint-warn-style`](rules/static-analysis/lint-warn-style.md) - Enable clippy::style for idiomatic code
- [`lint-warn-complexity`](rules/static-analysis/lint-warn-complexity.md) - Enable clippy::complexity for simpler code
- [`lint-warn-perf`](rules/static-analysis/lint-warn-perf.md) - Enable clippy::perf for performance improvements
- [`lint-pedantic-selective`](rules/static-analysis/lint-pedantic-selective.md) - Enable clippy::pedantic selectively
- [`lint-missing-docs`](rules/static-analysis/lint-missing-docs.md) - Warn on missing documentation for public items
- [`lint-unsafe-doc`](rules/static-analysis/lint-unsafe-doc.md) - Require documentation for unsafe blocks
- [`lint-cargo-metadata`](rules/static-analysis/lint-cargo-metadata.md) - Enable clippy::cargo for published crates
- [`lint-rustfmt-check`](rules/static-analysis/lint-rustfmt-check.md) - Run cargo fmt --check in CI
- [`lint-workspace-lints`](rules/static-analysis/lint-workspace-lints.md) - Configure lints at workspace level for consistent enforcement
- [`lint-cfg-check`](rules/static-analysis/lint-cfg-check.md) - Enable `unexpected_cfgs` and declare known cfgs to catch feature-gate typos
- [`lint-clippy-nursery-selected`](rules/static-analysis/lint-clippy-nursery-selected.md) - Enable high-value `clippy::nursery` lints selectively, not the whole group


## Testing Rules

- [`test-arrange-act-assert`](rules/test/test-arrange-act-assert.md) - Structure tests with clear Arrange, Act, Assert sections
- [`test-cfg-test-module`](rules/test/test-cfg-test-module.md) - Put unit tests in `#[cfg(test)] mod tests { }` within each module
- [`test-criterion-bench`](rules/test/test-criterion-bench.md) - Use `criterion` for benchmarking
- [`test-descriptive-names`](rules/test/test-descriptive-names.md) - Use descriptive test names that explain what is being tested
- [`test-doctest-examples`](rules/test/test-doctest-examples.md) - Keep documentation examples as executable doctests
- [`test-fixture-raii`](rules/test/test-fixture-raii.md) - Use RAII pattern (Drop trait) for automatic test cleanup
- [`test-integration-dir`](rules/test/test-integration-dir.md) - Put integration tests in the `tests/` directory
- [`test-loom-concurrency`](rules/test/test-loom-concurrency.md) - Use `loom` to exhaustively test lock-free and concurrent code
- [`test-mock-traits`](rules/test/test-mock-traits.md) - Use traits for dependencies to enable mocking in tests
- [`test-mockall-mocking`](rules/test/test-mockall-mocking.md) - Use mockall for trait mocking
- [`test-proptest-properties`](rules/test/test-proptest-properties.md) - Use proptest for property-based testing
- [`test-should-panic`](rules/test/test-should-panic.md) - Use `#[should_panic]` to test that code panics as expected
- [`test-snapshot-testing`](rules/test/test-snapshot-testing.md) - Use snapshot testing (insta) for complex or serialized output
- [`test-tokio-async`](rules/test/test-tokio-async.md) - Use `#[tokio::test]` for async tests
- [`test-use-super`](rules/test/test-use-super.md) - Use `use super::*;` in test modules to access parent module items


