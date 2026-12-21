# Design Errors: Patterns & Examples

Detailed good/bad examples supporting [`SKILL.md`](SKILL.md).

## Standard `thiserror::Error` + `miette::Diagnostic` Derives

### Bad: Stringly-Typed Errors (No type information)

```rust
fn process() -> Result<(), String> {
    Err("Something went wrong".to_string())
}
```

### Bad: Manual `Display` and `std::error::Error` Boilerplate

Never manually implement `std::fmt::Display` or `std::error::Error` for custom error enums
or structs. Doing so generates unnecessary boilerplate and invites low-value unit tests
just to exercise the formatting match arms.

```rust
// ❌ Bad: Manual Display and Error trait implementations
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum VersionParseErrorKind {
    WrongSegmentCount,
    InvalidMajor,
}

impl std::fmt::Display for VersionParseErrorKind {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match self {
            Self::WrongSegmentCount => f.write_str("Invalid semantic version"),
            Self::InvalidMajor => f.write_str("Invalid u16 major version segment"),
        }
    }
}

impl std::error::Error for VersionParseErrorKind {}
```

### Good: Custom Error Enums & Structs (with `thiserror::Error` and `miette::Diagnostic`)

Always derive both `thiserror::Error` and `miette::Diagnostic` on custom error enums and
structs:

```rust
// ✅ Good: Zero-boilerplate derive with thiserror::Error and miette::Diagnostic
#[derive(Debug, Clone, Copy, PartialEq, Eq, thiserror::Error, miette::Diagnostic)]
pub enum VersionParseErrorKind {
    #[error("Invalid semantic version: expected 'MAJOR.MINOR.PATCH'")]
    WrongSegmentCount,
    #[error("Invalid u16 major version segment")]
    InvalidMajor,
}

// ✅ Good: Rich public-facing error with diagnostic code and help hint
#[derive(Debug, thiserror::Error, miette::Diagnostic)]
pub enum MyError {
    #[error("Something went wrong: {0}")]
    #[diagnostic(
        code(r3bl_tui::feature::description),
        help("Provide a helpful hint to the user")
    )]
    InternalError(String),
}

fn process() -> Result<(), MyError> { ... }
```

---

## Library vs. Application Error Boundaries

### Bad: Returning `miette::Result` from Library Helpers

