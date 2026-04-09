# Contributing to SK

Thanks for your interest in contributing. This guide explains how the repo is organized and how to add or improve language configurations.

## Architecture

Each language follows a three-layer pattern:

```
<language>/
├── CLAUDE.md                              # Layer 1: Entry point
├── .claude/
│   ├── rules/
│   │   ├── <lang>-patterns.md             # Layer 2: Style and conventions
│   │   └── <lang>-idioms.md               # Layer 2: Version-specific features (optional)
│   └── skills/
│       └── <lang>-rig/
│           └── SKILL.md                   # Layer 3: Process discipline skill
```

### Layer responsibilities

| Layer | File | Owns | Does not own |
|---|---|---|---|
| 1 | `CLAUDE.md` | Environment, commands, layout, key rules, review rejects | Detailed patterns, process workflow |
| 2 | `rules/*.md` | Language-specific style, API design, type system, testing patterns | Workflow steps, review checklists |
| 3 | `skills/*/SKILL.md` | ATDD/TDD workflow, design principles, DI discipline, review checklist | Version-specific features, language syntax |

The layers reference each other but do not duplicate content. If `CLAUDE.md` is stricter on a shared point, `CLAUDE.md` wins.

## Adding a new language

1. **Create the directory structure** following the pattern above.

2. **Write `CLAUDE.md`** — the entry point. Include:
   - Environment (toolchain version, package manager, platform)
   - Commands (build, test, lint, format, CI gate)
   - Project layout conventions
   - Key style rules (concise — details go in rules files)
   - Error handling philosophy
   - Concurrency rules (if applicable)
   - Testing expectations (ATDD/TDD, framework, minimum gate)
   - Review rejects (one-line list of patterns that should never pass review)

3. **Write `rules/<lang>-patterns.md`** — detailed style reference. Include:
   - Naming conventions
   - Type system rules
   - Design and dependency patterns
   - Error handling detail
   - Testing patterns
   - Common patterns (logging, config, HTTP, database, CLI)
   - Project profiles (library, backend, CLI, data/ML)

4. **Write `rules/<lang>-idioms.md`** (optional) — version-specific features. Include when the language has enough modern idioms that the agent might otherwise generate outdated patterns. Include a migration table (older pattern -> modern replacement).

5. **Write `skills/<lang>-rig/SKILL.md`** — process discipline. Include:
   - YAML frontmatter with `name`, `description`, `metadata.slash-command: enabled`
   - Objective section explaining relationship to CLAUDE.md and rules
   - ATDD/TDD workflow steps
   - Design rules (SRP, DRY, OCP)
   - Dependency injection discipline with language-specific examples
   - Style and readability rules
   - Type discipline
   - Testing discipline with code examples
   - Comment rules
   - Error and type rules
   - Tooling/verification rules
   - Review checklist
   - Reject patterns
   - Success criteria

6. **Update `README.md`** — add the new language to the folders table.

## Improving existing configurations

- **Factual errors**: If a claim about a language feature, tool flag, or best practice is wrong, fix it with a reference to official documentation.
- **Outdated patterns**: When a language releases new features that should be preferred, update the idioms file and the modernization table.
- **Missing patterns**: If a common pattern (logging, testing, DI) is not covered, add it to the appropriate layer.
- **Tooling changes**: When tools change commands, flags, or package names, update all affected files.

### What not to change

- Do not weaken strict rules (e.g., removing "no `Any`" or "no bare `except:`") without strong justification.
- Do not add speculative abstractions or future-proofing guidance — keep advice concrete.
- Do not duplicate content across layers. If it belongs in rules, do not repeat it in the skill.

## Validation

Before submitting, verify your changes:

1. **Factual accuracy** — every claim about a language feature, tool, or version should be verifiable against official documentation.
2. **Internal consistency** — cross-references between the three layers should be correct (file names, skill names, section references).
3. **No sensitive data** — no hardcoded secrets, tokens, or machine-specific paths that would not apply to other users.
4. **Layer separation** — content is in the right layer per the table above.

## Style

- Keep language direct and imperative — these are instructions, not essays.
- Use code examples sparingly and only when they clarify a non-obvious pattern.
- Prefer tables and lists over prose paragraphs.
- Match the tone and structure of existing language configurations.

## License

By contributing, you agree that your contributions will be licensed under the MIT License.
