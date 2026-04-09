# Rust Development Standards

Navigate to a project subdirectory before running commands. Check each project for its own `CLAUDE.md`.

## Environment

- Rust 1.94.1 / Cargo 1.94.1 on darwin/arm64
- Installed via Homebrew; `rustup` is not available by default
- Prefer Rust 2024 edition for new crates
- Match pinned edition, toolchain, and config in existing projects (`Cargo.toml`, `rust-toolchain.toml`, `clippy.toml`, `rustfmt.toml`)
- Declare `rust-version` in `Cargo.toml` for explicit MSRV

## Agent Workflow

- Inspect `Cargo.toml`, crate layout, local CLAUDE.md, Makefile/justfile, tests before editing
- Match existing patterns; prefer smallest coherent change
- Keep behavior changes, tests, and docs in the same change
- Pass dependencies explicitly; do not hardcode ports, paths, URLs, credentials
- Verify locally before handing off

## Commands

```sh
cargo build
cargo check
cargo test
cargo nextest run                    # preferred: faster, better output
cargo fmt --all
cargo clippy --all-targets --all-features -- -D warnings
cargo doc --no-deps
cargo audit                          # vulnerability scan
cargo deny check                     # license + supply-chain policy
```

Workspace: add `--workspace` to check/test/nextest/clippy. Feature/doc changes: also run `cargo test --all-features`, `--no-default-features`, `--doc`, `cargo doc --no-deps`.

Use `cargo fix` only for targeted cleanup. For edition migrations: `cargo fix --edition` + `--edition-idioms`, then review.

## Layout

```
src/main.rs    src/lib.rs    src/bin/    src/<domain>/
crates/<name>/ tests/        benches/    examples/
```

## Design

- SRP, DRY, domain-oriented modules; avoid `utils`/`helpers`/`common`
- Composition, traits, enums over branching sprawl
- DI through constructors and arguments; builders for complex construction
- See `.claude/rules/rust-patterns.md` for detailed style, API, type, and readability rules

## Errors

- `thiserror` for typed library errors; `anyhow` only at binary/orchestration boundaries
- No `unwrap()`/`expect()` in production without strong invariant + comment
- `Option` only when absence is the whole story; panics for programmer bugs only

## Concurrency

- Only when it materially helps; ownership transfer or message passing preferred
- Never hold a lock across `.await`; no detached tasks without shutdown path
- Match existing async runtime; `spawn_blocking` for blocking work in async

## Testing

- ATDD first for user-visible changes; TDD for next increment
- `#[cfg(test)] mod tests { use super::*; ... }` for unit tests; `tests/` for integration
- Behavior-focused tests; deterministic seams; no sleep-based flakiness
- Doctests and examples for public APIs; test relevant feature combinations

Minimum gate:

```sh
cargo fmt --all
cargo clippy --all-targets --all-features -- -D warnings
cargo nextest run          # or cargo test
```

## Review Rejects

Unnecessary deps · speculative abstractions · hidden coupling · hardcoded values · `unwrap()` in prod · undocumented `unsafe` · detached tasks · lock across `.await` · blocking in async · stringly typed state · transport in domain · missing tests · missing public docs · secrets in code
