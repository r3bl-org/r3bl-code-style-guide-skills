---
name: organize-file
description: >-
    Organize the contents of a single Rust `.rs` source file into progressive-disclosure
    top-to-bottom layout, inner modules (replacing comment banners), `mod constants`, and
    platform-gated inner `#[cfg(...)] mod` blocks without altering logic or comments. Use
    via `/organize-file <filename>` (or with no arguments for git-modified `.rs` files),
    when writing or refactoring `.rs` files, during `/check`, or during `/code-review`.
---

# Organize a Rust Source File (`organize-file`)

Organize items inside a single `.rs` source file from public surface down to supporting
details, replacing informal comment banners with formal inner modules and grouping
platform-gated items cleanly, while preserving 100% of logic, attributes, and
documentation.

## When to Use

- When invoked via `/organize-file <filename>` (or `/organize-file` with no arguments to
  organize all git-modified `.rs` files, excluding `mod.rs`).
- Proactively while writing or refactoring any `.rs` source file.
- During `/check` (`check-code-quality`, Step 6) before committing changes.
- During `/code-review` (Step 2.1 catch-all before Part 1 of each `.rs` file).

## Scope Boundary vs. `organize-modules`

| Skill                  | Responsibility                                                                                                                                                                                                                                                                                                            | Target Files                         |
| :--------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :----------------------------------- |
| **`organize-file`**    | Organizing items **inside a single `.rs` file**: top-to-bottom progressive-disclosure order, inner `mod` grouping, comment-banner replacement, `mod constants`, and platform-gated inner `#[cfg(...)] mod` blocks.                                                                                                        | Leaf and implementation `.rs` files  |
| **`organize-modules`** | Organizing **module trees across files**: `mod.rs` coordinators (`// Attach.` / `// Re-export.`), 3-tier visibility (`mod`, `pub(crate) mod`, `pub mod`), `#[macro_use]` propagation, `--document-private-items`, file naming (`_struct.rs`, `_entry_point.rs`, `_public_api.rs`), and splitting large files into submodules. | `mod.rs`, `lib.rs`, folder hierarchies |

**`mod.rs` coordinator guard:** If `/organize-file` is invoked on a `mod.rs` coordinator
(or a crate-root `lib.rs` that only attaches and re-exports submodules), do **not** apply
the leaf-file layout to `mod` / `pub use` declarations. Defer coordinator layout to the
`organize-modules` skill.

---

## 1. Top-to-Bottom `.rs` File Layout (Progressive Disclosure)

Order every `.rs` source file top-to-bottom from public API down to supporting details so
readers immediately see what the file provides without scrolling past lookup tables or
private plumbing:

1. **File header, inner attributes, module docs, and imports:**
   - Copyright header (if present), `#![...]` inner attributes, `//!` module-level
     rustdoc, and `use` statements (clean imports via `use`, no inline `crate::Type`
     paths; see `remove-crate-prefix`).
   - **Intra-file `macro_rules!` exception:** Any non-exported intra-file `macro_rules!`
     definition (without `#[macro_export]`) has top-down textual scope in Rust and MUST
     remain above the first item in the file that invokes it.
2. **Public API near the top:**
   - `pub` entry-point functions, `#[macro_export] macro_rules!`, and primary `pub trait`
     / `pub enum` / `pub struct` definitions.
3. **`impl` blocks immediately after their type (then supporting types and helpers):**
   - Inherent `impl` blocks first, followed by trait `impl` blocks for that type (and any
     private `mod impl_elegant_constructor_dsl_pattern` tagged with
     `// XMARK: Elegant Constructor DSL.`).
   - Closely associated witness tokens (`// XMARK: Witness ...` + `struct Witness;` or
     `pub struct FooWitness`), associated `*Error` types, and private helper functions or
     private platform modules (`#[cfg(unix)] mod unix_impl` / `windows_impl`).
4. **Constants and lookup tables below API and `impl`s:**
   - Internal constants and lookup tables follow after functions, types, and `impl`
     blocks.
   - Group into a private inner `mod constants { ... }` when there are lookup tables or
     multiple internal constants (e.g., `tui/src/core/misc/friendly_random_id.rs`),
     importing them at the top with `use constants::{...};` and updating any intra-doc
     link targets (such as `[`FOO`]: constants::FOO`).
   - **Dedicated `constants.rs` files:** When a file's sole purpose is exporting public
     constants, those `pub const` items *are* the public API and stay at the top (using
     platform-gated inner `mod unix_constants` + `pub use unix_constants::*;` when needed).
