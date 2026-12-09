# kirby (RubyGems.org log parser)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md) › [Dataframes and query engines](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `MIT` · 🟡 stale

> RubyGems.org's Rust log parser; 25.7x faster per CPU than the author's single-threaded Ruby script on the same laptop, while the 230x and 673x headlines compare against a PySpark job on AWS Glue.

| | |
|---|---|
| **Beats** | The author's PySpark job on AWS Glue (the headline 230x and 673x) and his single-threaded Ruby script on the same laptop (25.7x) |
| **Claimed result** | 2018 post: ~525 records/second/cpu in Python on AWS Glue vs 50,534 in Rust with nom and 121,153 in Rust with regex; it’s 100x faster with 8 cores, and 230x faster on one core. Follow-up post, after removing Cargo from the timing: ~525 (Python on Spark in Glue) vs 13,760 (Ruby) vs 353,374 records/second/cpu (Rust), a total of 673x faster than the AWS Glue script, and still 25.7x faster than a single-threaded Ruby script. The README lists ~14,000 records/second/cpu in Ruby and ~353,000 in Rust on a 2018 Intel MacBook Pro, rising to ~1,240,000 in Rust on a 2024 Ryzen 9 9950X with PGO. |
| **Workload** | Parsing one Fastly request log (an 80 MB gzipped file of 915,427 JSON events, 1.02 GB uncompressed), extracting Bundler, RubyGems and Ruby versions from the user agent with regexes, and counting them |
| **Metric** | throughput (records per second per CPU) |
| **Hardware** | 2018 Intel MacBook Pro (8 cores) for Rust and Ruby; AWS Glue Spark workers for Python |
| **OS** | macOS for the laptop runs (not stated explicitly) |
| **Toolchain** | Rust release build with lto = true (rustc version not stated); 2018 timings included cargo run overhead |
| **Measured** | 2019-01 |
| **Last commit** | 2025-04-08 |
| **Platforms** | Any Rust target; deployed as an AWS Lambda function |
| **Install** | Build from the repository (not published on crates.io) |
| **Links** | [repository](https://github.com/rubytogether/kirby) · [benchmark](https://andre.arko.net/2019/01/11/parsing-logs-faster-with-rust-continued/) |

## Verdict

The headline compares kirby on a MacBook with a PySpark script on AWS Glue workers that the author himself calls very bad and that readers called an unfair base case; per-CPU throughput across different machines and programs inflates it to 230x (2018) and 673x (2019). The fair comparison, the same counting done by a single-threaded Ruby script on the same 2018 MacBook Pro, is 25.7x (13,760 vs 353,374 records/second/cpu), still a large win.

**Why tier C:** First-party blog posts and README; kirby, the Glue script and a hyperfine bench script are public, but the Ruby baseline script, the sample log file, the Rust toolchain and the laptop specification beyond '2018 Intel MacBook Pro' are not given.

## Use it when

- As a pattern for replacing a scripting-language or Spark batch job that parses and counts large JSON log files with a small compiled program, for example on AWS Lambda

## Skip it when

- You need general log analytics or ad-hoc queries; kirby only computes RubyGems.org's fixed version counters

## How it is fast

It streams gzipped JSON lines through serde into borrowed (Cow) structs without per-field allocation, matches user agents with precompiled regexes from the regex crate (with reduced backtracking), and processes multiple log files in parallel with rayon.

## What it costs

- Single-purpose: the regexes and counters are specific to RubyGems.org user agents
- Recompilation needed for any change to what is counted

## Problems with the evidence

- The 230x and 673x figures compare per-CPU throughput on a laptop with a PySpark job on Glue workers; the author concedes Python or Ruby alone would be much faster than 525 records/second/cpu
- The 2018 Rust timings were taken with time cargo run --release, which includes Cargo's overhead; the 2019 post corrects this
- In 2018 the Python and Rust versions collected more data than the Ruby prototype, so early comparisons are not like for like
- The Ruby baseline script and the sample log are not published, and only one log file was measured

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> ~525 records/second/cpu in Python on AWS Glue  50,534 records/second/cpu in Rust with nom 121,153 records/second/cpu in Rust with regex
>
> — [andre.arko.net/2018/10/25/parsing-logs-230x-faster-with-rust/](https://andre.arko.net/2018/10/25/parsing-logs-230x-faster-with-rust/)

> It’s not a super fair comparison since the code is running on different machines, but it’s 100x faster with 8 cores, and 230x faster on one core.
>
> — [andre.arko.net/2018/10/25/parsing-logs-230x-faster-with-rust/](https://andre.arko.net/2018/10/25/parsing-logs-230x-faster-with-rust/)

> While 3 realtime hours is pretty great, my script must have been very bad, because it was using 300 cpu-hours per day of logs, an average of 36 minutes per log file.
>
> — [andre.arko.net/2018/10/25/parsing-logs-230x-faster-with-rust/](https://andre.arko.net/2018/10/25/parsing-logs-230x-faster-with-rust/)

> (Though that comparison isn’t very fair because the Python and Rust versions collect more data.)
>
> — [andre.arko.net/2018/10/25/parsing-logs-230x-faster-with-rust/](https://andre.arko.net/2018/10/25/parsing-logs-230x-faster-with-rust/)

> Python or Ruby by itself can manage much more than 525 records/second/cpu.
>
> — [andre.arko.net/2019/01/11/parsing-logs-faster-with-rust-continued/](https://andre.arko.net/2019/01/11/parsing-logs-faster-with-rust-continued/)

> Running time cargo run --release always invokes the Cargo compilation cycle, which takes a lot of time.
>
> — [andre.arko.net/2019/01/11/parsing-logs-faster-with-rust-continued/](https://andre.arko.net/2019/01/11/parsing-logs-faster-with-rust-continued/)

> ~525 records/second/cpu in Python on Apache Spark in AWS Glue  13,760 records/second/cpu in Ruby 353,374 records/second/cpu in Rust
>
> — [andre.arko.net/2019/01/11/parsing-logs-faster-with-rust-continued/](https://andre.arko.net/2019/01/11/parsing-logs-faster-with-rust-continued/)

> That’s a total of 673x faster than the AWS Glue script, and still 25.7x faster than a single-threaded Ruby script.
>
> — [andre.arko.net/2019/01/11/parsing-logs-faster-with-rust-continued/](https://andre.arko.net/2019/01/11/parsing-logs-faster-with-rust-continued/)

> For an 80MB gzipped log file containing 915,427 JSON event objects (which is 1.02GB uncompressed):
>
> — [github.com/rubytogether/kirby/blob/f24d5b2a0efcaf82a47316ef865dcdf7…](https://github.com/rubytogether/kirby/blob/f24d5b2a0efcaf82a47316ef865dcdf72276060c/README.md)

> ~14,000 records/second/cpu in Ruby on a 2018 Intel MacBook Pro       ~353,000 records/second/cpu in Rust on a 2018 Intel MacBook Pro
>
> — [github.com/rubytogether/kirby/blob/f24d5b2a0efcaf82a47316ef865dcdf7…](https://github.com/rubytogether/kirby/blob/f24d5b2a0efcaf82a47316ef865dcdf72276060c/README.md)

> ~1,240,000 records/second/cpu in Rust on a 2024 Ryzen 9 9950X with PGO
>
> — [github.com/rubytogether/kirby/blob/f24d5b2a0efcaf82a47316ef865dcdf7…](https://github.com/rubytogether/kirby/blob/f24d5b2a0efcaf82a47316ef865dcdf72276060c/README.md)

> lto = true
>
> — [github.com/rubytogether/kirby/blob/f24d5b2a0efcaf82a47316ef865dcdf7…](https://github.com/rubytogether/kirby/blob/f24d5b2a0efcaf82a47316ef865dcdf72276060c/Cargo.toml)

</details>
