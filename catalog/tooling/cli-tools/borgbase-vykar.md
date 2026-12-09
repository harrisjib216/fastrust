# Vykar (encrypted, deduplicated backup tool)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `GPL-3.0-only` · 🟢 active

> Rust backup tool with its own repository format; backed up 49 GiB 2.4x faster than restic and 1.4x faster than Kopia in its vendor's benchmark, where rivals were measured only once.

| | |
|---|---|
| **Beats** | restic (Go) and BorgBackup, the standard encrypted deduplicating backup tools; Kopia and rustic also measured |
| **Claimed result** | Full backup, duration_s: Vykar 58.438, Kopia 84.15, restic 142.28, Borg 271.59, rustic 315.42. Restore: Vykar 74.76599999999999, rustic 86.43, Kopia 105.89, restic 135.32, Borg 226.03. README: 1.4x faster than the next-fastest tool (2.4x faster than Restic). Peak RSS on backup 176749.6 KB vs 337236.0 KB for restic. |
| **Workload** | Initial full backup and full restore of a 49 GiB / 367k-file mixed corpus (small and large files of varying compressibility) to a local repository, with compression settings chosen to give comparable repository sizes (about 19.7-19.8 GB for every tool) |
| **Metric** | wall time (s), CPU time, peak RSS |
| **Hardware** | Intel i7-6700 CPU @ 3.40GHz, 2x Samsung PM981 NVMe |
| **Last commit** | 2026-12-09 |
| **Platforms** | Linux, macOS, Windows (release binaries, Docker image) |
| **Install** | curl -fsSL https://vykar.borgbase.com/install.sh \| sh, or a release binary |
| **Links** | [repository](https://github.com/borgbase/vykar) · [documentation](https://vykar.borgbase.com/) · [benchmark](https://github.com/borgbase/vykar/blob/967b07d8fbdb32a3dc4e52f824caed5a3cbe218b/README.md) |

## Verdict

The published summary does back the headline: a full backup of the 49 GiB, 367,337-file corpus took 58.438 s against 142.28 s for restic (2.4x), 84.15 s for Kopia (1.4x), 271.59 s for Borg (4.6x) and 315.42 s for rustic, and restore took 74.8 s against 135.32 s for restic (1.8x) (ratios derived from page data). But while the README says every benchmark was run 5x and averaged, the data file shows run_count 5 only for Vykar and run_count 1 for every other tool, filled in from earlier runs by the report's backfill option, and the README itself warns not to use Vykar for production backups yet.

**Why tier C:** First-party (BorgBase); the benchmark scripts and raw summary are public and the machine is stated, but competitor figures are single backfilled runs, tool versions and compression settings are not listed in the summary, and the corpus is private.

## Use it when

- You are evaluating a new backup tool alongside an existing one and care about backup window, CPU and memory on large mixed corpora

## Skip it when

- You need production backups today (the README says not yet)
- You need to read or write existing restic or Borg repositories; Vykar's format is incompatible

## How it is fast

Content-defined chunking with LZ4 or Zstandard, client-side AES-256-GCM or ChaCha20-Poly1305 and a new on-disk format designed for throughput; the backup used about 3 CPU cores (175.666 CPU seconds) where restic used 685.17.

## What it costs

- A new repository format with a smaller track record than restic or Borg
- GPL-3.0-only

## Problems with the evidence

- Competitor numbers are single runs (run_count 1) backfilled from earlier benchmark runs, while Vykar's are averages of 5; the README's 'run 5x' statement does not match the data file
- Tool versions and per-tool compression settings are not stated in the summary
- One machine and one private corpus, run by the vendor
- Release candidate software

## Evidence

<details>
<summary>20 quotes from the sources, checked 2026-12-09</summary>

> On a 49 GiB / 367k-file corpus, Vykar backs up 1.4x faster than the next-fastest tool (2.4x faster than Restic) and uses the least CPU and the least memory of all tools tested — for both backup and restore.
>
> — [github.com/borgbase/vykar/blob/967b07d8fbdb32a3dc4e52f824caed5a3cbe…](https://github.com/borgbase/vykar/blob/967b07d8fbdb32a3dc4e52f824caed5a3cbe218b/README.md)

> All benchmarks were run 5x on the same idle Intel i7-6700 CPU @ 3.40GHz machine with 2x Samsung PM981 NVMe drives, with results averaged across all runs. Compression settings were chosen to keep resulting repository sizes comparable.
>
> — [github.com/borgbase/vykar/blob/967b07d8fbdb32a3dc4e52f824caed5a3cbe…](https://github.com/borgbase/vykar/blob/967b07d8fbdb32a3dc4e52f824caed5a3cbe218b/README.md)

> **⚠️ Don't use for production backups yet, but do test it along other backup tools.**
>
> — [github.com/borgbase/vykar/blob/967b07d8fbdb32a3dc4e52f824caed5a3cbe…](https://github.com/borgbase/vykar/blob/967b07d8fbdb32a3dc4e52f824caed5a3cbe218b/README.md)

> "dataset_files": 367337,
>
> — [github.com/borgbase/vykar/blob/967b07d8fbdb32a3dc4e52f824caed5a3cbe…](https://github.com/borgbase/vykar/blob/967b07d8fbdb32a3dc4e52f824caed5a3cbe218b/docs/public/images/summary.json)

> "op": "vykar_backup",       "tool": "vykar",       "phase": "backup",       "duration_s": 58.438,
>
> — [github.com/borgbase/vykar/blob/967b07d8fbdb32a3dc4e52f824caed5a3cbe…](https://github.com/borgbase/vykar/blob/967b07d8fbdb32a3dc4e52f824caed5a3cbe218b/docs/public/images/summary.json)

> "cpu_s": 175.666,
>
> — [github.com/borgbase/vykar/blob/967b07d8fbdb32a3dc4e52f824caed5a3cbe…](https://github.com/borgbase/vykar/blob/967b07d8fbdb32a3dc4e52f824caed5a3cbe218b/docs/public/images/summary.json)

> "maxrss_kb": 176749.6,
>
> — [github.com/borgbase/vykar/blob/967b07d8fbdb32a3dc4e52f824caed5a3cbe…](https://github.com/borgbase/vykar/blob/967b07d8fbdb32a3dc4e52f824caed5a3cbe218b/docs/public/images/summary.json)

> "op": "vykar_restore",       "tool": "vykar",       "phase": "restore",       "duration_s": 74.76599999999999,
>
> — [github.com/borgbase/vykar/blob/967b07d8fbdb32a3dc4e52f824caed5a3cbe…](https://github.com/borgbase/vykar/blob/967b07d8fbdb32a3dc4e52f824caed5a3cbe218b/docs/public/images/summary.json)

> "op": "restic_backup",       "tool": "restic",       "phase": "backup",       "duration_s": 142.28,
>
> — [github.com/borgbase/vykar/blob/967b07d8fbdb32a3dc4e52f824caed5a3cbe…](https://github.com/borgbase/vykar/blob/967b07d8fbdb32a3dc4e52f824caed5a3cbe218b/docs/public/images/summary.json)

> "cpu_s": 685.1700000000001,
>
> — [github.com/borgbase/vykar/blob/967b07d8fbdb32a3dc4e52f824caed5a3cbe…](https://github.com/borgbase/vykar/blob/967b07d8fbdb32a3dc4e52f824caed5a3cbe218b/docs/public/images/summary.json)

> "maxrss_kb": 337236.0,
>
> — [github.com/borgbase/vykar/blob/967b07d8fbdb32a3dc4e52f824caed5a3cbe…](https://github.com/borgbase/vykar/blob/967b07d8fbdb32a3dc4e52f824caed5a3cbe218b/docs/public/images/summary.json)

> "op": "restic_restore",       "tool": "restic",       "phase": "restore",       "duration_s": 135.32,
>
> — [github.com/borgbase/vykar/blob/967b07d8fbdb32a3dc4e52f824caed5a3cbe…](https://github.com/borgbase/vykar/blob/967b07d8fbdb32a3dc4e52f824caed5a3cbe218b/docs/public/images/summary.json)

> "op": "rustic_backup",       "tool": "rustic",       "phase": "backup",       "duration_s": 315.42,
>
> — [github.com/borgbase/vykar/blob/967b07d8fbdb32a3dc4e52f824caed5a3cbe…](https://github.com/borgbase/vykar/blob/967b07d8fbdb32a3dc4e52f824caed5a3cbe218b/docs/public/images/summary.json)

> "op": "rustic_restore",       "tool": "rustic",       "phase": "restore",       "duration_s": 86.43,
>
> — [github.com/borgbase/vykar/blob/967b07d8fbdb32a3dc4e52f824caed5a3cbe…](https://github.com/borgbase/vykar/blob/967b07d8fbdb32a3dc4e52f824caed5a3cbe218b/docs/public/images/summary.json)

> "op": "borg_backup",       "tool": "borg",       "phase": "backup",       "duration_s": 271.59,
>
> — [github.com/borgbase/vykar/blob/967b07d8fbdb32a3dc4e52f824caed5a3cbe…](https://github.com/borgbase/vykar/blob/967b07d8fbdb32a3dc4e52f824caed5a3cbe218b/docs/public/images/summary.json)

> "op": "borg_restore",       "tool": "borg",       "phase": "restore",       "duration_s": 226.03,
>
> — [github.com/borgbase/vykar/blob/967b07d8fbdb32a3dc4e52f824caed5a3cbe…](https://github.com/borgbase/vykar/blob/967b07d8fbdb32a3dc4e52f824caed5a3cbe218b/docs/public/images/summary.json)

> "op": "kopia_backup",       "tool": "kopia",       "phase": "backup",       "duration_s": 84.15,
>
> — [github.com/borgbase/vykar/blob/967b07d8fbdb32a3dc4e52f824caed5a3cbe…](https://github.com/borgbase/vykar/blob/967b07d8fbdb32a3dc4e52f824caed5a3cbe218b/docs/public/images/summary.json)

> "op": "kopia_restore",       "tool": "kopia",       "phase": "restore",       "duration_s": 105.89,
>
> — [github.com/borgbase/vykar/blob/967b07d8fbdb32a3dc4e52f824caed5a3cbe…](https://github.com/borgbase/vykar/blob/967b07d8fbdb32a3dc4e52f824caed5a3cbe218b/docs/public/images/summary.json)

> "run_count": 1,
>
> — [github.com/borgbase/vykar/blob/967b07d8fbdb32a3dc4e52f824caed5a3cbe…](https://github.com/borgbase/vykar/blob/967b07d8fbdb32a3dc4e52f824caed5a3cbe218b/docs/public/images/summary.json)

> "backfill_mode": "nonselected"
>
> — [github.com/borgbase/vykar/blob/967b07d8fbdb32a3dc4e52f824caed5a3cbe…](https://github.com/borgbase/vykar/blob/967b07d8fbdb32a3dc4e52f824caed5a3cbe218b/docs/public/images/summary.json)

</details>
