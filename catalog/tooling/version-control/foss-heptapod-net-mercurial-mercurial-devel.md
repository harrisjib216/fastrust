# Mercurial's Rust extensions (hg-core, Rust status, rhg)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Version control](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust and Python (Rust parts called from Python through PyO3 since 7.0, plus the standalone rhg binary)` · `GPL-2.0-or-later` · 🟢 active

> The Rust core of Mercurial made hg status about 3x faster on large working copies in its developers' 2020 measurements, and update from an empty working copy up to 4x faster in 2024.

| | |
|---|---|
| **Beats** | Mercurial itself built without the Rust parts (its Python code with C extensions) |
| **Claimed result** | hg status on a repository with 300k tracked files goes from 1.8s to 0.6s (Mercurial 5.5, 2020). hg status on a Mozilla working copy, about 4 times larger than the Linux tree: hg 5.6 without Rust 1310ms, with Rust 408ms (about 3.2x, derived from page data). A Rust fast path for update (and clone) from an empty working copy, up to 4x faster (Mercurial 6.9, 2024). |
| **Workload** | hg status on large working copies (300k tracked files; a mozilla-central checkout); hg update and clone into an empty working copy |
| **Metric** | time |
| **OS** | Linux (the 5.5 release notes say the Rust parts had only been tested there) |
| **Measured** | 2020-11-26 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Linux and macOS; Rust builds were Linux-only at first |
| **Install** | Build or install Mercurial with its Rust extensions enabled (see hg help rust); rhg is a separate executable that falls back to hg for what it does not support |
| **Links** | [repository](https://foss.heptapod.net/mercurial/mercurial-devel) · [documentation](https://wiki.mercurial-scm.org/Release7.2) · [benchmark](https://octobus.net/blog/modern-mercurial/) |

## Verdict

Two first-party measurements agree that the Rust status path makes hg status about 3x faster on large working copies: 1.8 s to 0.6 s on 300k tracked files in the 5.5 release notes, and 1310 ms to 408 ms on a Mozilla working copy with hg 5.6. Later releases moved more commands to Rust (update from an empty working copy, up to 4x faster in 6.9). None of it has been measured independently, and the numbers are from 2020 and 2024.

**Why tier C:** First-party release notes and a blog post by Octobus, who write most of the Rust code; one-line figures with no machine, OS, build flags or scripts.

## Use it when

- You use Mercurial on large repositories, where hg status, commit and update spend their time walking the working copy
- Scripts call hg many times and rhg can answer the commands they use without Python's start-up cost

## Skip it when

- Your Mercurial build or distribution package does not include the Rust extensions and you cannot rebuild it
- You use dirstate-v2 without the Rust extensions: the release notes say the Python version is likely slower than dirstate-v1

## How it is fast

Status, the dirstate, revlog index lookups (persistent nodemap), annotate and update are reimplemented in Rust and called from Python, so the hot loops leave the interpreter and directory traversal runs in parallel. The dirstate-v2 format, recommended only with the Rust extensions, lets status skip unchanged directories. rhg goes further and answers some commands without starting Python at all.

## What it costs

- Needs a Rust toolchain to build, and not every distribution package ships the Rust parts
- Repositories using the persistent nodemap or dirstate-v2 are slow, or refused by default, on Mercurial builds without Rust
- rhg covers only a subset of commands and configurations, falling back to Python hg for the rest

## Problems with the evidence

- First-party figures only, with no hardware, OS or build details; no independent measurement found
- The status numbers date from 2020 (Mercurial 5.5 and 5.6); dirstate-v2, rhg status and the PyO3 port came later and have no published before-and-after numbers
- The 4x update figure is an upper bound ('up to') for update from an empty working copy only

## Evidence

<details>
<summary>13 quotes from the sources, checked 2026-12-08</summary>

> Mercurial 5.5 (2020-08-01)
>
> — [wiki.mercurial-scm.org/Release5.5](https://wiki.mercurial-scm.org/Release5.5)

> The core of some hg operations have been (and are being) implemented in rust, for speed. hg status on a repository with 300k tracked files goes from 1.8s to 0.6s for instance. This has currently been tested only on linux, and does not build on windows.
>
> — [wiki.mercurial-scm.org/Release5.5](https://wiki.mercurial-scm.org/Release5.5)

> Modern Mercurial Antoine Cezar, Raphaël Gomès 2020-11-26
>
> — [octobus.net/blog/modern-mercurial/](https://octobus.net/blog/modern-mercurial/)

> In 5.6, hg status on a Mozilla working copy (about 4 times larger than Torvalds Linux):
>
> — [octobus.net/blog/modern-mercurial/](https://octobus.net/blog/modern-mercurial/)

> hg 5.6 (no rust): 1310ms
>
> — [octobus.net/blog/modern-mercurial/](https://octobus.net/blog/modern-mercurial/)

> hg (with rust): 408ms
>
> — [octobus.net/blog/modern-mercurial/](https://octobus.net/blog/modern-mercurial/)

> Mercurial 6.9 (2024-11-20)
>
> — [wiki.mercurial-scm.org/Release6.9](https://wiki.mercurial-scm.org/Release6.9)

> Add a Rust fast-path to speed up update (also for clone) from null (up to 4x faster)
>
> — [wiki.mercurial-scm.org/Release6.9](https://wiki.mercurial-scm.org/Release6.9)

> rhg is the Rust wrapper executable for hg that shortcuts some commands for faster execution speed.
>
> — [wiki.mercurial-scm.org/Release5.9](https://wiki.mercurial-scm.org/Release5.9)

> Mercurial installation built with the Rust parts will now use the "persistent nodemap" feature by default.
>
> — [wiki.mercurial-scm.org/Release5.8](https://wiki.mercurial-scm.org/Release5.8)

> However Mercurial instalation built without the fast Rust implementation will refuse to interract with them by default.
>
> — [wiki.mercurial-scm.org/Release5.8](https://wiki.mercurial-scm.org/Release5.8)

> the Rust code is now exposed to Python though PyO3 instead of rust-cpython
>
> — [wiki.mercurial-scm.org/Release7.0](https://wiki.mercurial-scm.org/Release7.0)

> provides a significant performance boost to hg status performance (and other commands that need that information like commit, purge, etc). The use of dirstate-v2 can only be recommended when using the Rust extensions, as the Python version is quite slow at most operations (likely slower than dirstate-v1).
>
> — [wiki.mercurial-scm.org/Release7.2](https://wiki.mercurial-scm.org/Release7.2)

</details>
