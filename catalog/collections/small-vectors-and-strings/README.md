# Small vectors and strings

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md)</sub>

**The default:** Vec and String.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**flexstr (LocalStr/SharedStr, borrowed, inline, ref-counted or boxed string)**](nu11ptr-flexstr.md) | String replacement that is borrowed, inline, Rc/Arc or boxed: optimized values clone 18x faster than String at 10 bytes and at Rc/Arc speed on the heap. | A | ✅ Holds up |
| [**std Vec growth skips capacities 1 and 2 (Rust 1.45)**](std-vec-min-non-zero-cap.md) | Since Rust 1.45, a Vec grown by push starts at capacity 4 (8 for bytes) instead of 1, removing two reallocations for small Vecs. | B | ✅ Holds up |
| [**ecow (EcoString, 16-byte clone-on-write string)**](typst-ecow.md) | 16-byte clone-on-write string from the Typst compiler: clones in a flat 11 ns at any heap length, or 0.5 ns inline, vs 18 to 24 ns for String. | D | ✅ Holds up |
| [**smol_str (inline immutable string)**](rust-lang-rust-analyzer-smol-str.md) | Immutable string type that stores up to 23 bytes inline and clones in O(1); far fewer allocations than String for short tokens. | B | 🟡 Holds up in part |
| [**beef (compact Cow)**](maciejhirsz-beef.md) | Cow replacement whose 2-word lean::Cow halves the size of 2020's std Cow<str> and creates borrowed values 1.8x faster; the 3-word Cow now matches std's size. | C | 🟡 Holds up in part |
| [**arcstr (ArcStr, thin reference-counted string)**](thomcc-arcstr.md) | Thin (8-byte) reference-counted string with const literals: clones in about 15 ns vs 18 to 24 ns for String, but slower than Arc<str>'s 11 ns. | D | 🟡 Holds up in part |
| [**compact_str (CompactString, 24-byte inline string)**](parkmycar-compact-str.md) | Mutable String replacement that stores strings up to 24 bytes inline in the same 24 bytes; avoids allocations for short strings. | D | 🟡 Holds up in part |
| [**hipstr (HipStr, shared string with 23 bytes inline)**](polazarus-hipstr.md) | Shared copy-on-write String alternative with 23 bytes inline: clones in about 0.7 ns vs 18 ns for String, but heap creation costs about 2.5x. | D | 🟡 Holds up in part |
| [**kstring (KString, inline key string)**](cobalt-org-kstring.md) | Deprecated map-key string: 1- to 15-byte keys are created 2.5 to 5x faster than String and clone in 1.3 ns vs 18 ns; longer keys gain little. | D | 🟡 Holds up in part |
| [**ustr (global string interner)**](anderslanglands-ustr.md) | Global, never-freed string cache whose handles copy, compare and hash at pointer cost; slower than String::from to create, and its only published comparison is a chart. | D | 🟡 Holds up in part |
| [**smartstring (SmartString inline string)**](bodil-smartstring.md) | Archived inline-string String replacement; it saves allocations, but an independent benchmark drops it from access tests for being slow. | D | ❌ Doesn't hold up |
