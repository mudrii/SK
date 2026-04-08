# Rust Development Standards

Navigate to a project subdirectory before running commands. Check each project for its own `CLAUDE.md`.

## Environment

- Rust `1.94.1` / Cargo `1.94.1` on `darwin/arm64`
- Installed via Homebrew in this environment; `rustup` is not available by default
- Prefer Rust 2024 edition for new crates
- For existing projects, match the pinned edition, toolchain, runtime, lint, and formatting config in `Cargo.toml`, `rust-toolchain.toml`, `clippy.toml`, and `rustfmt.toml`
- Prefer declaring `rust-version` in `Cargo.toml` so MSRV is explicit

## Agent Workflow

- Inspect the workspace before editing: `Cargo.toml`, crate layout, local `CLAUDE.md`, `Makefile`, `justfile`, and existing tests
- Match existing project patterns unless the task explicitly asks for a migration or redesign
- Prefer the smallest coherent change that solves the problem cleanly
- Keep behavior changes, tests, and documentation in the same change
- If project conventions, architecture, or workflow expectations change, update `CLAUDE.md` and affected skills in the same change
- Do not rewrite unrelated code, rename modules casually, or introduce speculative abstractions
- Do not hardcode dependencies, environment behavior, ports, paths, URLs, credentials, or feature switches
- Pass dependencies explicitly through constructors, function arguments, or typed config
- Verify the finished change locally before handing it off

## Commands

Prefer project-provided targets first. Common Cargo commands:

```sh
cargo build
cargo check
cargo test
cargo fmt --all
cargo clippy --all-targets --all-features -- -D warnings
cargo doc --no-deps
```

Workspace variants when applicable:

```sh
cargo check --workspace --all-targets
cargo test --workspace
cargo fmt --all
cargo clippy --workspace --all-targets --all-features -- -D warnings
```

Use `cargo fix` only for targeted mechanical cleanup. For edition migrations, use `cargo fix --edition` and `cargo fix --edition-idioms`, then review the diff.

If features or public docs changed, also run:

```sh
cargo test --all-features
cargo test --no-default-features
cargo test --doc
cargo doc --no-deps
```

## Design

- Keep project structure clean and predictable
- Follow SRP: each module, type, and function should have one clear reason to change
- Follow DRY, but do not force abstractions that make the code harder to read
- Prefer domain-oriented modules over `utils`, `helpers`, `common`, `misc`, `manager`, or `service` dumping grounds
- Keep domain logic, I/O, transport, persistence, and presentation concerns clearly separated
- Design APIs to be open for extension and closed for modification: prefer composition, traits, enums, and additive configuration over branching sprawl and copy-paste forks
- Prefer dependency injection through constructors and arguments over globals, hidden singletons, or hardwired collaborators
- Use builders when construction has many optional fields or invariants

Typical layouts:

```text
src/main.rs
src/lib.rs
src/bin/
src/<domain>/
crates/<name>/
tests/
benches/
examples/
testdata/ or fixtures/
```

## Rust Style

- Write modern stable Rust and match the crate's edition and style
- Prefer Rust 2024 idioms in new code
- Prefer `match`, `if let`, `let ... else`, `matches!`, and iterator adapters over deeply nested branching
- Prefer types that encode intent: enums over strings, newtypes over loosely validated primitives, `Result` over sentinel values
- Arguments should convey meaning through types, not ambiguous `bool` flags or loosely interpreted `Option`s
- Prefer `&str`, `&[T]`, iterators, and borrowing over unnecessary allocations and cloning
- Use `struct` + `impl` first; introduce traits only when multiple implementations or consumer-side abstraction are real
- Prefer `From`/`TryFrom`, `AsRef`, and `Borrow` over ad hoc conversion helpers
- Prefer `OnceLock` and `LazyLock` from the standard library over extra lazy-init crates unless the project already standardized elsewhere
- Use `#[must_use]` where ignoring a value is likely a bug
- Avoid `Box<dyn Trait>` unless dynamic dispatch is actually required
- Avoid self-referential patterns and pinning complexity unless the problem truly requires them

## Readability And Comments

- Keep code readable; cleverness needs a measurable payoff
- Keep functions short, explicit, and focused on one job
- Use consistent formatting, indentation, and whitespace; let `rustfmt` define layout
- Use whitespace to separate ideas, not decorate code
- Prefer explicit imports over glob imports outside tests or prelude modules
- Comments should explain intent, invariants, tradeoffs, or non-obvious constraints
- Do not write comments that merely restate the code
- Keep comments accurate, specific, and close to the code they justify
- Document every `unsafe` block with a `SAFETY:` comment

