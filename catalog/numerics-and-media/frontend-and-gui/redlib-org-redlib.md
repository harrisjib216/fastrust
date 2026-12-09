# Redlib (formerly Libreddit, private Reddit front end)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Web frontend frameworks and GUI toolkits](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust` · `AGPL-3.0-only` · 🟢 active

> A self-hosted, JavaScript-free Reddit front end in Rust (the continuation of Libreddit) whose speed table against reddit.com mixes a 2024 run with a stale 2022 Time to Interactive figure.

| | |
|---|---|
| **Beats** | reddit.com, Reddit's own web front end, scored by Google PageSpeed Insights |
| **Claimed result** | Google PageSpeed Insights, last tested January 12, 2024: Speed Index 0.6s vs Reddit 1.9s, Performance Score 100% vs 64%, Time to Interactive 2.8s vs 12.4s. Libreddit's run of Nov 11, 2022: 60 vs 83 requests, Speed Index 2.0s vs 10.4s, Time to Interactive 2.8s vs 12.4s |
| **Workload** | One Google PageSpeed Insights (Lighthouse lab) run of the front page of a public Redlib instance and one of www.reddit.com; form factor, network throttling and run count are not stated. |
| **Metric** | page-load latency (Lighthouse Speed Index, Time to Interactive, performance score) |
| **Measured** | 2024-01-12 |
| **Last commit** | 2026-10-21 |
| **Platforms** | Linux, macOS and Windows servers; container images for amd64, arm64 and armv7 |
| **Install** | docker pull quay.io/redlib/redlib:latest, or cargo install redlib |
| **Links** | [repository](https://github.com/redlib-org/redlib) · [benchmark](https://github.com/redlib-org/redlib/blob/ba116c1186f6b0f9d45f0ae50c827e13eb2f5ea2/README.md) |

## Verdict

The Speed table is one PageSpeed Insights run of a public instance against one of reddit.com, and its headline row cannot come from the stated January 2024 run: Time to Interactive, 2.8s vs 12.4s, is copied unchanged from Libreddit's November 2022 table, and Lighthouse 10, rolled out to PageSpeed Insights in 2023, dropped TTI from the score and hid it from the report. What remains (Speed Index 0.6s vs 1.9s) measures a JavaScript-free server-rendered page against Reddit's script-heavy site, not anything Rust does.

**Why tier D:** Directional: single first-party PageSpeed Insights runs whose report links re-run live, so the cited figures can't be inspected, against a third-party site that changes continuously.

## Use it when

- You want to read Reddit without its JavaScript, ads and tracking, through an instance you run or trust

## Skip it when

- You want evidence that Rust makes it faster: the comparison is page weight against reddit.com, from single unpublished runs
- You need it to keep working unattended: Reddit's 2023 API changes stopped Libreddit, and Redlib relies on workarounds Reddit can break again

## How it is fast

Pages are rendered on the server (hyper and Askama templates) as plain HTML and CSS with no client-side JavaScript, ads or trackers, and media is proxied through the instance, so the browser has far less to download and execute than with Reddit's own front end; that is what PageSpeed scores, and it would hold for a server-rendered front end in any language.

## What it costs

- All requests and media go through the instance, which costs the instance bandwidth and can be rate-limited by Reddit
- No JavaScript means no client-side interactivity beyond what HTML forms and links provide

## Problems with the evidence

- The Time to Interactive row (2.8s vs 12.4s) is identical to Libreddit's table 'Lasted tested Nov 11, 2022', and PageSpeed Insights dropped TTI with Lighthouse 10 in 2023, so it can't be from the January 2024 run
- Single runs; the linked PageSpeed reports re-run on each visit, so the published numbers can't be checked
- Each measurement depends on the instance's server and location; the Redlib figures are for one public instance's front page
- Libreddit, the project in the original list, stopped working when Reddit's API changes took effect on July 12th, 2023 and rebranded to Redlib

## Evidence

<details>
<summary>10 quotes from the sources, checked 2026-12-08</summary>

> Last tested on January 12, 2024.
>
> — [github.com/redlib-org/redlib/blob/ba116c1186f6b0f9d45f0ae50c827e13e…](https://github.com/redlib-org/redlib/blob/ba116c1186f6b0f9d45f0ae50c827e13eb2f5ea2/README.md)

> | Performance metric  | Redlib   | Reddit    | |---------------------|----------|-----------| | Speed Index         | 0.6s     | 1.9s      | | Performance Score   | 100%     | 64%       | | Time to Interactive | **2.8s** | **12.4s** |
>
> — [github.com/redlib-org/redlib/blob/ba116c1186f6b0f9d45f0ae50c827e13e…](https://github.com/redlib-org/redlib/blob/ba116c1186f6b0f9d45f0ae50c827e13eb2f5ea2/README.md)

> - ☁️ Light: no JavaScript, no ads, no tracking, no bloat
>
> — [github.com/redlib-org/redlib/blob/ba116c1186f6b0f9d45f0ae50c827e13e…](https://github.com/redlib-org/redlib/blob/ba116c1186f6b0f9d45f0ae50c827e13eb2f5ea2/README.md)

> Lasted tested Nov 11, 2022.
>
> — [github.com/libreddit/libreddit/blob/9b7ee5034ed0ea80fa29a63677f4b35…](https://github.com/libreddit/libreddit/blob/9b7ee5034ed0ea80fa29a63677f4b3507fe5d59f/README.md)

> | Requests               | 60          | 83        | | Speed Index            | 2.0s        | 10.4s     | | Time to Interactive    | **2.8s**    | **12.4s** |
>
> — [github.com/libreddit/libreddit/blob/9b7ee5034ed0ea80fa29a63677f4b35…](https://github.com/libreddit/libreddit/blob/9b7ee5034ed0ea80fa29a63677f4b3507fe5d59f/README.md)

> Rebranded to [Redlib](https://github.com/redlib-org/redlib), where Reddit API workarounds were implemented and development is ongoing.
>
> — [github.com/libreddit/libreddit/blob/9b7ee5034ed0ea80fa29a63677f4b35…](https://github.com/libreddit/libreddit/blob/9b7ee5034ed0ea80fa29a63677f4b3507fe5d59f/README.md)

> As of July 12th, 2023, Libreddit is currently not operational as Reddit's API changes
>
> — [github.com/libreddit/libreddit/blob/9b7ee5034ed0ea80fa29a63677f4b35…](https://github.com/libreddit/libreddit/blob/9b7ee5034ed0ea80fa29a63677f4b3507fe5d59f/README.md)

> The venerable Time To Interactive (TTI) metric is being removed in Lighthouse 10
>
> — [developer.chrome.com/blog/lighthouse-10-0](https://developer.chrome.com/blog/lighthouse-10-0)

> just with score weight 0 and hidden in the HTML report
>
> — [developer.chrome.com/blog/lighthouse-10-0](https://developer.chrome.com/blog/lighthouse-10-0)

> It will land in Chrome stable in Chrome 112 and in PageSpeed Insights in the coming weeks.
>
> — [developer.chrome.com/blog/lighthouse-10-0](https://developer.chrome.com/blog/lighthouse-10-0)

</details>
