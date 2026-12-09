# prognog ("80x faster Rust code?!")

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Rust-powered Python packages](README.md)</sub>

**Tier C** (first-party numbers) · ❌ Doesn't hold up · No open-source license · `Rust (gist) and Python (pandas)` · 🔴 abandoned

> Write-up that reported a Rust port 80x faster than Python, then found the Python slowdown was a pandas DataFrame misuse and the real gap was about 1.1x.

| | |
|---|---|
| **Beats** | The same price-projection step written in Python with pandas |
| **Claimed result** | Python 2 minutes and 3 seconds vs Rust 1.5 seconds before the fix; Python 1.7s after replacing the DataFrame with a list, about 1.13x slower than Rust (derived from page data) |
| **Workload** | Monte Carlo projection of 24,500 stock prices (49 days x 500 runs) from a CSV of tagged historical returns, writing results to CSV |
| **Metric** | Wall-clock time |
| **Measured** | 2020-06 |
| **Last commit** | 2020-06-20 |
| **Platforms** | Anywhere Rust and Python run |
| **Install** | Not packaged; the Rust code is in a linked gist |
| **Links** | [repository](https://github.com/choiway/prognog) · [benchmark](https://github.com/choiway/prognog/blob/3822d85da78ee8be9b7933181fc9c705f3fcc91a/README.md) |

## Verdict

The headline came from a pandas misuse: the Python version took 2 minutes 3 seconds against 1.5 seconds in Rust, but the author's own update found the bottleneck in how a DataFrame was updated row by row, and with a plain Python list the Python code ran in 1.7 seconds. What remains is about 1.1x, not 80x.

**Why tier C:** First-party timings from a single write-up with no hardware, and the Rust code is only in a gist; the correction is the author's own.

## Skip it when

- As evidence that a Rust rewrite is needed: profile the Python first, as the author's update shows

## How it is fast

The original Python appended to a pandas DataFrame inside the generation loop, which copies data on each update; the Rust port pushed to a Vec. Once the Python code used a list too, both were dominated by the same simple loop and CSV I/O.

## What it costs

- A second language and build for a 0.2 s gain after the Python fix

## Problems with the evidence

- No license; the Rust code lives in a gist
- Single run, no hardware stated

## Evidence

<details>
<summary>3 quotes from the sources, checked 2026-12-09</summary>

> In Python it took `2 minutes and 3 seconds` to generate prices while in Rust it took a mere `1.5 seconds`.
>
> — [github.com/choiway/prognog/blob/3822d85da78ee8be9b7933181fc9c705f3f…](https://github.com/choiway/prognog/blob/3822d85da78ee8be9b7933181fc9c705f3fcc91a/README.md)

> **Update 2020-06-20:** Figured out where the bottleneck was in the Python. It had to do with Pandas and how I was updating a data frame from which I would write to a csv. I refactored to using a Python list and got the time down to `1.7s` with just Python code. The Rust code is still faster but not by much.
>
> — [github.com/choiway/prognog/blob/3822d85da78ee8be9b7933181fc9c705f3f…](https://github.com/choiway/prognog/blob/3822d85da78ee8be9b7933181fc9c705f3fcc91a/README.md)

> For this analysis, we projected prices for 49 days 500 times resulting in 24,500 projected prices.
>
> — [github.com/choiway/prognog/blob/3822d85da78ee8be9b7933181fc9c705f3f…](https://github.com/choiway/prognog/blob/3822d85da78ee8be9b7933181fc9c705f3fcc91a/README.md)

</details>