5. **Tests at the bottom:**
   - `#[cfg(test)] mod tests { ... }` (or `#[cfg(any(test, doc))] mod tests`) always comes
     last.

### Reference Layout Example

```rust
// Copyright header (if present).

//! Module-level rustdoc summarizing the primary API. See [`generate_friendly_random_id()`].
//!
//! [`generate_friendly_random_id()`]: crate::generate_friendly_random_id

use constants::{FRUIT_NAMES, NAMES, SEP};
use std::fmt::Write;

// 1. Public API near the top (functions, exported macros, primary types + their impls).
#[must_use]
pub fn generate_friendly_random_id() -> String {
    // ...
}

// 2. Private helpers closely supporting the public API.
fn format_friendly_id(name: &str, fruit: &str, id: u64) -> String {
    // ...
}

// 3. Internal constants and lookup tables below API and impls.
mod constants {
    pub const NAMES: [&str; 20] = [/* ... */];
    pub const FRUIT_NAMES: [&str; 20] = [/* ... */];
    pub const SEP: char = '-';
}

// 4. Unit tests at the bottom.
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_format_friendly_id() {
        // ...
    }
}
```

---

## 2. Structuring Logical Sections: Inner Modules vs. Comment Banners

### Code Smell: Comment Banners

If a file uses informal comment banners to partition sections:

```rust
impl MyStruct {
    // ==================== Group A ====================
    fn method_a1() { /* ... */ }
    fn method_a2() { /* ... */ }

    // ==================== Group B ====================
    fn method_b1() { /* ... */ }
    fn method_b2() { /* ... */ }
}
```

**Formalize the grouping** using inner modules (small-to-medium files) or separate files
(large files, via `organize-modules`). Comment banners do not provide scoped imports,
formal boundaries, or IDE module navigation.

### Inner Modules (Same File)

**Use inner modules when:**

- The file is small-to-medium (under `~300` lines total).
- Groups are logically related and benefit from single-file proximity.
- Comment banners (`// ======`) are currently separating sections.
- Each group is relatively small (`~20-50` lines).

```rust
// ansi_sequence_generator.rs: Inner module pattern.

pub struct AnsiSequenceGenerator;

mod cursor_movement {
    use super::*;

    impl AnsiSequenceGenerator {
        pub fn cursor_position(/* ... */) -> String { /* ... */ }
        pub fn cursor_to_column(/* ... */) -> String { /* ... */ }
    }
}

mod screen_clearing {
    use super::*;

    impl AnsiSequenceGenerator {
        pub fn clear_screen() -> String { /* ... */ }
        pub fn clear_current_line() -> String { /* ... */ }
    }
}

mod color_ops {
    use super::*;

    impl AnsiSequenceGenerator {
        pub fn fg_color(/* ... */) -> String { /* ... */ }
        pub fn bg_color(/* ... */) -> String { /* ... */ }
    }
}
```

**Benefits:**

- Single-file cohesion: related code stays together without jumping across files.
- Clear grouping: the `mod` keyword establishes formal boundaries instead of banners.
- Scoped imports: each inner module imports only what it needs.

### When to Escalate to Separate Files (`organize-modules`)

`/organize-file` reorganizes **within** the target `.rs` file and does not split files
unless explicitly requested. If the target file meets these thresholds, finish organizing
it cleanly in place and note a suggestion to split it into submodules using
`organize-modules`:

- Individual groups exceed `~100` lines each.
- Groups have distinct dependencies (different imports).
- The total file exceeds `~500` lines.
- Groups are conceptually independent and benefit from separate test modules.

---

## 3. Grouping Platform-Gated Items (Inner `#[cfg(...)] mod`)

Rust forbids bare `#[cfg(unix)] { use ...; const ...; }` blocks at module (item) scope;
bare blocks are only valid for statements and expressions inside function bodies. When a
file contains **multiple** platform-gated items sharing the same predicate (imports,
constants, structs, `impl` blocks, helpers, or tests), group them into a private inner
`#[cfg(...)] mod` instead of repeating the attribute on every item. Avoid `cfg_if!` for
plain item grouping because macros suppress `rustfmt` formatting inside their body.

