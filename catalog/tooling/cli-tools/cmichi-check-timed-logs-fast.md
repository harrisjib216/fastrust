# check_timed_logs_fast (Nagios log check)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🔴 abandoned

> A Rust drop-in for the Perl check_timed_logs Nagios plugin; about 28-30x faster at scanning large logs in its 2018 README.

| | |
|---|---|
| **Beats** | check_timed_logs, the original Perl Nagios plugin (File::ReadBackwards + Time::Piece->strptime per line) |
| **Claimed result** | Original vs Rust rewrite: 1.2M log 0.878 sec vs 0.031 sec, 37M log 20.287 sec vs 0.676 sec (96.4 % and 96.6 % less time), 5.7G log >30 min vs 83.088 sec. About 28x and 30x on the two measured files (derived from page data) |
| **Workload** | Scanning a whole log file (1.2 MB, 37 MB, 5.7 GB) for a non-matching regex with a 9,999,999-minute window, ten runs under perf stat |
| **Metric** | time |
| **Hardware** | 'a high performance server' (single core used; model not stated) |
| **Measured** | 2018-09 |
| **Last commit** | 2019-01-28 |
| **Platforms** | Unix-like systems where Nagios/Icinga run (memory-maps the log) |
| **Install** | cargo install check_timed_logs_fast |
| **Links** | [repository](https://github.com/cmichi/check_timed_logs_fast) · [documentation](https://docs.rs/check_timed_logs_fast) · [benchmark](https://github.com/cmichi/check_timed_logs_fast/blob/6b278910ba22830b906ba98ab0793486040e8751/README.md) |

## Verdict

Both versions read the log backwards, split each line, parse the timestamp and run the regex, and the benchmark uses an interval large enough that the whole file is scanned, so the 0.878 s vs 0.031 s and 20.287 s vs 0.676 s timings compare like work. Roughly 28-30x holds for its era, but the tool has not been touched since January 2019 and depends on the unmaintained memmap 0.5 and fancy-regex 0.1.

**Why tier C:** First-party perf stat averages with the command line given and both implementations in the repository, but the machine is only 'a high performance server' and no toolchain is stated.

## Use it when

- Nagios or Icinga checks on multi-GB logs time out with the Perl plugin and you need the same command-line interface

## Skip it when

- You need a maintained dependency tree: memmap 0.5 and fancy-regex 0.1 are years out of date
- Your logs are small enough that the Perl plugin answers within the check timeout

## How it is fast

Memory-maps the file and walks it backwards byte by byte to find lines, parses the date with chrono and stops at the first line older than the window, avoiding Perl's per-line string building, regex-based trimming and Time::Piece object creation.

## What it costs

- Memory-mapping the file: a log truncated while being read can fault the process
- Single-threaded

## Problems with the evidence

- Numbers are from September 2018 on an unnamed server
- The 5.7G Perl run was stopped after 30 minutes, so no ratio can be given for it
- The README says fancy-regex (needed for look-around compatibility) is itself a slowdown versus the regex crate
- Unmaintained since January 2019; memmap is flagged unmaintained by RustSec (RUSTSEC-2020-0077)

## Evidence

<details>
<summary>6 quotes from the sources, checked 2026-12-09</summary>

> | Original          | 0.878 sec | 20.287 sec | >30 min    |
>
> — [github.com/cmichi/check_timed_logs_fast/blob/6b278910ba22830b906ba9…](https://github.com/cmichi/check_timed_logs_fast/blob/6b278910ba22830b906ba98ab0793486040e8751/README.md)

> | Rust Rewrite      | 0.031 sec | 0.676 sec  | 83.088 sec |
>
> — [github.com/cmichi/check_timed_logs_fast/blob/6b278910ba22830b906ba9…](https://github.com/cmichi/check_timed_logs_fast/blob/6b278910ba22830b906ba98ab0793486040e8751/README.md)

> | Improvement       | 96.4 %    | 96.6 %     |            |
>
> — [github.com/cmichi/check_timed_logs_fast/blob/6b278910ba22830b906ba9…](https://github.com/cmichi/check_timed_logs_fast/blob/6b278910ba22830b906ba98ab0793486040e8751/README.md)

> -d ./check_timed_logs_fast -pattern '.*nonExistentPattern.*' -i 9999999 -c 1 -logfile ./log
>
> — [github.com/cmichi/check_timed_logs_fast/blob/6b278910ba22830b906ba9…](https://github.com/cmichi/check_timed_logs_fast/blob/6b278910ba22830b906ba98ab0793486040e8751/README.md)

> $LOGS = File::ReadBackwards->new($File::Find::name) or
>
> — [github.com/cmichi/check_timed_logs_fast/blob/6b278910ba22830b906ba9…](https://github.com/cmichi/check_timed_logs_fast/blob/6b278910ba22830b906ba98ab0793486040e8751/check_timed_logs_original.pl)

> | Log File Size     | 1.2M      | 37M        | 5.7G       |
>
> — [github.com/cmichi/check_timed_logs_fast/blob/6b278910ba22830b906ba9…](https://github.com/cmichi/check_timed_logs_fast/blob/6b278910ba22830b906ba98ab0793486040e8751/README.md)

</details>
