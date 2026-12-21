# R3BL Coding Style Guide & Agent Skills

Machine-enforced coding standards, architectural patterns, and development workflows used across
[R3BL](https://r3bl.com) Rust projects (including [`r3bl-open-core`](https://github.com/r3bl-org/r3bl-open-core)).

Each skill is packaged in the standard `SKILL.md` format (with supporting reference guides) so both
humans and AI coding agents can read, navigate, and enforce the same engineering rules directly
during development.

## Available Skills (`skills/`)

### Design & Architecture

| Skill | Purpose |
| :--- | :--- |
| [`design-philosophy`](skills/design-philosophy/SKILL.md) | Core principles: low cognitive load, progressive disclosure, type safety, and abstraction worth |
| [`design-errors`](skills/design-errors/SKILL.md) | Rust error, outcome, and report design with `thiserror` and `miette` (4-tier naming, `try_` prefixes, explicit `#[source]`) |
| [`design-cli-args`](skills/design-cli-args/SKILL.md) | Rust `clap` CLI standards: long-only flags, schema guards, flattened `Args` hygiene, domain-vs-CLI separation |
| [`organize-file`](skills/organize-file/SKILL.md) | Top-to-bottom intra-file Rust layout, inner modules, `mod constants`, and platform-gated blocks |
| [`organize-modules`](skills/organize-modules/SKILL.md) | Private modules with public re-exports, 3-tier visibility, `#[macro_use]` propagation, and `--document-private-items` |
| [`organize-tests`](skills/organize-tests/SKILL.md) | Test isolation taxonomy, PTY conventions, subprocess isolation, and zero test-bloat |

### Rust Safety & Performance

| Skill | Purpose |
| :--- | :--- |
| [`check-bounds-safety`](skills/check-bounds-safety/SKILL.md) | Type-safe index/length bounds checking patterns |
| [`concurrency-safety`](skills/concurrency-safety/SKILL.md) | Chain of Custody, Loud Lock Releases, and ergonomic atomics |
| [`fast-string-allocations`](skills/fast-string-allocations/SKILL.md) | Zero-allocation Rust string building for hot loops and ANSI generation |

### Documentation & Observability

| Skill | Purpose |
| :--- | :--- |
| [`write-documentation`](skills/write-documentation/SKILL.md) | Rustdoc voice, inverted pyramid structure, intra-doc links, pedagogical links for inclusivity, constant conventions, and `cargo rustdoc-fmt` |
| [`write-structured-tracing`](skills/write-structured-tracing/SKILL.md) | Structured `tracing` logs, compile-time debug flags, and uniform binary CLI logging startup |

### Code Quality, Verification & Refactoring

| Skill | Purpose |
| :--- | :--- |
| [`check-code-quality`](skills/check-code-quality/SKILL.md) | Comprehensive Rust quality checklist (check, build, docs, clippy, tests) |
| [`check-test-coverage`](skills/check-test-coverage/SKILL.md) | Branch-targeted test coverage auditing without dependency test bloat |
| [`run-clippy`](skills/run-clippy/SKILL.md) | Clippy linting, comment punctuation, `cargo fmt`, and module hygiene |
| [`remove-crate-prefix`](skills/remove-crate-prefix/SKILL.md) | Clean top-of-file imports over inline `crate::` paths |
| [`safe-renaming`](skills/safe-renaming/SKILL.md) | Safe Rust renaming via native edits and `rust-analyzer` AST tools |
| [`batch-refactor-with-sub-agents`](skills/batch-refactor-with-sub-agents/SKILL.md) | Repetitive multi-file Rust transformations using subagents |

### Git, Reviews, Logs & Communication

| Skill | Purpose |
| :--- | :--- |
| [`code-review`](skills/code-review/SKILL.md) | Interactive chunk-by-chunk code review with explicit approval |
| [`create-commit-message`](skills/create-commit-message/SKILL.md) | Structured commit messages, 72-char wrapping, scope prefixes, and trailer blocks |
| [`create-pr`](skills/create-pr/SKILL.md) | Push local changes and open a GitHub Pull Request |
| [`review-pr`](skills/review-pr/SKILL.md) | Structured integration and review plan for community Pull Requests |
| [`merge-pr`](skills/merge-pr/SKILL.md) | Rebase and merge a local branch to `main` via Pull Request |
| [`analyze-log-files`](skills/analyze-log-files/SKILL.md) | Strip ANSI escape sequences before inspecting terminal log files |
| [`caveman`](skills/caveman/SKILL.md) | Ultra-terse communication mode preserving exact code, paths, and commands |

## Usage

### Antigravity CLI (`agy`)

Install as a plugin from a local clone:

```bash
git clone https://github.com/r3bl-org/r3bl-code-style-guide-skills.git
agy plugin install ./r3bl-code-style-guide-skills
```

Or register the `skills/` folder directly in `~/.gemini/config/skills.json`:

```json
{
  "entries": [
    {
      "path": "~/repos/r3bl-code-style-guide-skills/skills"
    }
  ]
}
```

### Other Coding Agents

Clone the repository and point your agent's skill loader at the `skills/` directory, or copy the
specific `<skill>/` folders you want into your project's `.agents/skills/` directory.

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE) for details.
