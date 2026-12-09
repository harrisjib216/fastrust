# pfetch-rs (pfetch rewrite in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> A Rust rewrite of the pfetch system-info script; 2.4 ms per run against 39.0 ms under bash and 30.1 ms under dash in the README's hyperfine table.

| | |
|---|---|
| **Beats** | pfetch, dylanaraps' POSIX sh system-information script, run under bash and under dash |
| **Claimed result** | hyperfine mean (min, max) in ms: pfetch under bash 39.0 ± 1.3 (35.1, 42.7); pfetch under dash 30.1 ± 1.1 (27.0, 34.7); pfetch-rs v3.0.1 2.4 ± 0.4 (1.7, 3.9). README headline: 'about 10x faster'. About 16x faster than the bash run and 12.5x faster than the dash run (derived from page data) |
| **Workload** | One complete pfetch run printing the default info block and logo, on a machine where pacman, flatpak and cargo are the only package managers counted; timed with hyperfine -w 4 -m 500 -N (4 warm-up runs, at least 500 measured runs, no intermediate shell). |
| **Metric** | time |
| **Hardware** | AMD Ryzen 5 7640U |
| **OS** | Linux (pacman-based distribution, from the package managers counted) |
| **Toolchain** | cargo build --release with the repository profile (lto = "fat", codegen-units = 1, panic = "abort", strip = true); rustc version not stated |
| **Measured** | 2026-09-27 |
| **Last commit** | 2026-10-28 |
| **Platforms** | Linux, Android, macOS, Windows, FreeBSD, NetBSD |
| **Install** | cargo install pfetch, or the pfetch-rs AUR and Nix packages |
| **Links** | [repository](https://github.com/gobidev/pfetch-rs) · [benchmark](https://github.com/gobidev/pfetch-rs/blob/de4872fbe147532efcbe640149ac3b062ae296d8/README.md) |

## Verdict

The README's September 2026 hyperfine run has pfetch-rs 3.0.1 at 2.4 ms mean against 39.0 ms for the shell original under bash and 30.1 ms under dash, about 16x and 12.5x (derived from page data), so the headline 'about 10x faster' is if anything conservative. The win is per-invocation startup on a command that runs in milliseconds either way, measured with only three package managers counted.

**Why tier A:** First-party, but the hyperfine flags (-w 4 -m 500 -N), the CPU, the version measured and the release profile (fat LTO, one codegen unit, panic=abort) are all in the repository, and the benchmark was refreshed for the current major version; the rustc version is not stated.

## Use it when

- pfetch runs in every new shell or terminal and its 30 to 40 ms is noticeable
- You want pfetch's output and environment-variable configuration without depending on a POSIX shell and coreutils being present

## Skip it when

- pfetch runs rarely; a 30 ms saving per run is imperceptible outside shell start-up
- You rely on package managers counted by spawning their CLI (zypper without rpm-devel, rpm, opkg), where the README itself warns the count can be slow

## How it is fast

The shell original gathers much of its output by running external commands (package-manager queries piped through wc, uname and similar), and every fork and exec costs time. pfetch-rs is one binary that reads the same information in-process through libmacchina, which counts packages by reading the package managers' databases directly, and only falls back to running a package manager's CLI where libmacchina can't read its database (rpm, opkg). SQLite is bundled statically so no shared library is loaded at startup.

## What it costs

- Configuration is through the same environment variables, but padding is configured differently from the original
- A compiled binary per platform instead of one portable shell script

## Problems with the evidence

- First-party numbers from a single laptop CPU; the shell baseline's speed depends on which package managers it has to shell out to, and only pacman, flatpak and cargo were counted
- The pfetch version used as the baseline is not stated
- Times are a few milliseconds, so fixed process start-up dominates; the 'about 10x' in the README text predates the refreshed table

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-09</summary>

> this does the exact same thing, but with an about _10x faster_ runtime.
>
> — [github.com/gobidev/pfetch-rs/blob/de4872fbe147532efcbe640149ac3b062…](https://github.com/gobidev/pfetch-rs/blob/de4872fbe147532efcbe640149ac3b062ae296d8/README.md)

> Benchmarks performed on an AMD Ryzen 5 7640U. Execution time is measured using [hyperfine](https://github.com/sharkdp/hyperfine) with `-w 4 -m 500 -N` flags.
>
> — [github.com/gobidev/pfetch-rs/blob/de4872fbe147532efcbe640149ac3b062…](https://github.com/gobidev/pfetch-rs/blob/de4872fbe147532efcbe640149ac3b062ae296d8/README.md)

> | POSIX `sh` (bash) | 39.0 ± 1.3 |   35.1   |   42.7   | | POSIX `sh` (dash) | 30.1 ± 1.1 |   27.0   |   34.7   | |   Rust (v3.0.1)   | 2.4 ± 0.4  |   1.7    |   3.9    |
>
> — [github.com/gobidev/pfetch-rs/blob/de4872fbe147532efcbe640149ac3b062…](https://github.com/gobidev/pfetch-rs/blob/de4872fbe147532efcbe640149ac3b062ae296d8/README.md)

> _Note: This is with `pacman`, `flatpak` and `cargo` being the only counted package managers.
>
> — [github.com/gobidev/pfetch-rs/blob/de4872fbe147532efcbe640149ac3b062…](https://github.com/gobidev/pfetch-rs/blob/de4872fbe147532efcbe640149ac3b062ae296d8/README.md)

> If the `zypper` package count takes too long, it can be disabled by setting the `PF_FAST_PKG_COUNT` environment variable to any value.
>
> — [github.com/gobidev/pfetch-rs/blob/de4872fbe147532efcbe640149ac3b062…](https://github.com/gobidev/pfetch-rs/blob/de4872fbe147532efcbe640149ac3b062ae296d8/README.md)

> - Refresh benchmarks
>
> — [github.com/gobidev/pfetch-rs/blob/de4872fbe147532efcbe640149ac3b062…](https://github.com/gobidev/pfetch-rs/blob/de4872fbe147532efcbe640149ac3b062ae296d8/CHANGELOG.md)

> [profile.release] strip = true lto = "fat" codegen-units = 1 panic = "abort"
>
> — [github.com/gobidev/pfetch-rs/blob/de4872fbe147532efcbe640149ac3b062…](https://github.com/gobidev/pfetch-rs/blob/de4872fbe147532efcbe640149ac3b062ae296d8/Cargo.toml)

> /// Fallbacks for package managers libmacchina cannot count on Linux
>
> — [github.com/gobidev/pfetch-rs/blob/de4872fbe147532efcbe640149ac3b062…](https://github.com/gobidev/pfetch-rs/blob/de4872fbe147532efcbe640149ac3b062ae296d8/src/lib.rs)

> Your existing config will probably still work, the main difference is how padding is configured.
>
> — [github.com/gobidev/pfetch-rs/blob/de4872fbe147532efcbe640149ac3b062…](https://github.com/gobidev/pfetch-rs/blob/de4872fbe147532efcbe640149ac3b062ae296d8/README.md)

> # static sqlite: avoids loading libsqlite3.so at startup
>
> — [github.com/gobidev/pfetch-rs/blob/de4872fbe147532efcbe640149ac3b062…](https://github.com/gobidev/pfetch-rs/blob/de4872fbe147532efcbe640149ac3b062ae296d8/Cargo.toml)

</details>