## Public API

- Keep the public surface minimal and intentional
- Prefer private fields on public structs unless field access is deliberately part of the API
- Public types should implement standard traits when meaningful: `Debug`, `Clone`, `Eq`, `PartialEq`, `Hash`, `Default`, `Ord`, `PartialOrd`, `Display`
- Use `#[non_exhaustive]` for public enums and structs that are expected to grow
- Do not implement `Deref` for wrapper types unless they are genuinely pointer-like
- Avoid exposing unstable dependency types in public APIs when stable local types will do

## Errors

- Keep error handling clear, concise, and readable
- Internal APIs should return specific error types, not `String`
- Use `thiserror` for typed application or library errors when appropriate
- Use `anyhow` only at application boundaries, binaries, or orchestration layers
- Add actionable context at boundaries
- Do not `unwrap()` or `expect()` in production paths without a strong invariant and a comment
- Use `Option` only when absence is the whole story
- Panics are for programmer bugs and violated invariants, not expected failures

## Types And Safety

- Prefer compile-time guarantees over runtime checks whenever practical
- Make invalid states unrepresentable with enums, newtypes, constructors, and validated inputs
- Keep types strict and explicit; avoid stringly typed state and loosely shaped maps where a real type belongs
- Prefer immutable bindings; use `mut` only when it improves clarity
- Isolate `unsafe`, minimize it, and wrap it in safe APIs

## Concurrency

- Use concurrency only when it materially improves throughput, latency, or structure
- Prefer ownership transfer or message passing over shared mutable state
- Public types should be `Send` and `Sync` where possible unless thread affinity is required
- Choose primitives deliberately: `std::sync` for sync code, runtime-aware primitives for async code
- Never hold a lock across `.await` unless unavoidable and clearly documented
- Do not spawn detached background tasks without an owner, shutdown path, and error handling
- Match the existing async runtime; do not add `tokio` to a sync project casually
- Avoid blocking inside async tasks; use `spawn_blocking` or a dedicated worker when needed

## Testing

- Test everything you write
- TDD is the default workflow: write or update the failing test first, then implement
- Use ATDD extensively for user-visible behavior, acceptance flows, and cross-boundary scenarios
- Keep unit tests near the code; put integration tests in `tests/`
- Prefer behavior-focused tests over implementation-coupled mocks
- Make time, randomness, filesystem, and network dependencies deterministic
- Async tests must avoid sleep-based flakiness
- Public APIs should have rustdoc examples; keep doctests passing
- If README code is user-facing, consider including it in doctests with `#[cfg(doctest)]`
- Test relevant feature combinations, not only default features
- Benchmark only hot paths; use Criterion or the project's existing benchmark setup on stable Rust

Minimum local gate before finishing work:

```sh
cargo fmt --all
cargo clippy --all-targets --all-features -- -D warnings
cargo test
```

If custom `cfg`s are used, declare them explicitly and prefer stable `check-cfg` support.

## Tooling

- Use linting and static analysis as part of normal development, not just before release
- Do not silence lints casually; fix the code or document why the lint is wrong
- Prefer narrowly scoped `#[expect(...)]` or `#[allow(...)]` with rationale over broad suppression
- Match existing project choices for logging, tracing, config, serialization, database, and CLI libraries

## Project Profiles

- **Library crates**: small stable APIs, typed errors, strong rustdoc, additive features, no leaked internals
- **Backend services**: fail fast on invalid config, propagate cancellation and timeouts, use structured logs and metrics, keep transport and domain separate
- **CLI apps**: stable exit codes, clear stderr errors, no non-TTY assumptions, machine-readable output only when intentionally designed
- **Embedded / systems**: minimize allocation, document memory and interrupt assumptions, keep `unsafe` and FFI boundaries narrow, prefer `core`/`alloc`-friendly designs when `std` is not guaranteed

## Review Rejects

Unnecessary dependencies · speculative abstractions · hidden coupling · hardcoded values or dependencies · large unrelated diffs · `unwrap()` in production paths · undocumented `unsafe` · detached tasks · lock held across `.await` · blocking inside async · stringly typed state · transport types leaking into domain logic · missing tests · missing docs for public APIs · untested feature flags · ignored Clippy findings · secrets in code
