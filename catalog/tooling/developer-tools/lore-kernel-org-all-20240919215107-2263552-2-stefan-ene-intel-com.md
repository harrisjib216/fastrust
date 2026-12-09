# perf script --new_script (C and Rust event-processing plugins, RFC)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Developer tools (coverage, spell checking, Cargo subcommands)](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `C (perf core changes) with C and Rust plugin templates` · `GPL-2.0` · 🔴 abandoned

> An unmerged perf RFC adding compiled C and Rust event-processing plugins, claimed 2x to 5x faster than perf's Python and Perl scripts with no data shown.

| | |
|---|---|
| **Beats** | perf script's built-in Python and Perl scripting (perf script -s), as of kernel 6.11 |
| **Claimed result** | "between 2x to 5x speed improvement" for C and Rust event processing over perf script's Python and Perl scripting; "anywhere between 2 to 5 times faster", "with Rust being the fastest all across". No timings published |
| **Workload** | Not stated. The RFC adds a perf script --new_script option that loads a compiled .so built from a C or Rust template (tools/perf/new_script_templates) for custom event processing, compared with equivalent Python and Perl scripts. |
| **Metric** | time |
| **OS** | Linux 6.11-era perf |
| **Measured** | 2024-09 |
| **Last commit** | 2024-09-19 |
| **Platforms** | Linux perf |
| **Install** | Not available: the RFC v1 series was never merged; apply the three patches to a 6.11-era tools/perf by hand |
| **Links** | [documentation](https://lwn.net/Articles/991040/) · [benchmark](https://lwn.net/Articles/991040/) |

## Verdict

The RFC says compiled C and Rust plugins process perf events "between 2x to 5x" faster than the Python and Perl scripting, with Rust fastest, but publishes no workload, event counts, timings or hardware. Replacing an embedded interpreter with native code makes a speedup plausible, but the series was never merged, so there is nothing to install, and mainline perf's existing --dlfilter shared-object hook already runs native event code.

**Why tier D:** First-party RFC cover letter (an Intel internship project) mirrored by LWN; a bare range with no benchmark, data, or hardware.

## Use it when

- As a pointer: if perf script -s Python processing is your bottleneck, native code through mainline perf's --dlfilter is the supported way to get the same effect

## Skip it when

- Any real use: the option does not exist in mainline perf
- One-off analysis where writing Python is faster than compiling a plugin

## How it is fast

Event-processing code is compiled ahead of time into a shared object that perf calls directly through function pointers, the same dynamic-library approach as --dlfilter, instead of handing every sample to perf's embedded Python or Perl interpreter and building interpreter objects for its fields.

## What it costs

- Plugins must be compiled against perf's headers and an ABI, unlike Python scripts
- Rust plugins go through a C ABI shim (new_script_rs_lib.h)

## Problems with the evidence

- No numbers beyond a 2x-5x range: no workload, event count, trace size, hardware or per-language timings
- Never merged and no follow-up version was posted
- Mainline perf already offers --dlfilter for native, shared-object event handling, which the RFC itself builds on

## Evidence

<details>
<summary>8 quotes from the sources, checked 2026-12-08</summary>

> With the perf-script custom event processing functionality for C and Rust, we noticed between 2x to 5x speed improvement with our new methods compared to the existent Python and Perl scripting methods.
>
> — [lwn.net/Articles/991040/](https://lwn.net/Articles/991040/)

> As last tested, the C and Rust approach are anywhere between 2 to 5 times faster than the existent Python and Perl scripting methods, with Rust being the fastest all across!
>
> — [lwn.net/Articles/991040/](https://lwn.net/Articles/991040/)

> As of kernel version 6.11, the perf tool has a large overhead for data processing using Python and Perl, given the languages having to use their respective perf built-in interpreters.
>
> — [lwn.net/Articles/991040/](https://lwn.net/Articles/991040/)

> The new option gave us the flexibility to make use of the fast dlfilter dynamic library approach, as opposed to implementing another interpreting methodology.
>
> — [lwn.net/Articles/991040/](https://lwn.net/Articles/991040/)

> [RFC v1 0/3] C and Rust support for perf script
>
> — [lwn.net/Articles/991040/](https://lwn.net/Articles/991040/)

> tools/perf/util/new_script_rs_lib.h      |  35 +++
>
> — [lwn.net/Articles/991040/](https://lwn.net/Articles/991040/)

> OPT_STRING(0, "dlfilter", &dlfilter_file, "file", "filter .so file name"),
>
> — [github.com/torvalds/linux/blob/b83b037f934ea2bca81cc159e11e6814bb43…](https://github.com/torvalds/linux/blob/b83b037f934ea2bca81cc159e11e6814bb435ac7/tools/perf/builtin-script.c)

> This option is used to process data through a custom filter provided by a dynamically loaded shared object file.
>
> — [github.com/torvalds/linux/blob/b83b037f934ea2bca81cc159e11e6814bb43…](https://github.com/torvalds/linux/blob/b83b037f934ea2bca81cc159e11e6814bb435ac7/tools/perf/Documentation/perf-dlfilter.txt)

</details>