1. **Constants and fixture helpers (preserve flat parent paths with `pub use *;`):**

    ```rust
    // tui/src/core/script/hermetic_exec_context/constants.rs
    #[cfg(unix)]
    mod unix_constants {
        pub const ENV_KEY_HOME: &str = "HOME";
        pub const ENV_KEY_TMPDIR: &str = "TMPDIR";
    }
    #[cfg(unix)]
    pub use unix_constants::*;

    #[cfg(windows)]
    mod windows_constants {
        pub const ENV_KEY_USERPROFILE: &str = "USERPROFILE";
        pub const ENV_KEY_TEMP: &str = "TEMP";
    }
    #[cfg(windows)]
    pub use windows_constants::*;
    ```

    _(Note: `include_str!` and `include_bytes!` always resolve relative to the enclosing
    source file, not the inline module name.)_

2. **Private platform helpers (`unix_impl` / `windows_impl`):** Keep top-level imports
   cross-platform and put platform-only imports, helper structs, `impl`s, and helper
   functions inside `#[cfg(unix)] mod unix_impl`, exposing entry points back to the
   enclosing module via `pub(in crate::<parent>)` (never `pub(super)`; see
   `tui/src/core/script/exec_file.rs`).

3. **Nested platform gates (broadest outer, narrowest inner):** Place narrower OS modules
   inside broader ones (e.g., `#[cfg(target_os = "linux")] mod linux_tests` nested inside
   `#[cfg(unix)] mod unix_tests`) and keep every platform-specific `use` inside the
   **narrowest** module that references it. This eliminates cross-platform unused-import
   warnings structurally (such as a Linux-only import placed under `#[cfg(unix)]` warning
   on macOS).
   - **No transitive glob propagation:** Rust does not transitively re-export private
     `use super::*;` imports across multiple nested inline modules. In grandchild inline
     modules (e.g., `mod tests` -> `mod unix_tests` -> `mod linux_tests`), import items
     explicitly via `super::{...}`, `crate::{...}`, or `std::{...}`.

4. **When NOT to wrap in an inner module:**
   - A single isolated `#[cfg(...)]` item (wrapping adds indentation with no reduction in
     repetition).
   - Inline statement-level branches inside a cross-platform function body (use a bare
     `#[cfg(...)] { ... }` block directly).
   - `#[test]` functions whose fully-qualified module path is hardcoded in a subprocess
     isolation filter string (unless you update the filter constant alongside the move).

---

## 4. Strict Non-Destructive Invariants

Every reorganization MUST obey all five invariants:

1. **Whole-item moves (zero lost comments or logic):** Move each item together with its
   complete `///` rustdoc block (including trailing reference-style link definitions),
   `#[...]` attributes, and `// XMARK:` or explanatory comments intact. Never alter logic,
   signatures, or prose.
2. **`macro_rules!` textual scope:** Keep non-exported intra-file `macro_rules!`
   definitions above every item in the same file that invokes them.
3. **Preserve public paths and intra-doc links:** Never change the external public API
   path of any `pub` item. When wrapping internal constants into `mod constants { ... }`
   or helpers into `mod unix_impl`, update intra-file rustdoc link targets (e.g.,
   `[`FOO`]: constants::FOO`) and use `pub(in crate::<parent>)` (never `pub(super)`) where
   parent access is needed.
4. **Subprocess test-filter safety:** Before moving any `#[test]` function into a nested
   inner module (such as `mod unix_tests`), grep the workspace for its function name to
   confirm no isolated-process harness hardcodes its module path as a `cargo test` filter.
5. **Native file-editing tools only:** Apply all edits using native file-editing tools
   (`edit_file` or `write_file`). Never use shell scripts (`sed`, `awk`, `perl`, `python`)
   to reorder source code.

---

## 5. Procedure for `/organize-file <filename>`

When invoked via `/organize-file <filename>` (or delegated from `check-code-quality` or
`code-review`), run these six steps in order:

### Step 1: Resolve Target File(s)

