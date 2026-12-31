# codepic — Photo to Code Animation Converter (Built in Blood)

My first project built in **[Blood](https://blood-lang.org)** (`blood-lang` `0.0.28`): a fast, zero-FFI photo-to-code animation converter and interactive HTML5 studio.

Give it any photo (PNG, JPEG, GIF, WebP, BMP, QOI, PPM, TGA, TIFF) — or run it with no arguments to render a procedural ringed-planet scene — and `codepic` converts the image into **coding symbols**, detects **edges & contours**, and animates it in **8 different ways** either live in your **24-bit truecolor terminal** or as a **self-contained responsive HTML5 studio** (`studio.html`) for desktop, tablet, and phone.

---

## What I Built

### 1. Blood Core Engine (`image` + Sobel Edge Detection + 8 Animations)
- **[grid.blood](grid.blood):** Decodes and resizes images using Blood's pure `image` package, applies monospace cell-aspect compensation (`0.52`), composites alpha, and runs a 3×3 **Sobel edge detector** to extract edge magnitude and quantized tangent orientation (`-`, `|`, `/`, `\`). Also includes a procedural ringed-planet & mountain scene generator.
- **[palettes.blood](palettes.blood):**
  - **7 Coding Symbol Palettes:** `syntax` (` .,:;=+-*/<>[]{}()#@&%$`), `brackets`, `binary` (` 01`), `hex`, `edges` (Sobel contour symbols + fill), `code` (real Blood source code woven into the photo), and `blocks`.
  - **6 Color Themes:** `truecolor`, `matrix`, `amber`, `cyber`, `blood`, `mono`.
- **[animate.blood](animate.blood):** **8 deterministic animation modes:**
  - `matrix` — cascading code rain that locks into the photo
  - `typewriter` — character-by-character reveal with blinking cursor & decode scramble
  - `wave` — radial sinusoidal ripple & luminance shimmer
  - `glitch` — horizontal scanline tears, RGB channel split, and symbol bursts
  - `pulse` — breathing glow with edge emphasis
  - `spiral` — polar vortex reveal from the center outward
  - `scanner` — glowing CRT radar sweep bar
  - `scatter` — coding symbols fly in from random offsets and crystallize into the photo

### 2. Two Outputs Powered by One Codebase
- **[render_ansi.blood](render_ansi.blood):** Plays smooth 24-bit truecolor ANSI animations directly in the terminal (with alternate screen buffer & color-run coalescing) or prints a static frame / plain text snapshot.
- **[export_html.blood](export_html.blood):** Generates a **zero-dependency, responsive HTML5 Canvas studio** (`studio.html`) that works across desktop, tablet, and mobile screens:
  - **Personal Photo Uploads:** Click to browse, drag-and-drop, or paste (`Cmd+V` / `Ctrl+V`) any image directly in the browser.
  - **Automatic Image Detection:** Analyzes uploaded photos for scene profile (*Portrait*, *Detailed / Line Art*, *Low-Light*, *Vibrant*, *Balanced*), edge density, and dominant colors, with a 1-click **Auto-Tune** button.
  - **Max Detail by Default:** Defaults to `180` columns so photos stay sharp and recognizable right away, with a collapsible **Fine-tune** drawer (`Detail`, `Speed`, `Contrast`, `Soft Glow`, `Edge Sensitivity`, `Edge Focus`, `Invert`).
  - **Split Compare View:** Draggable before/after divider to compare the original photo against the animated code output, plus **Copy Code** and **Save PNG**.

---

## Why Building This in Blood Was So Impressive

Building a complete image-processing CLI and studio exporter from scratch in **Blood `0.0.28`** felt noticeably different from traditional systems and scripting stacks:

| Area | Traditional Languages (Rust / C++ / Python) | Blood (`blood-lang` 0.0.28) |
|---|---|---|
| **Image Decoding** | In C/C++ or Rust, you pick between C bindings (`stb_image`, `libpng`, `libjpeg`) or managing crate features. In Python, you install native C-backed `Pillow`. | `blood pkg add image` gave a **100% pure-Blood** decoder & resizer for PNG, JPEG, GIF, WebP, BMP, QOI, PPM, TGA, and TIFF with **zero FFI and zero C toolchain headaches**. |
| **Side Effects & Safety** | Any function can silently read files, sleep, or print to stdout, making testing & sandboxing harder unless you manually pass traits/mocks everywhere. | **Explicit effect tracking** (`needs { std.sys.Fs, std.sys.Stdio, std.sys.Clock }`) forces I/O boundaries to be crystal clear at compile time, while pure core logic (`grid.blood`, `animate.blood`, `palettes.blood`) is guaranteed effect-free. |
| **Memory & Ownership** | C/C++ risks UB; Rust requires lifetime parameters (`'a`) and explicit `mut` everywhere; GC languages pay runtime overhead. | **Compile-time ownership without lifetime annotations.** Locals are mutable until borrowed (`let` instead of `let mut`), and `mut`/`move` are explicit at call sites — catching borrow conflicts immediately without Rust's lifetime noise. |
| **Feedback Loop & Testing** | Full test suites re-run unchanged tests; linters are separate tools. | **Smart incremental checks & test caching:** editing `main.blood` only re-ran the 1 affected test (`cached=5, executed=1, passed=6`), and `blood lint` caught dead exports and swallowed `catch` arms out of the box. |
| **Binary & Tooling** | Separate formatters, test runners, package managers, and bundlers. | One cohesive CLI (`blood check`, `blood test`, `blood lint`, `blood build`) producing a **1.3 MB native ARM64 binary**. |

**Honest pre-alpha notes (`0.0.28`):**
- Blood is strict about numeric/char literal types and conversions (`.to_u64()`, `.to_f64()`, `.to_i64()` instead of `as`), which takes a few minutes to get used to, though the compiler diagnostics explain the exact fix every time.
- Test blocks propagate errors directly with `?` without needing `fails { ... }` clauses.

---

## Quick Start

Requires [Blood](https://blood-lang.org) (`0.0.28+`):

```sh
# Check, test, lint, and build native binary
blood check
blood test
blood lint
blood build codepic.main -o ./codepic

# Export an interactive HTML studio (defaults to 180 cols max detail)
./codepic path/to/photo.jpg --export studio.html
open studio.html

# Play 24-bit truecolor animation directly in your terminal
./codepic path/to/photo.png --mode matrix --palette syntax --theme truecolor --frames 120

# Try the built-in procedural scene with no photo argument
./codepic --mode glitch --palette edges --theme cyber --export studio.html
```

### CLI Options
```text
--mode, -m NAME       matrix | typewriter | wave | glitch | pulse | spiral | scanner | scatter
--palette, -p NAME    syntax | brackets | binary | hex | edges | code | blocks
--theme, -t NAME      truecolor | matrix | amber | cyber | blood | mono
--cols, -c N          Output width in columns (default: 180 for --export, 96 for terminal)
--contrast F          Contrast multiplier (0.4..2.5, default: 1.15)
--invert              Invert dark/light symbol mapping
--fps N               Terminal playback FPS (1..60, default: 18)
--frames N            Terminal playback frame count (default: 120)
--once                Print a single static ANSI frame and exit
--export, -o FILE     Export standalone responsive HTML5 studio
--text FILE           Save a plain-text code snapshot
```
