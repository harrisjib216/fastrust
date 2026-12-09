# ruget (parallel-range downloader)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · Open source · `Rust` · `MIT` · 🔴 abandoned

> wget-like downloader that fetches byte ranges in parallel; its single internet timing against single-connection wget says little about the tool.

| | |
|---|---|
| **Beats** | GNU wget, one plain download of the same file |
| **Claimed result** | time on a 100MB.zip download: ruget 2.00s user 3.38s system 33% cpu 15.858 total; wget 0.34s user 1.84s system 8% cpu 26.428 total. About 1.7x less wall time (derived from page data) |
| **Workload** | Download http://ipv4.download.thinkbroadband.com/100MB.zip once with each tool |
| **Metric** | Wall-clock time and CPU time from the shell's time |
| **Last commit** | 2023-05-12 |
| **Platforms** | Linux, macOS (Homebrew tap), anywhere reqwest builds |
| **Install** | cargo install ruget |
| **Links** | [repository](https://github.com/ksk001100/ruget) · [documentation](https://docs.rs/crate/ruget/latest) · [benchmark](https://github.com/ksk001100/ruget/blob/b7cb21167b1e5eae73a96e3014d476affa13af0c/README.md) |

## Verdict

The README's only evidence is one `time` run each of a 100 MB download from a public test server: ruget 15.858 s total against wget's 26.428 s, about 1.7x (derived from page data). A single run over the internet cannot separate tool speed from network variance, and the two tools do different things: ruget splits the file into 300,000-byte Range requests fetched on one thread per CPU and stitches temporary files together, while wget uses one connection. The fair comparison is another multi-connection downloader such as aria2c or axel, which the README does not run. ruget also used more CPU (2.00s user plus 3.38s system against 0.34s plus 1.84s).

**Why tier C:** First-party shell transcript of one run per tool; no hardware, network, versions or repetitions.

## Use it when

- Downloading one large file from a server that throttles per connection and accepts Range requests

## Skip it when

- You need wget's features (recursion, retries, resume, cookies)
- You want a maintained multi-connection downloader; aria2c and axel do the same splitting

## How it is fast

When the server accepts ranges, ruget splits the content length into chunks of about 300 KB, downloads them on a rayon pool with one thread per CPU using blocking reqwest, writes each to a temporary file and concatenates them at the end. Several TCP connections can use more of a link than one.

## What it costs

- Opens many connections to the server
- Writes temporary chunk files before assembling the output

## Problems with the evidence

- One run per tool over the public internet
- Parallel ranged connections against a single connection; no multi-connection baseline
- More CPU time than wget for the same download

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> ruget http://ipv4.download.thinkbroadband.com/100MB.zip  2.00s user 3.38s system 33% cpu 15.858 total
>
> — [github.com/ksk001100/ruget/blob/b7cb21167b1e5eae73a96e3014d476affa1…](https://github.com/ksk001100/ruget/blob/b7cb21167b1e5eae73a96e3014d476affa13af0c/README.md)

> wget http://ipv4.download.thinkbroadband.com/100MB.zip  0.34s user 1.84s system 8% cpu 26.428 total
>
> — [github.com/ksk001100/ruget/blob/b7cb21167b1e5eae73a96e3014d476affa1…](https://github.com/ksk001100/ruget/blob/b7cb21167b1e5eae73a96e3014d476affa13af0c/README.md)

> ## Ruget vs Wget
>
> — [github.com/ksk001100/ruget/blob/b7cb21167b1e5eae73a96e3014d476affa1…](https://github.com/ksk001100/ruget/blob/b7cb21167b1e5eae73a96e3014d476affa13af0c/README.md)

> const TMP_SIZE: usize = 300000;
>
> — [github.com/ksk001100/ruget/blob/b7cb21167b1e5eae73a96e3014d476affa1…](https://github.com/ksk001100/ruget/blob/b7cb21167b1e5eae73a96e3014d476affa13af0c/src/lib/downloader/parallel.rs)

> let range = format!("bytes={}-{}", s, e);
>
> — [github.com/ksk001100/ruget/blob/b7cb21167b1e5eae73a96e3014d476affa1…](https://github.com/ksk001100/ruget/blob/b7cb21167b1e5eae73a96e3014d476affa13af0c/src/lib/downloader/parallel.rs)

> .num_threads(num_cpus::get())
>
> — [github.com/ksk001100/ruget/blob/b7cb21167b1e5eae73a96e3014d476affa1…](https://github.com/ksk001100/ruget/blob/b7cb21167b1e5eae73a96e3014d476affa13af0c/src/main.rs)

</details>