1. If `<filename>` (or multiple paths) is provided, target those `.rs` file(s).
2. If **no argument** is supplied, discover modified staged and unstaged `.rs` files via
   `git diff --name-only` and `git diff --cached --name-only` (excluding `mod.rs`
   coordinators). If none are modified, ask the user which file to organize and stop.
3. If a target file is a `mod.rs` coordinator (or a crate-root `lib.rs` whose body is only
   module attachments and re-exports), inform the user and delegate to `organize-modules`.

### Step 2: Inspect AST & Current Layout

1. Read the entire target file (and optionally inspect its outline with
   `rust_analyzer_symbols`).
2. Catalog every top-level item: `#![...]` attributes, `//!` docs, `use` imports,
   non-exported `macro_rules!`, `pub` functions/macros/traits/types, `impl` blocks,
   witness/error types, private helpers, constants/tables, repeated `#[cfg(...)]` items,
   comment banners, and `#[cfg(test)] mod tests`.
3. If the file already conforms cleanly to Sections 1 through 3, report that it is already
   organized and make **zero edits**.

### Step 3: Plan Non-Destructive Reorganization

1. Map items into the 5-tier top-to-bottom layout from Section 1.
2. Identify eligible structural improvements within the file:
   - Replacing informal comment banners (`// ======`) with inner `mod` blocks.
   - Grouping multiple internal constants or lookup tables into a private `mod constants`.
   - Grouping multiple same-predicate platform-gated items into inner `#[cfg(...)] mod`
     blocks (respecting the Section 3.4 exclusions).
3. Verify all five invariants from Section 4 (especially `macro_rules!` textual scope and
   hardcoded `#[test]` filter strings).

### Step 4: Apply Whole-Item Edits

1. Apply the reorganization using native file-editing tools (`edit_file` or `write_file`).
2. Verify post-edit that zero rustdoc comments, diagrams, attributes, or `// XMARK:`
   markers were dropped or altered.

### Step 5: Verify Compilation, Formatting & Diff

1. Run `git diff <file>` and audit line-by-line to confirm strictly structural moves with
   zero unintended logic or prose changes.
2. Run the workspace's fast typecheck and formatter (e.g., `./check.fish --quick` with
   `BypassSandbox: true`, and `cargo fmt --all` or `./check.fish --fmt`).
3. Do **not** autonomously run heavy checks (`./check.fish --test`, `--clippy`,
   `--quick-doc`, `--full`). If intra-doc link targets were updated (for example,
   `constants::FOO`), note that `./check.fish --quick-doc` can verify links on request or
   at pre-commit.

### Step 6: Report Results

Report concisely:

- Which items were reordered or grouped (e.g., moved `mod constants` below `impl`s,
  grouped `#[cfg(unix)]` helpers into `mod unix_impl`, replaced comment banners with inner
  modules).
- Confirmation that `git diff` audit, `./check.fish --quick`, and `cargo fmt --all`
  passed.
- Optional note if the file exceeds `~500` lines with `> ~100`-line independent groups,
  suggesting a follow-up split via `organize-modules`.

---

## Related Skills

- `organize-modules`: Multi-file module structure, `mod.rs` coordinators (`// Attach.` /
  `// Re-export.`), 3-tier visibility, file naming, and splitting large files into
  submodules.
- `remove-crate-prefix`: Clean `use` imports at the top of the file instead of inline
  `crate::` paths.
- `design-philosophy`: Progressive disclosure principle and `Elegant Constructor DSL` /
  `Witness` conventions.
- `organize-tests`: Test directory taxonomy and nested platform-gated unit test
  submodules.
- `check-code-quality`: Pre-commit quality pipeline (Step 6 delegates `.rs` layout to this
  skill).
- `code-review`: Interactive chunk-by-chunk review (Step 2.1 delegates `.rs` layout to
  this skill).

## Related Commands

- `/organize-file <filename>`: Explicitly invokes this skill.
- `/organize-modules`: Cross-file module and `mod.rs` coordinator organization.
- `/remove-crate-prefix`: Cleans inline `crate::` paths into top-of-file `use` imports.
- `/check`: Invokes this skill in Step 6.
- `/code-review`: Invokes this skill as a catch-all before presenting Part 1 of each `.rs`
  file.
