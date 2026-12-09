# rustic (restic-compatible backup tool in Rust)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Command-line tools](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Open source · `Rust` · `Apache-2.0 OR MIT` · 🟢 active

> Rust reimplementation of restic with extra features (lock-free operation, cold-storage support); a third-party run found faster restores but backups over 2x slower than restic.

| | |
|---|---|
| **Beats** | restic (Go), the tool rustic reimplements and whose repository format it shares |
| **Claimed result** | 49 GiB, 367,000-file corpus, Intel i7-6700: backup rustic 313 s vs restic 138 s; restore rustic 82 s vs restic 130 s; backup CPU time rustic 728 s vs restic 696 s. rustic about 2.3x slower to back up and 1.6x faster to restore (ratios derived from page data) |
| **Workload** | A full backup and a full restore of a mixed corpus of small and large files with varying compressibility to a local repository, compression chosen so repository sizes are comparable across tools. |
| **Metric** | wall time and CPU seconds |
| **Hardware** | Intel i7-6700 @ 3.40GHz, 2x Samsung PM981 NVMe |
| **Measured** | 2026-03 |
| **Last commit** | 2026-11-25 |
| **Platforms** | Linux, macOS, Windows |
| **Install** | cargo install rustic-rs, or the release binaries |
| **Links** | [repository](https://github.com/rustic-rs/rustic) · [documentation](https://rustic.cli.rs/docs/) · [benchmark](https://vykar.borgbase.com/) |

## Verdict

rustic bills itself as 'fast' but publishes no numbers against restic. The only side-by-side run found, by the team behind the competing Vykar tool, has rustic restoring a 49 GiB, 367,000-file corpus faster than restic (82 vs 130 s) but backing it up more than twice as slowly (313 vs 138 s) with slightly more CPU time (728 vs 696 CPU s). It is not a general speed-up over restic.

**Why tier B:** Measured by the Vykar/BorgBase team, independent of rustic's authors though a competitor, on a stated machine with five runs averaged and a public benchmark script; the rustic and restic versions are not given in the coverage.

## Use it when

- You want restic-compatible repositories with rustic's features: lock-free operations, two-phase pruning, cold storage, config profiles
- Restore time matters more than backup time

## Skip it when

- Backup windows are tight: restic backed up the same corpus in less than half the time
- You want the more conservative, longer-audited tool for production backups

## How it is fast

It uses restic's design (content-defined chunking into encrypted, deduplicated packs) in a new Rust implementation; on the one third-party run its restore path, which reads packs in parallel, beat restic, while its backup path was slower.

## What it costs

- Faster-moving project with more options and fewer years in production than restic

## Problems with the evidence

- The comparison comes from a competing tool's team, and the coverage does not list rustic or restic versions
- One corpus on one older 4-core desktop; repository on local NVMe, not a remote backend

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-08</summary>

> `rustic` is a backup tool that provides fast, encrypted, deduplicated backups.
>
> — [github.com/rustic-rs/rustic/blob/cbd0c5efa3e3168b4efaf78e945379761e…](https://github.com/rustic-rs/rustic/blob/cbd0c5efa3e3168b4efaf78e945379761ed690c0/README.md)

> tested against a 49 GiB dataset of 367,000 files
>
> — [itsfoss.com/vykar-open-source-backup-tool/](https://itsfoss.com/vykar-open-source-backup-tool/)

> These are benchmarks run and published by the Vykar team, not an independent party.
>
> — [itsfoss.com/vykar-open-source-backup-tool/](https://itsfoss.com/vykar-open-source-backup-tool/)

> On backup duration, Vykar finished in 61 seconds, Rustic took 313, Borg 268, Restic 138, and Kopia 85.
>
> — [itsfoss.com/vykar-open-source-backup-tool/](https://itsfoss.com/vykar-open-source-backup-tool/)

> Restore times follow a similar pattern where Vykar does it in 69 seconds, versus 82 for Rustic, 225 for Borg, 130 for Restic, and 132 for Kopia.
>
> — [itsfoss.com/vykar-open-source-backup-tool/](https://itsfoss.com/vykar-open-source-backup-tool/)

> Vykar used 234 CPU seconds for backup, compared to Borg's 250, Restic's 696, Rustic's 728, and Kopia's 428.
>
> — [itsfoss.com/vykar-open-source-backup-tool/](https://itsfoss.com/vykar-open-source-backup-tool/)

> All benchmarks were run 5x on the same idle Intel i7-6700 CPU @ 3.40GHz machine with 2x Samsung PM981 NVMe drives, with results averaged across all runs. Compression settings were chosen to keep resulting repository sizes comparable.
>
> — [vykar.borgbase.com/](https://vykar.borgbase.com/)

</details>
