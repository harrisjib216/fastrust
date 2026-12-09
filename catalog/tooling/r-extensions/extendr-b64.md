# b64 (base64 for R)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered R packages](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Vectorized base64 encoder/decoder for R on the Rust base64 crate; its README times file encoding at 2.8x and file decoding at 13x base64enc.

| | |
|---|---|
| **Beats** | base64enc, the usual CRAN base64 package (C code) |
| **Claimed result** | File encode median 340µs vs base64enc 938µs; file decode median 122.6µs vs base64enc 1.6ms (about 2.8x and 13x, derived from page data) |
| **Workload** | Base64-encoding one downloaded file with encode_file() vs base64enc::base64encode(), then decoding the encoded file with decode_file() vs base64enc::base64decode(file(...)) |
| **Metric** | median time per call (bench::mark) |
| **Toolchain** | b64 with the base64 crate 0.21.7 through extendr-api 0.8; R and base64enc versions not stated |
| **Last commit** | 2026-10-12 |
| **Platforms** | Any platform CRAN builds R packages for (needs a Rust toolchain to build from source) |
| **Install** | install.packages("b64") |
| **Links** | [repository](https://github.com/extendr/b64) · [documentation](https://extendr.github.io/b64/) · [benchmark](https://github.com/extendr/b64/blob/9a25114e89caebcb1addec0929a7c554de97137f/README.md) |

## Verdict

The README's 'far faster than the alternative' for files holds on its own bench::mark run: encode_file() took a median 340µs against base64enc's 938µs (about 2.8x) and decode_file() 122.6µs against 1.6ms (about 13x), with less memory allocated for encoding (derived from page data). It is one run on one file of unstated size with no hardware, and only the file functions are benchmarked; the vectorized encode()/decode() on character vectors have no published comparison.

**Why tier C:** First-party README output from bench::mark with the code inline; no machine, R or package versions, and only one input file.

## Use it when

- Encoding or decoding files to and from base64 in R, for example to embed images or attachments
- You need URL-safe or custom alphabets and padding control, which b64 exposes as engines

## Skip it when

- You base64 a few short strings: both packages finish in microseconds
- You cannot install a Rust toolchain and no binary is available for your platform

## How it is fast

encode_file() and decode_file() open the file in Rust and stream it through the base64 crate's EncoderStringWriter and DecoderReader behind a BufReader, so the data never passes through R connections or intermediate raw vectors. base64enc's decoder in the benchmark reads its input through an R file() connection.

## What it costs

- decode() always returns a blob-classed list of raw vectors rather than a character vector
- Building from source needs Cargo; base64enc is plain C

## Problems with the evidence

- One file, one run, no hardware or versions stated
- The README downloads a github.com '/blob/' address, which serves an HTML page rather than the raw tarball, so the benchmark input is that page (small, judging by the 218 KB allocated for the encoded output)
- No published comparison for the vectorized encode()/decode() on character vectors, the package's other main entry points

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> `b64` shines when encoding and decoding files. `encode_file()` and `decode_file()` both work by reading a file as a stream making it far faster than the alternative.
>
> — [github.com/extendr/b64/blob/9a25114e89caebcb1addec0929a7c554de97137…](https://github.com/extendr/b64/blob/9a25114e89caebcb1addec0929a7c554de97137f/README.md)

> fp <- "https://github.com/extendr/b64/blob/main/src/rust/vendor.tar.xz"
>
> — [github.com/extendr/b64/blob/9a25114e89caebcb1addec0929a7c554de97137…](https://github.com/extendr/b64/blob/9a25114e89caebcb1addec0929a7c554de97137f/README.md)

> #> 1 b64           334µs    340µs     2810.     218KB     0    #> 2 base64enc     905µs    938µs     1043.     729KB     4.22
>
> — [github.com/extendr/b64/blob/9a25114e89caebcb1addec0929a7c554de97137…](https://github.com/extendr/b64/blob/9a25114e89caebcb1addec0929a7c554de97137f/README.md)

> base64enc = base64enc::base64decode(file(tmp2))
>
> — [github.com/extendr/b64/blob/9a25114e89caebcb1addec0929a7c554de97137…](https://github.com/extendr/b64/blob/9a25114e89caebcb1addec0929a7c554de97137f/README.md)

> #> 1 b64        107.09µs  122.6µs     7414.     164KB     8.77 #> 2 base64enc    1.58ms    1.6ms      602.     172KB     3.70
>
> — [github.com/extendr/b64/blob/9a25114e89caebcb1addec0929a7c554de97137…](https://github.com/extendr/b64/blob/9a25114e89caebcb1addec0929a7c554de97137f/README.md)

> base64 = "0.21.7"
>
> — [github.com/extendr/b64/blob/9a25114e89caebcb1addec0929a7c554de97137…](https://github.com/extendr/b64/blob/9a25114e89caebcb1addec0929a7c554de97137f/src/rust/Cargo.toml)

> let mut encoder = EncoderStringWriter::new(eng);
>
> — [github.com/extendr/b64/blob/9a25114e89caebcb1addec0929a7c554de97137…](https://github.com/extendr/b64/blob/9a25114e89caebcb1addec0929a7c554de97137f/src/rust/src/lib.rs)

</details>
