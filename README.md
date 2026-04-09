# SK — Software Katas

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Language-specific development standards, patterns, and skills for [Claude Code](https://docs.anthropic.com/en/docs/claude-code).

## Problem

AI coding assistants produce inconsistent, low-quality code when they lack explicit project-level guidance. They generate outdated patterns, skip tests, swallow errors, use weak types, hardcode values, and ignore the project's existing conventions.

SK solves this by providing structured, per-language configurations that enforce:

- **Clean project structure** with domain-oriented organization
- **Strict Single Responsibility Principle (SRP)** at the function, module, and class level
- **DRY design** that eliminates duplicated business rules and policy logic
- **Test-Driven Development (TDD)** as the default workflow
- **Acceptance Test-Driven Development (ATDD)** for user-visible changes
- **Explicit Dependency Injection (DI)** — no hidden globals, singletons, or hardcoded collaborators
- **Strict typing** — language-appropriate type safety with no escape hatches
- **Clean, readable error handling** with cause chains and actionable messages
- **Linting and static analysis** as required feedback, not optional cleanup
- **Open/Closed Principle** — extend through composition, not modification

Each language folder contains a layered configuration that Claude Code loads automatically.

## Structure

```
SK/
├── go/          # Go development standards
├── rust/        # Rust development standards
├── python/      # Python development standards
├── ts/          # TypeScript / JavaScript development standards
└── README.md
```

## Folders

### `go/` — Go

Standards for Go 1.26+ development. Emphasizes modern Go idioms (iterators, `omitzero`, `new(expr)`), domain-oriented package design, interface discipline (consumer-side, 1-3 methods), table-driven tests, and `slog` structured logging.

| File | Purpose |
|---|---|
| `CLAUDE.md` | Environment (Go 1.26.1), commands (`go vet`, `go test -race`, `golangci-lint`), layout, style, errors (`%w` wrapping), concurrency rules |
| `.claude/rules/go-patterns.md` | Naming, API design (zero values, pointer receivers), documentation, testing APIs (`t.Context()`, `t.ArtifactDir()`), project profiles |
| `.claude/rules/go-idioms.md` | Go 1.24-1.26 features catalog: `iter.Seq`, `omitzero`, `new(expr)`, `go fix` modernizers, `sync.WaitGroup.Go` |
| `.claude/skills/go-rig/SKILL.md` | ATDD/TDD workflow, SRP/DRY/OCP discipline, constructor and function-parameter DI, package boundary judgment, review checklist |

### `rust/` — Rust

Standards for Rust 1.94+ development with Rust 2024 edition preference. Emphasizes ownership-based design, typed errors (`thiserror`/`anyhow`), minimal public API surfaces, and `cargo nextest` for testing.

| File | Purpose |
|---|---|
| `CLAUDE.md` | Environment (Rust 1.94.1, Homebrew), commands (`cargo nextest`, `cargo clippy`, `cargo audit`, `cargo deny`), layout, design, concurrency rules |
| `.claude/rules/rust-patterns.md` | Style (2024 idioms, `let`-chains), readability, public API rules (`#[non_exhaustive]`, standard traits), types and safety, project profiles (library, backend, CLI, embedded) |
| `.claude/skills/rust-rig/SKILL.md` | ATDD/TDD workflow, design rules, trait-based DI, public API discipline, comment quality, structured review checklist |

### `python/` — Python

Standards for Python 3.13+ development. Emphasizes modern type syntax (3.12+ generics, `TypeIs`), Protocol-based structural typing, `uv` for package management, `ruff` for linting and formatting, and `mypy --strict` for type checking.

| File | Purpose |
|---|---|
| `CLAUDE.md` | Environment (Python 3.13+, `uv`), commands (`ruff`, `mypy`, `pytest`), src layout, strict types, errors (cause chains), concurrency (`TaskGroup`) |
| `.claude/rules/python-patterns.md` | Style (PEP 8, naming), type system (Protocol, NewType, generics), DI patterns, error handling, testing (pytest fixtures, parametrize), async patterns, project profiles |
| `.claude/rules/python-idioms.md` | Python 3.12-3.13 features: inline generics, `type` statement, `TypeIs`, `@override`, `@deprecated`, `StrEnum`, `ExceptionGroup`, `match`/`case`, `uv` workflow |
| `.claude/skills/py-rig/SKILL.md` | ATDD/TDD workflow, SRP/DRY/OCP discipline, Protocol-based DI with dataclass services, strict type discipline, pytest fixture-based testing, review checklist |

### `ts/` — TypeScript / JavaScript

Standards for TypeScript-first development with JavaScript support. Emphasizes `strict: true` at minimum, discriminated unions over `any`, and framework-agnostic patterns.

| File | Purpose |
|---|---|
| `CLAUDE.md` | Environment (lockfile-based package manager detection), commands (`pnpm build/test/typecheck/lint`), layout, strict TS (`noUncheckedIndexedAccess`), error handling (`{ cause }`) |
| `.claude/rules/ts-patterns.md` | Style (`const`, `camelCase`/`PascalCase`), TS specifics (no `any`, boundary validation), JS specifics (ESM vs CJS), design (composition, DI), testing patterns |
| `.claude/skills/ts-rig/SKILL.md` | ATDD/TDD workflow, DI through constructor parameters, type tightening discipline, configuration and constants management, review checklist |

## How It Works

Each folder follows a three-layer architecture:

1. **`CLAUDE.md`** — entry point loaded first. Environment, toolchain, commands, key rules. Concise and scannable.
2. **`.claude/rules/*.md`** — language-specific patterns, style, and conventions. Loaded as context rules.
3. **`.claude/skills/<name>/SKILL.md`** — executable skill invoked via `/go-rig`, `/rust-rig`, `/py-rig`, or `/ts-rig`. Adds strict process discipline: ATDD/TDD, DI, design principles, and review checklists.

The rules files own *what* to write. The skills own *how* to write it.

## Usage

### Option 1: Copy a language folder into your project

```sh
# Example: add Go standards to your project
cp -r go/ /path/to/your/project/
```

Claude Code automatically loads `CLAUDE.md` from the project root and `.claude/rules/*.md` as context. Skills become available as slash commands (`/go-rig`, `/rust-rig`, `/py-rig`, `/ts-rig`).

### Option 2: Use as a parent directory

Place your project inside the language folder. Claude Code walks up the directory tree and loads `CLAUDE.md` files from parent directories.

```
SK/
└── go/
    ├── CLAUDE.md          # loaded automatically
    ├── .claude/            # rules and skills loaded automatically
    └── my-project/         # your Go project here
        ├── CLAUDE.md       # project-specific overrides (optional)
        └── ...
```

### Customization

These configs are opinionated by design. Fork and adapt the environment sections (`toolchain version`, `platform`, `package manager`) to match your setup. The patterns, design principles, and review checklists are language-universal.

Local overrides go in `CLAUDE.local.md` (gitignored) — use this for personal preferences that should not be shared.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on adding new languages or improving existing configurations.

## License

[MIT](LICENSE)
