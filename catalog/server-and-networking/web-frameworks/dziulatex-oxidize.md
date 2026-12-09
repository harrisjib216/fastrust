# Oxidize (Rust routes inside a Symfony app)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Web frameworks](README.md)</sub>

**Tier A** (reproducible public benchmark) · ✅ Holds up · Open source · `Rust (PHP extension and an axum front server) with a Symfony bundle` · `MIT OR Apache-2.0` · 🟢 active

> An experimental bridge for moving Symfony routes to Rust, inside the PHP request or in an axum server in front of php-fpm: 6-21x on CPU- and memory-heavy endpoints, nothing on trivial ones.

| | |
|---|---|
| **Beats** | The same Symfony 7.4 endpoints in PHP on nginx + php-fpm with opcache (APP_ENV=prod); PhpSpreadsheet and fgetcsv for the file jobs |
| **Claimed result** | Mode A (Rust route inside Symfony): stats over 200k rows 460 vs 72 req/s (6.4x, p50 9.54 vs 104.9 ms); hello JSON 1306 vs 1241 req/s (no gain). Files: CSV report, 1M rows 0.25-0.26 s vs 2.18-2.23 s (~8.5x); XLSX export, 100k rows 0.37-0.38 s vs 7.87-8.06 s and 351 MB (~21x). Mode B: native Rust route 27456 req/s vs 1340 req/s for PHP hello through nginx + php-fpm (p50 0.26 vs 5.7 ms) |
| **Workload** | Twin PHP and Rust implementations of the same Symfony endpoints producing identical output: a hello JSON route, statistics over 200k rows, a CSV report over a 1M-row upload, an XLSX export of 100k rows, and the same hello served natively by the Rust front server; driven by wrk with 8 connections, 3 interleaved 10 s rounds, median reported. |
| **Metric** | requests per second, latency, job time and PHP peak memory |
| **Hardware** | AMD Ryzen 9 7950X3D under WSL2 (28 logical CPUs in the VM), Docker Desktop; app pinned to 4 CPUs, wrk on separate CPUs |
| **OS** | Linux under WSL2 (Windows host) |
| **Toolchain** | PHP 8.4 with opcache; Rust release build via the project's image; rustc not stated |
| **Measured** | 2026-12-05 |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux and macOS; PHP 8.2-8.4 under php-fpm, FrankenPHP or Swoole |
| **Install** | The Symfony bundle via Composer plus the Rust extension built from the repository (Docker images provided); see docs/oxidize/getting-started.md |
| **Links** | [repository](https://github.com/dziulatex/oxidize) · [benchmark](https://github.com/dziulatex/oxidize/blob/2309a1bea920b9f31528c20b17de6b042f572a34/docs/oxidize/benchmarks.md) |

## Verdict

Where a request does real CPU or memory work the Rust handler wins by large factors in the authors' re-measurement (stats over 200k rows 460 vs 72 req/s, a 100k-row XLSX export 0.37 s vs about 8 s and 351 MB, a 1M-row CSV report about 8.5x), and a native route outside Symfony serves ~20x a Symfony request; the project itself shows trivial or database-bound routes inside Symfony gain nothing (1306 vs 1241 req/s).

**Why tier A:** First-party, but every table names its script in the repository, the machine, CPU pinning, wrk settings, rounds, load average and commit, and the losing and noisy cases are published; rustc is not stated.

## Use it when

- A Symfony app with a few CPU- or memory-heavy endpoints (reports, exports, large uploads)
- You want to migrate route by route and fall back to PHP for everything else

## Skip it when

- Endpoints that mostly wait on the database or are trivial: inside Symfony they measured the same as PHP
- You cannot run a PHP extension or a Rust front server in production

## How it is fast

Hot handlers run as compiled Rust with rust_xlsxwriter and streaming file readers instead of PHP arrays; the rule is to pass file paths or raw bytes rather than data across the boundary (about 0.3 ms per 1000 rows to convert), and in mode B an axum server answers native routes without touching php-fpm at all.

## What it costs

- Two languages and a build step in one app
- Mode B puts a new server in front of php-fpm (about 5% cost on proxied PHP requests)

## Problems with the evidence

- Measured on a shared WSL2 desktop with Docker; the authors ask readers to compare ratios, not absolute numbers, and the case-study runs saw heavy background load
- Rust memory is not counted by PHP's memory_get_peak_usage(), so the 351 MB figure has no Rust counterpart
- Version 0.1, marked experimental by its authors

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-08</summary>

> **Machine:** WSL2 on an AMD Ryzen 9 7950X3D (28 logical CPUs in the VM), > Docker Desktop.
>
> — [github.com/dziulatex/oxidize/blob/2309a1bea920b9f31528c20b17de6b042…](https://github.com/dziulatex/oxidize/blob/2309a1bea920b9f31528c20b17de6b042f572a34/docs/oxidize/benchmarks.md)

> 0.1.0 release, on 2026-12-04/05, at commit `ea1ff29`
>
> — [github.com/dziulatex/oxidize/blob/2309a1bea920b9f31528c20b17de6b042…](https://github.com/dziulatex/oxidize/blob/2309a1bea920b9f31528c20b17de6b042f572a34/docs/oxidize/benchmarks.md)

> | PHP hello JSON | 1241 (1173–1255) | 3.43 | 54 | 1378 req/s, 3.91 ms | | Rust hello JSON | 1306 (1274–1309) | 3.28 | 54 | 1418 req/s, 3.64 ms | | PHP stats over 200k rows | 72 (72–72) | 104.9 | 169 | 68 req/s, 107.9 ms | | Rust stats over 200k rows | 460 (454–465) | 9.54 | 62 | 351 req/s, 13.9 ms |
>
> — [github.com/dziulatex/oxidize/blob/2309a1bea920b9f31528c20b17de6b042…](https://github.com/dziulatex/oxidize/blob/2309a1bea920b9f31528c20b17de6b042f572a34/docs/oxidize/benchmarks.md)

> Rust helps when a request does real CPU work: 6.4x the throughput and 11x lower median latency here
>
> — [github.com/dziulatex/oxidize/blob/2309a1bea920b9f31528c20b17de6b042…](https://github.com/dziulatex/oxidize/blob/2309a1bea920b9f31528c20b17de6b042f572a34/docs/oxidize/benchmarks.md)

> | CSV report, 1M rows / 46 MB upload | 2.18–2.23 s (fgetcsv) | 0.25–0.26 s (PHP controller passes the upload's path) | ~8.5x |
>
> — [github.com/dziulatex/oxidize/blob/2309a1bea920b9f31528c20b17de6b042…](https://github.com/dziulatex/oxidize/blob/2309a1bea920b9f31528c20b17de6b042f572a34/docs/oxidize/benchmarks.md)

> | XLSX export, 100k rows | 7.87–8.06 s, **351 MB** (PhpSpreadsheet) | 0.37–0.38 s (rust_xlsxwriter) | ~21x |
>
> — [github.com/dziulatex/oxidize/blob/2309a1bea920b9f31528c20b17de6b042…](https://github.com/dziulatex/oxidize/blob/2309a1bea920b9f31528c20b17de6b042f572a34/docs/oxidize/benchmarks.md)

> | PHP hello, nginx + php-fpm (mode A) | 1340 (1337–1374) | 5.7 ms | 12.9 ms |
>
> — [github.com/dziulatex/oxidize/blob/2309a1bea920b9f31528c20b17de6b042…](https://github.com/dziulatex/oxidize/blob/2309a1bea920b9f31528c20b17de6b042f572a34/docs/oxidize/benchmarks.md)

> | Rust hello, native route in mode B | 27456 (27283–28635) | 0.26 ms | 0.96 ms |
>
> — [github.com/dziulatex/oxidize/blob/2309a1bea920b9f31528c20b17de6b042…](https://github.com/dziulatex/oxidize/blob/2309a1bea920b9f31528c20b17de6b042f572a34/docs/oxidize/benchmarks.md)

> A native route that needs no PHP serves ~20x the requests of the same hello through Symfony.
>
> — [github.com/dziulatex/oxidize/blob/2309a1bea920b9f31528c20b17de6b042…](https://github.com/dziulatex/oxidize/blob/2309a1bea920b9f31528c20b17de6b042f572a34/docs/oxidize/benchmarks.md)

> converting a large array between PHP and Rust would cost ~0.3 ms per 1000 rows.
>
> — [github.com/dziulatex/oxidize/blob/2309a1bea920b9f31528c20b17de6b042…](https://github.com/dziulatex/oxidize/blob/2309a1bea920b9f31528c20b17de6b042f572a34/docs/oxidize/benchmarks.md)

> PHP peak memory is `memory_get_peak_usage()`; Rust memory is not counted by PHP.
>
> — [github.com/dziulatex/oxidize/blob/2309a1bea920b9f31528c20b17de6b042…](https://github.com/dziulatex/oxidize/blob/2309a1bea920b9f31528c20b17de6b042f572a34/docs/oxidize/benchmarks.md)

> And where it doesn't: a request that mostly waits for the database gains little, and a trivial endpoint inside Symfony (mode A) costs about the same as PHP.
>
> — [github.com/dziulatex/oxidize/blob/2309a1bea920b9f31528c20b17de6b042…](https://github.com/dziulatex/oxidize/blob/2309a1bea920b9f31528c20b17de6b042f572a34/README.md)

</details>
