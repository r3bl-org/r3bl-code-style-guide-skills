---
name: design-errors
description: >-
    Standards for designing Rust error, outcome, and report types with `thiserror` and
    `miette`: user (`Display`) vs. operator (`Debug`/`Diagnostic`) roles, `#[error(...)]`
    and `#[diagnostic(...)]` relationship, explicit `#[source]` over `#[from]`,
    transparent union flattening, struct-vs-enum cardinality, library vs. system-edge
    boundaries, 4-tier naming (`Error`/`Result`/`Outcome`/`Report`), and `try_` prefixes.
---

# Design Errors Skill

Apply these standards whenever creating, refactoring, or reviewing fallible APIs, custom
error types, or execution outcomes across Rust crates.

## When to Use

- Designing or modifying any `*Error`, `*Result`, `*Outcome`, or `*Report` type
- Adding fallible functions or methods (`try_*`)
- Deciding between `#[error("...")]`, `#[source]`, and `#[error(transparent)]` +
  `#[diagnostic(transparent)]`
- Reviewing library vs. application error boundaries

---

## 1. Core Mental Model: User (`Display`) vs. Operator (`Debug` / `Diagnostic`)

Treat errors as a UI with two distinct audiences (see also
[developerlife.com `miette` primer](https://developerlife.com/2024/06/10/rust-miette-error-handling/#:~:text=The%20Error,user)):

- **`#[error(...)]` = user / `Display`**: Generates `impl std::fmt::Display`. Decorates a
  struct or an error enum variant with **any number of fields** (0, 1, or many) to produce
  the clean human-facing message.
- **`#[diagnostic(...)]` = operator / `Debug`**: Generates `impl miette::Diagnostic`
  (`code(...)`, `help(...)`, `url(...)`, `labels`, and diagnostic source), which is fed
  into `miette::Report`'s `Debug` renderer alongside `#[derive(Debug)]` and `#[source]`.

### Connection Between `#[error(...)]` and `#[diagnostic(...)]`

`miette::Diagnostic` is a subtrait of `std::error::Error`, which itself requires
`Display + Debug`:

```text
std::fmt::Debug   std::fmt::Display  <-- #[error(...)] (thiserror)
      ▲                  ▲
      └────────┬─────────┘
        std::error::Error            <-- #[derive(thiserror::Error)] + #[source]
               ▲
        miette::Diagnostic           <-- #[derive(miette::Diagnostic)] + #[diagnostic(...)]
               │
               ▼
         miette::Report
           ├── Display ({report})  --> top-level #[error(...)] message (user)
           └── Debug   ({report:?})--> full box: #[error(...)] headline + #[source] chain
                                       + #[diagnostic(...)] code/help/labels (operator)
```

1. **`#[error(...)]` is required; `#[diagnostic(...)]` is optional enrichment on normal
   variants**: `thiserror` supplies the mandatory `Display` + `Error::source()` base;
   `#[derive(miette::Diagnostic)]` works even with zero `#[diagnostic(...)]` attributes,
   using your `#[error(...)]` headline and `#[source]` chain. Add `#[diagnostic(code(...))]`
   and `#[diagnostic(help(...))]` whenever searchable IDs or remediation hints add value.
2. **Always pair them in lockstep for `transparent`**: `thiserror` and `miette` are two
   separate proc-macro crates that cannot inspect each other's attributes. Putting
   `#[error(transparent)]` without `#[diagnostic(transparent)]` forwards `Display` and
   `Error::source()` while silently dropping the inner error's `Diagnostic` metadata and
   chain. Always write both together.

### Standard Derive (No Manual Boilerplate)

- All custom error types (structs and enums) **must** derive both `thiserror::Error` and
  `miette::Diagnostic`: `#[derive(Debug, thiserror::Error, miette::Diagnostic)]`.
- **Never** manually implement `std::fmt::Display` or `std::error::Error` for custom error
  types; always use `#[error("...")]` attributes instead.

---

## 2. Variant Attributes Decision Table & Zero `#[from]`

Most error variants fall into the first two everyday cases. Ask one question per variant:
*"Does this variant wrap another `Error` type, and does this layer know something the inner
error doesn't?"*

| Pattern | When to Use | Compiler Constraints | Examples |
| :--- | :--- | :--- | :--- |
| **`#[error("...")]`** *(everyday)* | Data-only variant (no inner `Error`); displays the variant's data | Works with 0, 1, or multiple fields | `InvalidBaseDir(PathBuf)`, `DisplaySizeTooSmall { min_cols, min_rows }` |
| **`#[error("...")]` + `#[source]`** *(everyday)* | Adding context (`path`, `url`, operation) to a raw upstream error or lower-layer error lacking caller context | Works with 1 or multiple fields; works with any `std::error::Error` including foreign types (`std::io::Error`, `reqwest::Error`) | `Io { path, #[source] source_error }`, `WriteStagedFile { path, #[source] src_err }` |
| **`#[error(transparent)]` + `#[diagnostic(transparent)]`** *(union glue only)* | Overcoming Rust's lack of anonymous union types (`Result<T, ErrA \| ErrB>`): flattens an already well-formed standalone `Error + Diagnostic` into an outer enum invisibly at runtime | **Single-field variant only** (fails with >1 field) AND inner type **must implement `miette::Diagnostic`** (fails on `std::io::Error`) | `ExecFileError::StagingTempDir(TempDirError)`, `UpgradeError::TempDir(TempDirError)`, `SpinnerError::NotInteractive(TerminalNotInteractiveReason)` |

- **Rule of thumb**: Default to `#[error("...")]` (plus `#[source]` if wrapping a cause).
  Only reach for `#[error(transparent)]` + `#[diagnostic(transparent)]` when forwarding an
  existing standalone `Error + Diagnostic` type where adding an outer message would be pure
  noise.
- **Zero `#[from]`**: Keep **formatting/flattening** separate from **implicit `?`
  conversion**. Regardless of whether a variant uses `#[source]` or
  `#[error(transparent)]`, construct variants explicitly at call sites via `.map_err(...)`
  instead of `#[from]` so bare `?` never hides conversions or collides when two variants
  share `std::io::Error` or `reqwest::Error`.
- **Never synthesize `std::io::Error::new(ErrorKind::InvalidInput, domain_err)`** to
  shoehorn a typed domain error into an I/O variant. See
  [Explicit `#[source]` & Transparent Delegation in `patterns.md`](patterns.md#explicit-source-over-implicit-from).

---

## 3. Type Shape by Failure-Mode Cardinality & Restraint

Choose struct vs. enum strictly by how many distinct failure modes exist (never write a
1-variant enum):

- **Unit struct** (`pub struct TempDirPathEscapeError;`, `pub struct MdParseError;`): 1
  failure mode, no payload or upstream source. Ideal for pure in-memory checks where the
  caller already holds the rejected input (just like `std::path::StripPrefixError`),
  avoiding pointless single-field wrappers around `PathBuf` or `&str`.
- **Newtype / field struct**
  (`pub struct HttpClientError(#[source] pub reqwest::Error);`,
  `pub struct InvalidHexColorError { pub input: String }`): 1 failure mode carrying an
  upstream error or context fields. Bridges the orphan rule for `miette::Diagnostic`, adds
  domain context while preserving `Error::source()`, and decouples public APIs from foreign
  crate error types.
- **Enum** (`pub enum TempDirError { ... }`, `pub enum DownloadFileError { ... }`): 2+
  distinct failure modes that callers may match on or diagnose separately.

### Avoid Over-Nesting & Over-Fragmentation

1. **Prefer one cohesive module-level error enum over per-method error fragmentation**:
   Group closely related stateful/I/O operations in one module under a single flat error
   enum (e.g., `TempDirError` with `InvalidBaseDir(PathBuf)`, `InvalidChildPath(PathBuf)`,
   and `Io { path, #[source] source_error }` shared across `try_new`, `try_new_in`, and
   `try_create_subdir`). Splitting one tiny module into per-method enums solely to avoid an
   unreachable variant no caller matches on forces every downstream caller (`ExecFileError`,
   `HermeticExecContextError`, `UpgradeError`) to carry 2–3 redundant variants instead of
   one `TempDir(TempDirError)`. Keep pure in-memory checks separate with a zero-sized unit
   struct (`TempDirPathEscapeError` on `TempDir::try_join()`) so pure functions don't pull
   in `Io`.
2. **No pointless single-field data wrapper structs**: Do not wrap a caller-owned value
   like `PathBuf` into a standalone error struct solely to thread it through `transparent`
   outer variants. Use a zero-sized unit struct (`TempDirPathEscapeError`) for pure
   validation APIs and keep `PathBuf` payloads inline inside the module's error enum
   (`TempDirError::InvalidBaseDir(PathBuf)`, `TempDirError::InvalidChildPath(PathBuf)`).
3. **No redundant enum-in-enum nesting or synthetic `io::Error` wrappers**: Avoid wrapping
   one error enum inside another when it creates duplicate match paths for the same
   underlying failure, and never box a typed domain error into
   `std::io::Error::new(ErrorKind::InvalidInput, err)` just to reuse an `Io` variant.

See [Error Struct vs. Error Enum in `patterns.md`](patterns.md#error-struct-vs-error-enum-when-to-use-each).

---

## 4. Library vs. System-Edge Boundaries

- **Libraries return concrete typed errors**: Library crates (`r3bl_tui`) and application
  library modules (`cmdr/src/*`, `build-infra/src/*`, `rust-analyzer-mcp-server/src/*`)
  **must** return concrete typed errors (`Result<T, MyError>`) deriving
  `#[derive(Debug, thiserror::Error, miette::Diagnostic)]`, or bare `T` when infallible.
- **System edges use `miette::Result<T>`**: Reserve `miette::Result<T>` (`miette::Report`)
  strictly for binary entry points (`src/bin/*.rs` / `main.rs`, `examples/`, `#[test]`)
  and `dyn`-compatible heterogeneous plugin traits (`App`, `Component`, `SurfaceRender`).
  Because `miette::Report` implements `From<E: miette::Diagnostic>`, typed errors convert
  via bare `?` at the edge with zero `.into_diagnostic()` noise.
- **Preserve context**: Avoid lossy conversions (such as formatting a `miette::Report` or
  typed error into `Other(String)`).

---

## 5. 4-Tier Semantic Naming & `try_` Prefix

Never conflate errors, `Result` aliases, programmatic outcomes, and human-facing reports
under overlapping `*Result` names:

| Suffix | Role | Intended Consumer | Examples |
| :--- | :--- | :--- | :--- |
| **`*Error`** | Typed, matchable failure (`thiserror::Error + miette::Diagnostic`) | Callers matching or wrapping `Err(e)` | `CommandRunError`, `HttpClientError`, `TempDirError` |
| **`*Result`** | Strictly `std::result::Result<T, E>` or thin alias | `?` propagation | `Result<T, E>`, `miette::Result<T>`, `FsOpResult<T>` |
| **`*Outcome`** | Structured, unformatted domain state from an operation that ran | Domain logic inspecting fields / `match`ing | `ProcessExecutionOutcome`, `CommandRunOutcome<T>`, `StartOutcome` |
| **`*Report`** | Formatted presentation/log payload at CLI/UI boundary | Operators/users (`println!`, logs); never branched on | `CommandRunReport<T>`, `miette::Report` |

### Prefix Fallible `Result` Functions with `try_` (Not `Option`) & Pair with `res_` / `maybe_`

Reserve `try_` strictly for free functions and inherent methods returning `Result<T, E>`
(or a `Future`/wrapper resolving to `Result<T, E>`), matching `std::convert::TryFrom`
(e.g., `TempDir::try_new`, `try_from_seed_file`, `try_get_workspace_root`, `try_choose`).

- **Functions returning `Option<T>` (do NOT add `try_`)**: Name them with `std`-style
  plain or checked names (`validate_base_dir_path`, `checked_add`, `get_*`, `find_*`,
  `parse_*`, `new`) so callers can tell at a glance whether a call returns `Result`
  (`try_*`) or `Option` (no `try_`).
- **Binding prefixes (`res_` vs. `maybe_`)**: When assigning the return value directly to
  a variable (without immediately unwrapping via `?` or `let Some(...)`), prefix `Result`
  bindings with `res_` (`let res_dir = TempDir::try_new();`) and `Option` bindings with
  `maybe_` (`let maybe_path = validate_base_dir_path(path);`). Drop the prefix once
  unwrapped (see `design-philosophy` and `run-clippy`).
- **Other `Result` exceptions (do NOT add `try_`)**: `fn main`, `#[test]` /
  `#[tokio::test]`, trait methods (`FromStr`, `Display`, `App`, `Component`, `Run`), and
  unconditional `Err(...)` constructors (`LayoutError::new_error_result*`).

---

## 6. Practical Helpers

- **Derive serde enum deserialization via `#[serde(rename_all = "...")]`**: Never write
  `#[serde(try_from = "String")]` + manual `FromStr` / `TryFrom` + custom error
  boilerplate on unit enums (reserve `#[serde(try_from = "String")]` strictly for
  composite structs like `CrateVersion { major, minor, patch }`).
- **Closure sandbox for custom control flow**: When bridging into custom control-flow
  enums (like `ControlFlowLimited`), keep `?` inside a closure returning `Result` and
  convert once at the boundary via `.into()`.

---

## Supporting Files

- `patterns.md` - Detailed good/bad examples, trait diagrams, and decision tables

## Related Skills

- `design-philosophy` - Cognitive load, progressive disclosure, type safety, abstraction
  worth
- `design-cli-args` - `clap` CLI argument standards and domain-vs-CLI adapter separation
- `write-structured-tracing` - Structured logging and diagnostic tracing standards
