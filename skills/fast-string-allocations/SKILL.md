---
name: fast-string-allocations
description:
    Zero-allocation Rust string building strategies. Use when formatting strings,
    generating ANSI codes, or writing hot loops in Rust to avoid heap allocations and
    Formatter state machine overhead.
---

# Fast String Allocations & Zero-Overhead Formatting

When writing code that involves string building, formatting, or rendering (especially in
the TUI engine, logging, or event loops), you MUST adhere to the codebase's strict
zero-allocation architecture.

## When to Use

- When building ANSI escape sequences
- When building strings in a 60 FPS event loop or render cycle
- When using `tracing::*!` macros
- Whenever you are tempted to use `format!` or `write!` on a `Formatter`

## Core Strategy

Read the full documentation at
`mod@crate::core::common::fast_strings#string-allocation-performance-strategy` for
detailed architectural constraints.

Choosing the right tool starts with **two distinct paths**:

- **Path A — Bypass `Formatter` completely** (hot loops where you own a reusable
  `&mut String` or `&mut Vec<u8>` buffer): direct `push_str()`,
  `FastStringify::write_to_buf()`, `Utf8ByteBufExt::push_char_utf8()`, `format_no_alloc!`.
  The `Formatter` state machine never runs.
- **Path B — Optimize out intermediate `String` allocations when `Formatter` is
  unavoidable** (call sites already inside `Display`, `println!`, `writeln!`,
  `tracing::*!`, or `format!`): return a lazy `Display` formatter adapter
  (`fmt_*() -> *Formatter<'_>`) that streams directly into `Formatter::write_str()` with
  zero throwaway `String` allocations.

### Performance Hierarchy (Fastest to Slowest)

1. **Path A — Direct `push_str()` / `Utf8ByteBufExt`** - Zero overhead, direct memory
   copy into a caller-owned buffer.
2. **Path B — Lazy `Display` Formatter Adapter (`fmt_*() -> *Formatter<'_>`)** - Zero
   intermediate heap allocations when `Formatter` is unavoidable; borrows inputs + context
   and streams directly into `Formatter` on demand (and gives `.to_string()` for free via
   `Display`).
3. **Path A — `format_no_alloc!`** - Zero heap allocations, reuses existing heap.
4. **Path A/B — `FastStringify`** - Direct `write_to_buf()` in hot loops (Path A);
   optional `generate_impl_display_for_fast_stringify!` uses one temporary heap buffer to
   batch *many* small writes into a single `f.write_str()` call.
5. **`inline_string!`** - Stack allocated (16 bytes), but dynamically spills to the heap
   if exceeded.
6. **Eager `format!` / repeated `write!`** - Always heap allocates (`format!`) OR uses
   heavy formatter overhead (`write!`). Avoid in hot paths.

## Implementation Guidelines

### 1. Lazy `Display` Formatter Adapters (`fmt_*() -> *Formatter<'_>`)

Prefer returning a tiny, concrete, `Copy` borrow wrapper implementing `std::fmt::Display`
(just like `std::path::Path::display()`) instead of eagerly allocating a `String` or
`InlineString` when **all three conditions hold**:

1. **Context-parameterized or alternate formatting**: Default `Display` cannot express
   extra runtime context or encoding (e.g., `ColorSupport`, a line separator `&str`,
   comma-grouped digits, lowercase hex, or `OSC 8` URI wrapping).
2. **Formatting-sink callers**: Callers primarily pass the value to `write!`, `println!`,
   `eprintln!`, `tracing::*!(x = %...)`, or `format!`. Callers needing an owned `String`
   still get `.to_string()` for free via `std`'s blanket `ToString` impl.
3. **Direct streaming or stack-buffer encoding**: `Display::fmt()` can stream slices
   straight into `f: &mut Formatter<'_>` or encode into a small fixed stack buffer
   (`[u8; N]`) with zero intermediate `String` allocations.

