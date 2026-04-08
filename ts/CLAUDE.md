# JavaScript / TypeScript Project Instructions

## Scope
- This file defines shared instructions for JavaScript and TypeScript work in this repo.
- Keep this file project-level and concise. Put personal preferences in `CLAUDE.local.md`, not here.
- If this file grows beyond roughly 200 lines or starts mixing unrelated topics, split the extra guidance into `.claude/rules/*.md`.
- Prefer instructions that are specific, testable, and easy to verify in a diff or command output.

## First Steps
- Read the relevant files before answering or editing. Do not guess from filenames alone.
- Before making code changes, inspect the nearest `package.json`, lockfile, `tsconfig*.json`, lint or format config, and README if present.
- Use the package manager implied by the lockfile:
  - `pnpm-lock.yaml` -> `pnpm`
  - `package-lock.json` -> `npm`
  - `yarn.lock` -> `yarn`
- If the repo does not contain a manifest or tool config, do not invent commands or project structure. State what is missing and limit changes to the files in scope.
- For library, framework, SDK, API, CLI, or cloud-tool questions, check current official documentation before answering or changing integration code.

## Working Style
- Match the existing framework, module system, folder layout, naming conventions, and test style already present in the repo.
- Prefer direct implementation over long proposals when the task is clear.
- Keep changes narrow. Do not refactor unrelated code unless it is required for correctness or to support the requested change.
- When library or framework behavior matters, check current official documentation before relying on memory.
- Prefer the repo's existing scripts and conventions over ad hoc commands or one-off tooling.
- Remove temporary files or helper scripts created during the task unless the user asked to keep them.

## Project Structure
- Organize new code by feature or domain when possible.
- Keep project structures clean and predictable.
- Keep modules focused. A file should have one clear responsibility.
- Co-locate tests with the code they verify when the repo follows that pattern.
- Keep UI, domain logic, and infrastructure concerns separate.
- Do not introduce new top-level folders, build tools, or architectural layers without a clear repo-wide need.

## JavaScript / TypeScript Standards
- Prefer `const`. Use `let` only when reassignment is required. Do not introduce `var`.
- Use `camelCase` for variables and functions, `PascalCase` for types, classes, and components, and `UPPER_SNAKE_CASE` for real constants.
- Boolean names should read clearly and usually start with `is`, `has`, `can`, or `should`.
- Follow the Single Responsibility Principle strictly for functions, modules, and classes.
- Follow the DRY principle. Extract duplicated rules, transformations, and config into one source of truth.
- Prefer small, composable functions over large multi-purpose functions.
- Keep functions short. If a function mixes multiple concerns or becomes hard to scan, split it.
- Use an options object when a function would otherwise need more than 3 positional parameters.
- Prefer `async` / `await` over long promise chains unless the chain is clearly simpler.
- Prefer early returns over deep nesting when it improves readability.
- Keep formatting consistent with the repo formatter and lint rules.
- Use consistent indentation and meaningful whitespace to separate logical steps.
- Keep code readable: prefer obvious control flow, clear names, and explicit boundaries over cleverness.
- Comments should explain why, assumptions, invariants, or non-obvious tradeoffs. Do not restate what the code already says.
- Use comments thoughtfully and sparingly. Prefer a short good comment over noisy commentary.

## TypeScript
- Prefer TypeScript for new shared or reusable logic unless the surrounding area is intentionally plain JavaScript.
- Keep TypeScript strict when a `tsconfig` is present.
- Avoid `any`. Prefer `unknown`, generics, discriminated unions, or narrower interfaces and types.
- Validate and narrow untrusted input at system boundaries.
- Exported functions, public APIs, and complex return shapes should have explicit types when inference would be unclear.
- Do not silence type errors with assertions or ignores unless unavoidable. Keep the exception local and explain it.

## JavaScript
- Preserve the runtime and module style already used in the repo. Do not mix ESM and CommonJS without a strong reason.
- In `.js` files, add JSDoc only when it materially improves editor hints or documents a non-obvious public API.
- Do not emulate TypeScript with heavy typedef ceremony in small local-only JavaScript files.

## Design and Dependencies
- Follow the Open/Closed Principle: extend behavior through composition, interfaces, and configuration instead of modifying stable code paths unnecessarily.
- Prefer composition over inheritance.
- Use dependency injection to manage code relationships and keep logic testable.
- Pass dependencies as arguments or constructor parameters instead of hardcoding them inside the logic.
- Inject dependencies where it improves testability or keeps domain logic independent from infrastructure.
- Do not hardcode secrets, tokens, URLs, ports, or environment-specific IDs.
- Do not hardcode dependencies.
- Reuse existing utilities and dependencies before adding new packages.
- Do not add a new dependency unless the benefit is clear and the repo does not already provide an equivalent solution.
- Keep configuration in the repo's existing config locations and patterns.
- Do not create parallel helpers, wrappers, or abstractions when the repo already has a standard way to solve the problem.

## Error Handling
- Keep error handling clear, concise, readable, and explicit.
- Fail loudly and with context at boundaries. Do not swallow errors silently.
- Include enough detail to debug, but never log secrets or sensitive values.
- Prefer typed or domain-specific errors in TypeScript when callers need to branch on failure modes.
- Do not add defensive branches for impossible states unless there is evidence they occur.

## Testing and Verification
- Test everything you write that changes behavior, fixes a bug, or defines a public contract.
- TDD is the default workflow: write or update the failing test first, then implement, then refactor.
- Use ATDD extensively for user-facing features and acceptance criteria.
- Add or update tests when behavior changes and a test framework exists.
- Prefer the smallest test scope that proves the change: unit for pure logic, integration for adapters, end-to-end only for user-facing flows.
- Before finishing, run the narrowest relevant checks that exist for the repo, usually:
  - tests
  - lint
  - typecheck
  - build
- Use linting and static analysis tools configured in the repo and treat their output as required feedback, not optional advice.
- Prefer package scripts from `package.json` over handcrafted commands when both exist.
- If only part of the repo changed, prefer targeted checks first and broaden only when needed.
- If a command cannot run because the repo lacks config, scripts, or dependencies, state that clearly in the final response.
- Do not fix unrelated failing tests or lint warnings unless they block the requested work or the user asked for cleanup.
- Do not update snapshots, fixtures, or generated files blindly. Inspect the diff and make sure the semantic change is intended.

## Change Discipline
- Read before editing and verify after editing.
- Do not modify unrelated files.
- Do not rewrite history or make commits unless explicitly asked.
- Keep diffs reviewable: prefer a few obvious edits over a broad stylistic rewrite.
- Prefer minimal abstractions that solve the current problem cleanly over speculative flexibility.
