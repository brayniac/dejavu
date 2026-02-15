# CLAUDE.md

## Project Overview

**dejavu** is a minimal Rust library that embeds the DejaVu font family (v2.37) as static byte arrays, allowing Rust applications to bundle fonts without external file dependencies. It has zero external dependencies.

- **Author:** Brian Martin (brayniac@gmail.com)
- **License:** Dual MIT/Apache-2.0
- **Rust Edition:** 2018
- **Crate Version:** 2.37.0 (tracks the DejaVu font version)

## Repository Structure

```
dejavu/
├── Cargo.toml                              # Package manifest (no dependencies)
├── src/
│   └── lib.rs                              # Entire library source (~120 lines)
└── assets/
    └── dejavu-fonts-ttf-2.37/
        ├── ttf/                            # 23 TTF font files embedded at compile time
        ├── fontconfig/                     # FontConfig configuration files
        ├── LICENSE                          # DejaVu font license
        └── ...                             # Font documentation (AUTHORS, BUGS, NEWS, etc.)
```

## Build Commands

```bash
cargo build          # Build the library
cargo test           # Run tests (none currently exist)
cargo doc --open     # Generate and view API documentation
cargo clippy         # Run linter (no clippy config; use defaults)
cargo fmt --check    # Check formatting (no rustfmt config; use defaults)
```

There is no CI/CD pipeline configured. No special environment variables or feature flags are needed.

## Architecture

The entire library lives in `src/lib.rs`. It is organized into 5 public modules, one per font family:

| Module | Font Family | Variants |
|--------|-------------|----------|
| `sans` | DejaVu Sans | `regular()`, `bold()`, `bold_oblique()`, `extra_light()`, `oblique()` |
| `sans_condensed` | DejaVu Sans Condensed | `regular()`, `bold()`, `bold_oblique()`, `oblique()` |
| `sans_mono` | DejaVu Sans Mono | `regular()`, `bold()`, `bold_oblique()`, `oblique()` |
| `serif` | DejaVu Serif | `regular()`, `bold()`, `bold_italic()`, `italic()` |
| `serif_condensed` | DejaVu Serif Condensed | `regular()`, `bold()`, `bold_italic()`, `italic()` |

Every public function has the same signature:

```rust
pub fn variant_name() -> &'static [u8]
```

Font bytes are embedded at compile time via `include_bytes!()` pointing to the corresponding TTF file under `assets/dejavu-fonts-ttf-2.37/ttf/`.

## Code Conventions

- **Single-file library:** All code lives in `src/lib.rs`. Keep it that way unless the scope grows significantly.
- **Module naming:** Snake_case matching the font family (e.g., `sans_mono`, `serif_condensed`).
- **Function naming:** Lowercase variant descriptors (`regular`, `bold`, `bold_oblique`, `italic`, `extra_light`). Note: Sans/Mono families use `oblique`; Serif families use `italic` — this matches the actual font file naming.
- **Doc comments:** Every public item has a `///` doc comment with the full font name (e.g., `/// DejaVu Sans Mono Bold`).
- **No external dependencies:** This crate intentionally has zero dependencies. Do not add any.
- **Font assets:** TTF files live under `assets/dejavu-fonts-ttf-2.37/ttf/` and are referenced via relative paths from `src/lib.rs`.

## Key Considerations When Making Changes

1. **Binary size:** Each font file is ~300KB-700KB. Adding fonts increases the compiled binary size for all consumers. Be deliberate about additions.
2. **Version alignment:** The crate version (2.37.0) tracks the DejaVu font version (2.37). If fonts are updated, the crate version should follow.
3. **API stability:** Downstream crates depend on the module and function names. Renaming or removing a public function is a breaking change.
4. **Adding a new font variant:** Add the TTF file to `assets/dejavu-fonts-ttf-2.37/ttf/`, then add a function in the appropriate module in `src/lib.rs` following the existing pattern.
5. **`include_bytes!` paths:** All paths are relative to `src/lib.rs` (i.e., `../assets/...`).