```rust
// ❌ Bad: Erases the concrete error type into `miette::Report`.
// Typed downstream callers cannot match on it or attach it via `#[source]`,
// tempting them into lossy `format!("{err:#}")` / `Other(String)` squashing.
pub fn create_http_client() -> miette::Result<reqwest::Client> {
    reqwest::Client::builder()
        .user_agent(R3BL_USER_AGENT)
        .build()
        .into_diagnostic()
}
```

### Good: Typed Wrapper Error in Libraries, `miette::Result` Only at App Boundaries

```rust
// ✅ Good: Concrete library error deriving both `thiserror::Error` and `miette::Diagnostic`.
// `#[source]` marks the field as `Error::source()` without generating an implicit `From`.
#[derive(Debug, thiserror::Error, miette::Diagnostic)]
#[error("Failed to create HTTP client")]
pub struct HttpClientError(#[source] pub reqwest::Error);

pub fn try_create_http_client() -> Result<reqwest::Client, HttpClientError> {
    reqwest::Client::builder()
        .user_agent(R3BL_USER_AGENT)
        .build()
        .map_err(HttpClientError)
}

// Binary entry point (`src/bin/*.rs` / `main()`): bare `?` works automatically
// because `HttpClientError` implements `miette::Diagnostic`.
fn main() -> miette::Result<()> {
    let _client = try_create_http_client()?;
    Ok(())
}
```

---

## 4-Tier Outcome & Error Naming (`Error` / `Result` / `Outcome` / `Report`)

Keep the four layers of execution and error reporting semantically distinct so callers
immediately know whether a type is meant for `?` propagation, programmatic branching, or
terminal rendering:

| Suffix | Role | Intended Consumer | Examples |
| :--- | :--- | :--- | :--- |
| **`*Error`** | Typed, matchable failure (`thiserror::Error + miette::Diagnostic`) | Callers matching or wrapping `Err(e)` | `CommandRunError`, `HttpClientError`, `RawModeError` |
| **`*Result`** | `std::result::Result<T, E>` (or thin alias) | `?` propagation | `Result<T, E>`, `miette::Result<T>`, `FsOpResult<T>` |
| **`*Outcome`** | Structured domain data from an operation that ran (unformatted) | Domain logic inspecting fields or `match`ing variants | `ProcessExecutionOutcome`, `CommandRunOutcome<T>`, `StartOutcome` |
| **`*Report`** | Human/operator-facing presentation payload (`Display`, colors, `tracing`, diagnostics) | CLI/UI exit boundary (`println!`, logging); never branched on | `CommandRunReport<T>`, `miette::Report` |

### Bad: Overloading `*Result` Across All Layers

```rust
// ❌ Bad: A Result wrapping a "Result" enum, while another "Result" is a tuple alias.
pub enum CommandOutputResult { Success(Output), NonZeroExit(Output), SpawnFailed(io::Error) }
pub type ResultAndCommand<T> = (Result<T, CommandRunError>, Command);
pub enum CommandRunResult<T> { Noop(..), Run(..), Fail(..) }

pub async fn handle_branch_new() -> CommonResult<CommandRunResult<Details>> { ... }
```

### Good: Distinct Semantic Tiers

```rust
// ✅ Good: Each name matches its abstraction layer.
pub enum ProcessExecutionOutcome { Success(Output), NonZeroExit(Output), SpawnFailed(io::Error) }
pub struct CommandRunOutcome<T> { pub result: Result<T, CommandRunError>, pub command: TokioCommand }
pub enum CommandRunReport<T: Debug + Display> { Noop(..), Run(..), Fail(..) }

pub async fn try_handle_branch_new() -> Result<CommandRunReport<Details>, GitiBranchError> { ... }
```

---

## Error Struct vs. Error Enum (When to Use Each)

Both error structs and error enums derive the exact same
`#[derive(Debug, thiserror::Error, miette::Diagnostic)]` macros. Choose the shape strictly
by **how many distinct failure modes** the function or module can produce:

| Shape | Cardinality | When to Use | Codebase Examples |
| :--- | :--- | :--- | :--- |
| **Unit struct** (`pub struct FooError;`) | 1 failure mode, no data | Single self-explanatory failure with no extra fields or upstream error (ideal for pure in-memory checks where the caller already holds the input, like `std::path::StripPrefixError`) | `TempDirPathEscapeError`, `MdParseError`, `StylesheetError`, `RRTWorkerStoppedError`, `InvalidPercentageError` |
| **Newtype / field struct** (`pub struct FooError(#[source] pub E);`) | 1 failure mode, with cause or context | Single failure returned standalone by a public API, wrapping 1 upstream error or context field(s); avoids redundant single-variant enums | `HttpClientError(#[source] pub reqwest::Error)`, `InvalidHexColorError { pub input: String }` |
| **Enum** (`pub enum FooError { A(..), B(..) }`) | 2+ distinct failure modes | Cohesive module-level error categories callers may match on or diagnose separately | `TempDirError`, `ExecFileError`, `DownloadFileError`, `CommandRunError`, `GapBufferError` |

### Bad: 1-Variant Enum (Redundant Nesting)

```rust
// ❌ Bad: Only one failure mode, yet forces callers to write `HttpClientError::BuildFailed(e)`
// and `match` on an enum with a single arm.
#[derive(Debug, thiserror::Error, miette::Diagnostic)]
pub enum HttpClientError {
    #[error("Failed to create HTTP client")]
    BuildFailed(#[source] reqwest::Error),
}
```

### Good: Newtype Error Struct for 1 Failure Mode, Enum for 2+ Failure Modes

```rust
// ✅ Good (1 failure mode): Newtype struct wraps the single foreign error.
#[derive(Debug, thiserror::Error, miette::Diagnostic)]
#[error("Failed to create HTTP client")]
pub struct HttpClientError(#[source] pub reqwest::Error);

// ✅ Good (3 failure modes): Higher-level enum wires every wrapped error with `#[source]`
// and constructs variants explicitly at call sites via `.map_err(...)`.
#[derive(Debug, thiserror::Error, miette::Diagnostic)]
pub enum DownloadFileError {
    #[error("Failed to create HTTP client")]
    HttpClientCreateFailed(#[source] HttpClientError),

    #[error("HTTP download from '{url}' failed")]
    HttpRequestFailed {
        url: String,
        #[source]
        src_err: reqwest::Error,
    },

    #[error("Failed to write downloaded file '{}'", path.display())]
    FileIo {
        path: PathBuf,
        #[source]
        src_err: std::io::Error,
    },
}

pub async fn try_download(url: &str) -> Result<(), DownloadFileError> {
    let client = try_create_http_client()
        .map_err(DownloadFileError::HttpClientCreateFailed)?;
    let resp = client.get(url).send().await.map_err(|src_err| {
        DownloadFileError::HttpRequestFailed { url: url.to_owned(), src_err }
    })?;
    // ...
    Ok(())
}
```

### Why Wrap a Single Third-Party Error in a Newtype Struct?

1. **Enables `miette::Diagnostic` across the orphan rule**: Foreign errors like
   `reqwest::Error` do not implement `miette::Diagnostic`, and Rust forbids implementing
   foreign traits on foreign types. A local newtype derives `miette::Diagnostic` so
   `miette::Result` callers use bare `?` with zero `.into_diagnostic()` noise.
2. **Adds domain context while preserving `Error::source()`**:
   `#[error("Failed to create HTTP client")]` says _what_ our code was doing, while
   `#[source]` keeps the inner `reqwest::Error` in the `╰─▶` chain.
3. **Separates failure domains cleanly**: Client creation (`HttpClientError`) and network
   I/O (`reqwest::Error`) are distinct types with distinct meanings, even though both
   originate from `reqwest`.
4. **Decouples your public API from dependency churn**: Callers depend on
   `HttpClientError` instead of `reqwest::Error`, allowing you to evolve it into an enum
   or swap HTTP crates later without breaking downstream signatures.

---

## Explicit `#[source]` Over Implicit `#[from]`

In `thiserror`, **`#[from]` is strictly `#[source]` plus an auto-generated
`impl From<Inner> for Outer`**. We **prefer `#[source]` + explicit `.map_err(...)`** and
avoid `#[from]`:

| Attribute | Wires `Error::source()` (`miette` cause chain)? | Generates implicit `From<Inner>`? | Works with extra context fields or duplicate inner types? |
| :--- | :---: | :---: | :---: |
| **`#[source]` (Recommended)** | Yes | **No** (explicit `.map_err(...)` at call site) | **Yes** |
| **`#[from]` (Avoid)** | Yes | **Yes** (implicit conversion on bare `?`) | **No** |

**Why we reject `#[from]` despite extra typing:**

1. **Zero hidden control flow**: At every `?` site, `.map_err(MyError::Variant)` makes the
   exact error variant visible inline without jumping to the enum definition to check
   which `From` impl fired.
2. **No ambiguity or `From` collisions**: Multiple failure modes frequently wrap the same
   upstream type (`std::io::Error`, `reqwest::Error`). `#[source]` handles 100% of cases
   uniformly instead of mixing `#[from]` on some variants and `#[source]` on others.
3. **Zero runtime or diagnostic loss**: `#[source]` produces the exact same
   `std::error::Error::source()` chain and `miette` `╰─▶` rendered stack as `#[from]`.

```rust
// ❌ Avoid: Implicit `#[from]` hides which variant `?` produces and breaks if a second
// variant also wraps `std::io::Error`.
#[derive(Debug, thiserror::Error, miette::Diagnostic)]
pub enum ConfigError {
    #[error("Failed to read config")]
    ReadFailed(#[from] std::io::Error),
}

// ✅ Good: Explicit `#[source]` + `.map_err(...)` is unambiguous at every call site and
// scales cleanly when adding more `std::io::Error` failure modes.
#[derive(Debug, thiserror::Error, miette::Diagnostic)]
pub enum ConfigError {
    #[error("Failed to read config")]
    ReadFailed(#[source] std::io::Error),
    #[error("Failed to write config")]
    WriteFailed(#[source] std::io::Error),
}

fn try_load_config(path: &Path) -> Result<String, ConfigError> {
    std::fs::read_to_string(path).map_err(ConfigError::ReadFailed)
}
```

### Transparent Delegation (`#[error(transparent)]` + `#[diagnostic(transparent)]`) vs. `#[source]` and `#[from]`

`#[error(transparent)]` and `#[from]` control **two completely separate axes**:

- **`#[error(transparent)]` + `#[diagnostic(transparent)]` = formatting / flattening.**
  Rust has no anonymous union types (`Result<T, ErrA | ErrB>`). When a higher-level
  operation combines a lower-level module error (`TempDirError`) with its own domain
  failures (such as `ExecFileError` or `UpgradeError`), marking the forwarded variant
  `#[error(transparent)]` + `#[diagnostic(transparent)]` tells `thiserror` and `miette` to
  delegate `Display`, `Error::source()`, and `Diagnostic` directly to the inner error,
  rendering like a flat union `ErrA | ErrB` without inventing a redundant outer message or
  extra `╰─▶` hop, while keeping the variants matchable.
- **`#[from]` = implicit `?` conversion.** It auto-generates `impl From<Inner> for Outer`
  so bare `?` converts silently. Because these axes are independent, we combine
  `#[error(transparent)]` + `#[diagnostic(transparent)]` **without** `#[from]`, pairing it
  with explicit 1-line `.map_err(OuterError::Variant)?` at every call site.

#### Decision Table: `#[error("...")]` vs. Transparent Delegation

- **`#[error(...)]`** is for **user / `Display`** (decorates any variant with 0, 1, or
  multiple fields).
- **`#[diagnostic(...)]`** is for **operator / `Debug`** (fed into `miette::Report`'s
  `Debug` renderer alongside `#[derive(Debug)]` and `#[source]`).
- **Most situations** are Rows 1 and 2 below. Row 3 exists strictly to overcome Rust's
  type-system limitation (no `Result<T, ErrA | ErrB>`), flattening an already well-formed
  standalone error into a **single-field** variant of an outer enum. It does **not** work
  with >1 field or with foreign types (`std::io::Error`) that do not implement
  `miette::Diagnostic`.

| Scenario | Example | Attribute to Use | Why |
| :--- | :--- | :--- | :--- |
| **1. Data-only variant** (no inner `Error`) | `InvalidBaseDir(PathBuf)`, `InvalidChildPath(PathBuf)`, `DisplaySizeTooSmall { min_cols, min_rows }` | `#[error("...")]` | Works with 0, 1, or multiple fields; formats the variant's data for the user (`transparent` won't compile). |
| **2. Raw upstream error, or adding context** | `Io { path, #[source] source_error }`, `WriteStagedFile { path, #[source] src_err }` | `#[error("...")]` + `#[source]` | Inner error lacks context (`std::io::Error` omits the path, doesn't impl `miette::Diagnostic`, and `transparent` only allows 1 field). Your message adds context and chains the cause. |
| **3. Forwarding a complete standalone `Error`** | `StagingTempDir(TempDirError)`, `TempDir(TempDirError)`, `NotInteractive(TerminalNotInteractiveReason)` | `#[error(transparent)]` + `#[diagnostic(transparent)]` | Overcomes Rust's lack of `Result<T, ErrA \| ErrB>` union types by flattening a standalone `Error + Diagnostic` into a 1-field variant invisibly at runtime. |

```rust
// ✅ Good: One cohesive module-level enum (`TempDirError`) for disk operations
// (`try_new`, `try_new_in`, `try_create_subdir`), plus a zero-sized unit struct
// (`TempDirPathEscapeError`) for pure in-memory joins (`try_join`).
#[derive(Debug, thiserror::Error, miette::Diagnostic)]
pub enum TempDirError {
    #[error(
        "base_dir must be non-empty and not contain parent ('..') components: {}",
        .0.display()
    )]
    InvalidBaseDir(PathBuf),

    #[error(
        "sub_dir must be relative and not contain parent ('..') components: {}",
        .0.display()
    )]
    InvalidChildPath(PathBuf),

    #[error("Failed to resolve or create temporary directory '{}'", path.display())]
    Io {
        path: PathBuf,
        #[source]
        source_error: std::io::Error,
    },
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, thiserror::Error, miette::Diagnostic)]
#[error("Path escapes temporary directory: must be relative and not contain parent ('..') components")]
pub struct TempDirPathEscapeError;

// ✅ Good: Outer enums flatten ONE `TempDirError` transparently instead of carrying 2–3
// fragmented temp-dir variants (`TempDirCreateFailed`, `TempDirSubdirCreateFailed`,
// `InvalidTempDirPath`).
#[derive(Debug, thiserror::Error, miette::Diagnostic)]
pub enum ExecFileError {
    #[error(transparent)]
    #[diagnostic(transparent)]
    StagingTempDir(TempDirError),

    #[error("Filesystem I/O failed for '{}'", path.display())]
    FileIo {
        path: PathBuf,
        #[source]
        source_error: std::io::Error,
    },
}

// ❌ Avoid: Fragmenting one small module into per-method error types
// (`TempDirError` + `TempDirCreateSubdirError` + `TempDirChildPathError { path }`)
// that wrap a lone caller-owned `PathBuf` and force 2–3 variants onto every outer enum.

// ❌ Avoid: Synthetic `io::Error` nesting doll wrapping a typed domain error.
let target = dir.try_join(name).map_err(|err| UpgradeError::FileIo {
    path: PathBuf::from(name),
    src_err: std::io::Error::new(std::io::ErrorKind::InvalidInput, err),
})?;
```

---

## Fallible Function Naming (`try_` Prefix) & Binding Prefixes (`res_` / `maybe_`)

Reserve the `try_` prefix strictly for free functions and inherent methods returning
`Result<T, E>` (or a `Future` / availability wrapper resolving to `Result<T, E>`),
matching `std::convert::TryFrom`. Do **not** prefix `Option<T>`-returning functions with
`try_`—use `std`-style plain or checked names so callers can tell `Result` from `Option`
at a glance, and pair return-value bindings with `res_` / `maybe_` (dropping the prefix
once unwrapped):

| Return Type | Function Name Convention | Binding Prefix (Unwrapped drops prefix) | Examples |
| :--- | :--- | :--- | :--- |
| **`Result<T, E>`** | Prefix with `try_` | `res_*` (`let res_dir = ...; let dir = res_dir?;`) | `TempDir::try_new`, `try_from_seed_file`, `try_get_workspace_root`, `try_choose` |
| **`Option<T>`** | **No `try_` prefix** (`std`-style plain or `checked_*` names) | `maybe_*` (`let maybe_path = ...; let Some(path) = maybe_path else { ... };`) | `validate_base_dir_path`, `validate_child_path`, `checked_add`, `get_*`, `find_*`, `parse_*`, `NonZeroU16::new` |
| **Infallible `T`** | No `try_` prefix | Plain noun | `from_bytes`, `is_empty`, `to_format_options`, `Default::default` |
| **`Result` exceptions** | Keep canonical name | `res_*` if bound | `fn main`, `#[test]` functions, trait methods (`FromStr::from_str`, `Display::fmt`, `App`, `Component`, `Run`), unconditional `Err` constructors (`LayoutError::new_error_result*`) |

```rust
// ❌ Avoid: Missing `try_` on Result, or adding `try_` onto Option<T>.
pub fn get_workspace_root() -> Result<PathBuf, GetWorkspaceRootError> { ... }
pub fn try_validate_base_dir_path(path: &Path) -> Option<&Path> { ... }

// ✅ Good: `try_` unambiguously means Result<T, E>; Option<T> uses plain/checked names
// and assigns into `maybe_*` bindings when stored before unwrapping.
pub fn try_get_workspace_root() -> Result<PathBuf, GetWorkspaceRootError> { ... }
pub fn validate_base_dir_path(path: &Path) -> Option<&Path> { ... }

let maybe_path = validate_base_dir_path(&base_dir_path);
let Some(valid_path) = maybe_path else {
    return Err(TempDirError::InvalidBaseDir(base_dir_path));
};
```

---

## Serde Enum Deserialization Without Custom Error Boilerplate

### Bad: `#[serde(try_from = "String")]` and Manual `FromStr` / `TryFrom` on Unit Enums

```rust
// ❌ Bad: 40+ lines of manual FromStr, TryFrom<&str>, TryFrom<String>, and error boilerplate
#[derive(Debug, Clone, Copy, PartialEq, Eq, Deserialize)]
#[serde(try_from = "String")]
pub enum CrateDistribution {
    OpenSource,
    ClosedSource,
}

impl FromStr for CrateDistribution {
    type Err = String; // or a custom 1-variant error type
    fn from_str(s: &str) -> Result<Self, Self::Err> { ... }
}
impl TryFrom<&str> for CrateDistribution { ... }
impl TryFrom<String> for CrateDistribution { ... }
```

### Good: Derive Enum Deserialization & Errors Directly via `#[serde(rename_all = "...")]`

Let `serde` derive both the string deserialization and the invalid-variant error
automatically (reserving `#[serde(try_from = "String")]` strictly for composite structs
like `CrateVersion { major, minor, patch }`):

```rust
// ✅ Good: serde derives the parser and error reporting ("unknown variant ..., expected ...")
#[derive(Debug, Clone, Copy, PartialEq, Eq, Deserialize)]
#[serde(rename_all = "kebab-case")]
pub enum CrateDistribution {
    OpenSource,
    ClosedSource,
}
```

---

## Domain Control Flow vs. Standard Errors

When your architecture requires custom control flow enums (like `ControlFlowLimited`), do
not pollute your "happy path" with nested manual error mappings. Instead, isolate the
standard Rust error handling (`Result` and `?`) in a closure, and convert it at the
boundary using `From` and `.into()`.

### Bad: The Staircase of Doom

```rust
// Forces manual unpacking and multiple return paths.
LineStateControlSignal::Line(buf) => {
    output_device.write(|term| {
        if let Err(err) = line_state.print_data(buf, term) {
            return ControlFlowLimited::ReturnError(err);
        }
        if let Err(err) = term.flush() {
            return ControlFlowLimited::ReturnError(err.into());
        }
        ControlFlowLimited::Continue
    })
}
```

### Good: The Closure Sandbox

```rust
// 1. Implement the bridge
impl<E> From<Result<(), E>> for ControlFlowLimited<E> {
    fn from(res: Result<(), E>) -> Self {
        match res {
            Ok(_) => Self::Continue,
            Err(e) => Self::ReturnError(e),
        }
    }
}

// 2. Use `?` safely inside the closure sandbox
LineStateControlSignal::Line(buf) => {
    output_device.write(|term| {
        line_state.print_data(buf, term)?;
        term.flush()?;
        Ok(()) // Return a standard Result
    }).into()  // Bridge it to the custom ControlFlow
}
```

---

## Quick Reference

| Decision | Ask Yourself |
| :--- | :--- |
| User vs. Operator | "Is this `#[error(...)]` (user / `Display`) or `#[diagnostic(...)]` (operator / `Debug` via `miette::Report`)?" |
| Variant Attribute | "Data-only (`#[error]`), adding context (`#[error]` + `#[source]`), or union glue for an existing standalone `Error + Diagnostic` (`transparent`)?" |
| Struct vs. Enum | "1 failure mode (struct) or 2+ failure modes (enum)? Is a leaf struct actually returned standalone by a public API?" |
| Library vs. Edge | "Library helper (`Result<T, MyError>`) or binary/test/`dyn` UI edge (`miette::Result<T>`)?" |
| 4-Tier Naming | "Is this an `Error`, `Result` alias, domain `Outcome`, or display `Report`?" |
| Fallibility Signal | "Does `Result` use `try_*` + `res_*`, and `Option` omit `try_` + use `maybe_*`?" |
