# osc (OpenStack CLI in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `Apache-2.0` · 🟢 active

> A Rust OpenStack command-line client whose list commands return 2-20x sooner than python-openstackclient, mostly by skipping Python startup.

| | |
|---|---|
| **Beats** | python-openstackclient |
| **Claimed result** | catalog list 1.54s vs 68ms; server list (10 entries) 4.0s vs 709ms; object list (10000 files) 3.8s vs 1.7s |
| **Workload** | Common list commands against a public OpenStack cloud with token caching |
| **Metric** | Wall time per command (hyperfine) |
| **Hardware** | Intel i5-5250 (2 cores) |
| **Toolchain** | hyperfine |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux, macOS, Windows (release installers) |
| **Install** | cargo install openstack_cli (or the release installer script) |
| **Links** | [repository](https://github.com/gtema/openstack) · [documentation](https://docs.rs/openstack_cli) · [benchmark](https://github.com/gtema/openstack/blob/73cb960d79d3cdcdd368a6a03d6cfed0fe237262/README.md) |

## Verdict

hyperfine timings against a public cloud give 68ms vs 1.54s for catalog list and 709ms vs 4.0s for a 10-entry server list; most of the gap is Python interpreter and plugin startup, so it shrinks as API latency grows (object list of 10,000 files: 1.7s vs 3.8s), which the README itself notes.

**Why tier C:** First-party hyperfine table with the client CPU named; no run counts, versions or variance, and results depend on a public cloud.

## Use it when

- You script many short OpenStack CLI calls

## Skip it when

- Long-running API calls dominate: the gap narrows to about 2x
- You need a command only python-openstackclient implements

## How it is fast

A single compiled binary with generated API bindings starts in milliseconds, where python-openstackclient imports many plugins on every invocation.

## What it costs

- Different command syntax and output formats in places

## Problems with the evidence

- Results depend on API latency of one public cloud
- No repeat counts or variance shown

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> between `python-openstackclient` (isolated virtual environment) and `osc` on the Intel i5-5250 (2 cores) on a reference public cloud (not local devstack)
>
> — [github.com/gtema/openstack/blob/73cb960d79d3cdcdd368a6a03d6cfed0fe2…](https://github.com/gtema/openstack/blob/73cb960d79d3cdcdd368a6a03d6cfed0fe237262/README.md)

> | `catalog list` | 1.54s | 68ms |
>
> — [github.com/gtema/openstack/blob/73cb960d79d3cdcdd368a6a03d6cfed0fe2…](https://github.com/gtema/openstack/blob/73cb960d79d3cdcdd368a6a03d6cfed0fe237262/README.md)

> | `server list` (10 entries) | 4.0s | 709ms |
>
> — [github.com/gtema/openstack/blob/73cb960d79d3cdcdd368a6a03d6cfed0fe2…](https://github.com/gtema/openstack/blob/73cb960d79d3cdcdd368a6a03d6cfed0fe237262/README.md)

> | `object list` (10000 files) | 3.8s | 1.7s |
>
> — [github.com/gtema/openstack/blob/73cb960d79d3cdcdd368a6a03d6cfed0fe2…](https://github.com/gtema/openstack/blob/73cb960d79d3cdcdd368a6a03d6cfed0fe237262/README.md)

> High amount of long API requests causes smaller performance difference.
>
> — [github.com/gtema/openstack/blob/73cb960d79d3cdcdd368a6a03d6cfed0fe2…](https://github.com/gtema/openstack/blob/73cb960d79d3cdcdd368a6a03d6cfed0fe237262/README.md)

</details>