**Conventions:**
- Name the factory `fmt_*` (not `format_*`, which implies eager `String` allocation) and
  return a **concrete named struct** (`pub struct *Formatter<'a>` with private fields,
  `#[derive(Debug, Clone, Copy)]`) rather than opaque `impl Display + '_`, so callers can
  name the type and derive `Debug`/`Copy`.
- Defer all rendering work until `Display::fmt(&self, f: &mut Formatter<'_>)`.

**When NOT to use:**
- **Cold-path UI/error message builders** whose callers store or return owned `String`s —
  an adapter struct adds ceremony for zero payoff (*Abstractions Must Earn Their Keep*).
- **Types with a single canonical representation** — implement `Display` (or
  `FastStringify`) directly on the type itself.

**Codebase exemplars:**
- **Context-bound rendering**: `CliTextInline::fmt_with_color_support(&self, ColorSupport) -> CliTextInlineFormatter<'_>`
  (`tui/src/core/ansi/generator/cli_text.rs`)
- **Stack-buffer numeric/byte encoding (0 heap allocs)**: `HexSlice<'a>`
  (`tui/src/core/common/fast_strings/hex_slice.rs`) and `fmt_with_commas(usize) -> NumberWithCommasFormatter` /
  `fmt_as_kibibytes_with_commas(usize) -> KibibytesWithCommasFormatter`
  (`tui/src/core/common/common_math.rs`)
- **Delimited streaming (0 heap allocs)**: `EditorBuffer::fmt_with_separator(&self, &str) -> EditorBufferFormatter<'_>`
  (`tui/src/tui/editor/editor_buffer/buffer_struct.rs`)
- **Protocol framing & on-the-fly escaping**: `fmt_hyperlink(&str, &str) -> OscHyperlinkFormatter<'_>` and
  `fmt_file_hyperlink(&Path) -> OscFileHyperlinkFormatter<'_>`
  (`tui/src/core/ansi/osc/osc_hyperlink.rs`)

```rust
#[derive(Debug, Clone, Copy)]
pub struct CliTextInlineFormatter<'a> {
    cli_text: &'a CliTextInline,
    color_support: ColorSupport,
}

impl Display for CliTextInlineFormatter<'_> {
    fn fmt(&self, f: &mut Formatter<'_>) -> std::fmt::Result {
        helpers::render_to_bytes_then_apply(
            self.cli_text,
            self.color_support,
            |bytes| f.write_str(String::from_utf8_lossy(bytes).as_ref()),
        )
    }
}
```

### 2. The `FastStringify` Trait (Path A Hot Loops & Multi-Piece Batching)

Use for custom types (like `ANSI` codes) that are serialized millions of times.

- In hot loops where you own the buffer, call `write_to_buf(&mut buf)` directly to bypass
  the `Formatter` state machine completely (Path A).
- Use `generate_impl_display_for_fast_stringify!` to auto-generate `Display` ONLY when
  `write_to_buf` batches *many* small writes into one `f.write_str()` call.
- **When to skip `generate_impl_display_for_fast_stringify!`:** The macro allocates a
  temporary `BufTextStorage` `String` on every `Display::fmt()` call. If your type already
  produces a single contiguous slice (like `CliTextInline` via `PixelCharRenderer`) or can
  stream directly to `Formatter`, implement `Display` directly instead to avoid that
  throwaway `String`.

### 3. The `inline_string!` Macro

Use for stack-allocated strings (16 bytes).

- Drop-in replacement for `format!`.
- The primary use case is the core Editor Component and `tracing::*!` macros.
- **Warning:** If text exceeds 16 bytes, it spills to the heap and incurs the cost of
  `format!`.

### 4. The `format_no_alloc!` Macro

Use for hot loops where the string is guaranteed to exceed 16 bytes (meaning
`inline_string!` would spill).

- Hoist a `String::with_capacity(N)` outside the loop.
- Pass the hoisted string into the macro inside the loop to clear and write into the
  existing capacity.
- Zero allocations per tick.
