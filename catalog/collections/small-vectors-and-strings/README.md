# Small vectors and strings

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Collections](../README.md)</sub>

**The default:** Vec and String.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**flexstr (LocalStr/SharedStr, borrowed, inline, ref-counted or boxed string)**](nu11ptr-flexstr.md) | String replacement that is borrowed, inline, Rc/Arc or boxed: optimized values clone 18x faster than String at 10 bytes and at Rc/Arc speed on the heap. | A | ✅ Holds up |
| [**std Vec growth skips capacities 1 and 2 (Rust 1.45)**](std-vec-min-non-zero-cap.md) | Since Rust 1.45, a Vec grown by push starts at capacity 4 (8 for bytes) instead of 1, removing two reallocations for small Vecs. | B | ✅ Holds up |
| [**atone (incrementally resized Vec/VecDeque)**](jonhoo-atone.md) | A VecDeque-like vector that spreads each resize across later pushes, cutting the worst single push from 2.4 ms (Vec) to 26 µs at the same mean cost, in its README benchmark. | C | ✅ Holds up |
| [**intern-mint (byte-slice interning, against internment)**](sweet-security-intern-mint.md) | Byte-slice interner that is 1.2-1.8x faster than internment as a HashMap key under multi-threaded load. | C | ✅ Holds up |
| [**nested (flat Vec<String> / Vec<Vec<T>> replacement)**](tafia-nested.md) | Stores a list of strings or slices in one buffer plus an index vector; collected words 2.1x faster than Vec<String> in its README bench. | C | ✅ Holds up |
| [**std str::repeat and slice::repeat by doubling memcpy (Rust 1.26)**](std-str-repeat.md) | Since Rust 1.26, str::repeat copies the string once and then doubles the filled buffer with memcpy: 8x faster for 100 repeats of a 5-byte string. | C | ✅ Holds up |
| [**std Vec in-place iterate-and-collect specialization (Rust 1.48)**](std-vec-in-place-collect.md) | Since Rust 1.48, vec.into_iter().map(..).collect::<Vec<_>>() writes into the source buffer instead of allocating; 1.1-2.5x faster in std's benches, 15x best case. | C | ✅ Holds up |
| [**ecow (EcoString, 16-byte clone-on-write string)**](typst-ecow.md) | 16-byte clone-on-write string from the Typst compiler: clones in a flat 11 ns at any heap length, or 0.5 ns inline, vs 18 to 24 ns for String. | D | ✅ Holds up |
| [**lean_string (LeanString)**](ryota2357-lean-string.md) | Two-word clone-on-write String with 16 bytes inline; clones charted 1.5-3.3x faster than String, though heap strings are about 1.5x slower to create. | D | ✅ Holds up |
| [**smallbox (inline small Box)**](andylokandy-smallbox.md) | A Box that stores values up to a chosen size inline and only heap-allocates larger ones: about 7x faster than Box for small values, slower than Box when it spills. | A | 🟡 Holds up in part |
| [**smol_str (inline immutable string)**](rust-lang-rust-analyzer-smol-str.md) | Immutable string type that stores up to 23 bytes inline and clones in O(1); far fewer allocations than String for short tokens. | B | 🟡 Holds up in part |
| [**beef (compact Cow)**](maciejhirsz-beef.md) | Cow replacement whose 2-word lean::Cow halves the size of 2020's std Cow<str> and creates borrowed values 1.8x faster; the 3-word Cow now matches std's size. | C | 🟡 Holds up in part |
| [**cold-string (ColdString)**](tomtomwombat-cold-string.md) | One-word immutable string, 8 bytes inline: collections 12-75% smaller and short strings 3-6x faster to create, but reads and longer strings are slower. | C | 🟡 Holds up in part |
| [**combo_vec (ComboVec stack array with heap overflow)**](virxec-combo-vec.md) | Inline-array vector with a Vec for overflow, usable in const contexts; one first-party push benchmark has it 2.1x faster than SmallVec. | C | 🟡 Holds up in part |
| [**fast-cat (concat_str! macro)**](vloldik-fast-cat.md) | A macro that concatenates strings with one pre-sized allocation: 5x faster than format! in its bench, but only 1.5x faster than std's [&str]::concat(). | C | 🟡 Holds up in part |
| [**faststr (cheap-to-clone immutable string)**](volo-rs-faststr.md) | Immutable string from the Volo RPC stack whose clone is an inline copy or refcount bump; it beats String::clone, a deep copy, by 5.6x on 13 bytes and thousands of times on large strings. | C | 🟡 Holds up in part |
| [**inlinable_string (InlinableString)**](fitzgen-inlinable-string.md) | String that keeps up to 30 bytes inline (14 on 32-bit) to skip heap allocation; 2015 microbenchmarks show 2x-26x wins on small strings, none on large. | C | 🟡 Holds up in part |
| [**maybe_path (const-constructible Path wrapper)**](rscarson-maybe-path.md) | A Path wrapper that can be built in a const; its Cow<Path> replacement runs within a nanosecond of Cow either way, and the faster read-only type cannot own data. | C | 🟡 Holds up in part |
| [**str_stack (many small strings in one buffer)**](stebalien-str-stack.md) | Appends many small strings into one shared buffer; building 1000 of them was ~2.5x faster than a Vec<String>, but indexing was 0.73x and iterating 0.35x as fast. | C | 🟡 Holds up in part |
| [**water_buffer (byte buffer, against bytes::BytesMut)**](hassansharara-water-buffer.md) | Raw-pointer byte buffer whose 6-11x lead over BytesMut is confined to byte-at-a-time pushes; bulk writes tie. | C | 🟡 Holds up in part |
| [**arcstr (ArcStr, thin reference-counted string)**](thomcc-arcstr.md) | Thin (8-byte) reference-counted string with const literals: clones in about 15 ns vs 18 to 24 ns for String, but slower than Arc<str>'s 11 ns. | D | 🟡 Holds up in part |
| [**byteview**](fjall-rs-byteview.md) | Immutable, cheaply cloneable byte slice that inlines short values (used by the fjall LSM-tree); 2.7x less memory than Arc<[u8]> for 10-byte values, no gain at 10 KB. | D | 🟡 Holds up in part |
| [**compact_str (CompactString, 24-byte inline string)**](parkmycar-compact-str.md) | Mutable String replacement that stores strings up to 24 bytes inline in the same 24 bytes; avoids allocations for short strings. | D | 🟡 Holds up in part |
| [**hipstr (HipStr, shared string with 23 bytes inline)**](polazarus-hipstr.md) | Shared copy-on-write String alternative with 23 bytes inline: clones in about 0.7 ns vs 18 ns for String, but heap creation costs about 2.5x. | D | 🟡 Holds up in part |
| [**imstr (ImString)**](xfbs-imstr.md) | Arc<String> plus a range: clones charted 1.7-2.2x faster than String but no faster than std's Arc<str>, and creation about 2.3x slower. | D | 🟡 Holds up in part |
| [**kstring (KString, inline key string)**](cobalt-org-kstring.md) | Deprecated map-key string: 1- to 15-byte keys are created 2.5 to 5x faster than String and clone in 1.3 ns vs 18 ns; longer keys gain little. | D | 🟡 Holds up in part |
| [**ustr (global string interner)**](anderslanglands-ustr.md) | Global, never-freed string cache whose handles copy, compare and hash at pointer cost; slower than String::from to create, and its only published comparison is a chart. | D | 🟡 Holds up in part |
| [**smartstring (SmartString inline string)**](bodil-smartstring.md) | Archived inline-string String replacement; it saves allocations, but an independent benchmark drops it from access tests for being slow. | D | ❌ Doesn't hold up |
