# TypeScript and JavaScript Patterns Reference

Detailed conventions that complement `CLAUDE.md`. The ts-rig skill owns process discipline (ATDD/TDD, DI, review workflow). This file owns language-specific style, design, and testing patterns.

## JavaScript / TypeScript Standards

- Prefer `const`. Use `let` only when reassignment is required. Never `var`.
- `camelCase` for variables and functions, `PascalCase` for types/classes/components, `UPPER_SNAKE_CASE` for real constants
- Boolean names should read clearly: `is`, `has`, `can`, `should` prefixes
- SRP strictly for functions, modules, and classes
- DRY for duplicated rules, transformations, and config — one source of truth
- Small, composable functions over large multi-purpose functions
- Options object when a function would need more than 3 positional parameters
- `async`/`await` over long promise chains unless the chain is clearly simpler
- Early returns over deep nesting
- Consistent formatting with repo formatter and lint rules
- Comments explain why, assumptions, invariants, or non-obvious tradeoffs — not restate the code

## TypeScript Specifics

- Prefer TS for new shared or reusable logic unless surroundings are intentionally plain JS
- No `any`. Prefer `unknown`, generics, discriminated unions, or narrower interfaces
- Validate and narrow untrusted input at system boundaries
- Exported functions, public APIs, and complex return shapes need explicit types when inference is unclear
- Do not silence type errors with assertions or ignores unless unavoidable; keep the exception local

## JavaScript Specifics

- Preserve the runtime and module style already used in the repo (ESM vs CJS)
- JSDoc in `.js` files only when it materially improves editor hints or documents a non-obvious public API
- Do not emulate TypeScript with heavy typedef ceremony in small local-only JS files

## Design and Dependencies

- Open/Closed Principle: extend through composition, interfaces, and config instead of modifying stable code paths
- Prefer composition over inheritance
- DI to manage code relationships: pass dependencies as arguments or constructor parameters
- Inject where it improves testability or keeps domain logic independent from infrastructure
- Do not hardcode secrets, tokens, URLs, ports, or environment-specific IDs
- Reuse existing utilities and dependencies before adding new packages
- Do not add a dependency unless the repo does not already solve the problem
- Do not create parallel helpers or wrappers when the repo has a standard way

## Error Handling Detail

- Return `null`, `undefined`, or fallback values only when the contract explicitly allows it
- Keep error messages actionable and specific enough to debug
- Never log secrets, tokens, credentials, or sensitive payloads
- Do not add defensive branches for impossible states unless evidence exists

## Testing Detail

- Prefer the smallest test scope: unit for pure logic, integration for adapters, e2e only for user-visible flows
- Follow the repo's existing test style for naming, fixtures, and assertions
- Do not add broad new test infrastructure for a small local fix
- Do not fix unrelated failing tests unless they block the requested change
- Inspect the diff before updating snapshots, fixtures, or generated files

## Change Discipline

- Read before editing; verify after editing
- Do not modify unrelated files; do not rewrite history unless explicitly asked
- Keep diffs reviewable: prefer a few obvious edits over broad stylistic rewrites
- Prefer minimal abstractions that solve the current problem cleanly over speculative flexibility
