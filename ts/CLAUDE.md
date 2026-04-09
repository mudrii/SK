# JavaScript / TypeScript Project Instructions

## Scope

- Shared instructions for JS/TS work in this repo
- Personal preferences go in `CLAUDE.local.md`
- Detailed style and design patterns in `.claude/rules/ts-patterns.md`

## First Steps

- Read relevant files before editing; inspect `package.json`, lockfile, `tsconfig*.json`, lint config
- Package manager from lockfile:
  - `pnpm-lock.yaml` → `pnpm`
  - `package-lock.json` → `npm`
  - `yarn.lock` → `yarn`
  - `bun.lock` / `bun.lockb` → `bun`
- If no manifest exists, state what is missing and limit scope
- Check official docs when library or framework behavior matters

## Commands

Use `package.json` scripts over handcrafted commands. Common patterns:

```sh
pnpm build           # compile / bundle
pnpm test            # run test suite
pnpm typecheck       # tsc --noEmit
pnpm lint            # eslint / biome
```

Narrowest check first (`typecheck` + `test`); broaden to build and lint before finishing.

## Working Style

- Match existing framework, module system, layout, naming, and test conventions
- Keep changes narrow; do not refactor unrelated code
- Prefer repo scripts and conventions over ad hoc commands
- Remove temporary files created during the task

## Project Structure

- Organize by feature/domain; one responsibility per file
- Co-locate tests; keep UI, domain, and infra concerns separate
- Do not add top-level folders or build tools without clear need

## TypeScript

- Prefer TS for new shared logic
- `strict: true` at minimum; prefer `noUncheckedIndexedAccess` + `exactOptionalPropertyTypes`
- No `any` — use `unknown`, generics, discriminated unions, narrower interfaces
- Validate untrusted input at boundaries; explicit types on exports

## Error Handling

- Fail loudly at boundaries; never swallow errors
- `new Error('context', { cause: originalErr })` to preserve cause
- Typed errors when callers branch on failure mode; never log secrets

## Testing

- ATDD first for user-facing changes; TDD for internal logic
- Smallest test scope: unit for pure logic, integration for adapters, e2e for user flows
- Use repo test style; inspect diffs before updating snapshots or fixtures
- Lint and static analysis are required feedback, not optional

## Review Rejects

Swallowed errors · `any` without justification · hardcoded secrets/tokens/ports · `var` · hidden infrastructure in domain logic · untested behavior changes · type assertions to silence errors · unreviewed snapshot updates · speculative abstractions
