# @napi-rs/simple-git (libgit2 for Node.js, against spawning git)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Version control](README.md)</sub>

**Tier C** (first-party numbers) · ✅ Holds up · Open source · `Rust` · `MIT` · 🟢 active

> Node.js binding of git2-rs/libgit2 that answered 1,000 last-modified-date queries in 65 ms where spawning git took 1.9 s.

| | |
|---|---|
| **Beats** | Spawning the git CLI from Node.js with child_process.exec (what simple-git and most build tools do) |
| **Claimed result** | 1,000 lookups of a file's latest commit date: child process 1.9s, @napi-rs/simple-git 65ms, about 29x (derived from page data) |
| **Workload** | getFileLatestModifiedDateAsync('src/lib.rs') 1,000 times concurrently against 1,000 concurrent exec('git log -1 --format=%cd --date=iso src/lib.rs') calls in the package's own repository |
| **Metric** | total wall time |
| **Toolchain** | @napi-rs/simple-git (git2-rs with vendored libgit2); Node.js and git versions not stated |
| **Measured** | 2022-03-14 |
| **Last commit** | 2026-12-04 |
| **Platforms** | Node.js addon (napi-rs) with prebuilt binaries for Windows, macOS, Linux (glibc and musl), FreeBSD and Android; libgit2 and OpenSSL vendored |
| **Install** | npm install @napi-rs/simple-git |
| **Links** | [repository](https://github.com/Brooooooklyn/simple-git) · [documentation](https://www.npmjs.com/package/@napi-rs/simple-git) · [benchmark](https://github.com/Brooooooklyn/simple-git/blob/566bf028cae9fe4af07a8e27d535186f4951d1f3/README.md) |

## Verdict

Looking up a file's last commit date 1,000 times took 65 ms through the in-process libgit2 binding against 1.9 s for 1,000 concurrent `git log -1` child processes, about 29x. The gain is process-spawn overhead, not faster git internals, and the run is from 2022 on unstated hardware.

**Why tier C:** First-party single run with the script in the repository (performance.mjs), but no hardware, OS, Node.js or git version and no repetition.

## Use it when

- Static-site generators or docs tools that stamp last-modified dates on many files
- Any tool that runs many small read-only git queries per build

## Skip it when

- You run a handful of git commands: spawn cost is milliseconds and simplicity wins
- You need full git CLI behaviour (hooks, credential helpers, porcelain output); libgit2 differs in places

## How it is fast

The repository is opened once and every query runs in-process through libgit2 on the libuv thread pool, so there is no fork/exec, no git startup (config, index and pack discovery) and no stdout parsing per call. Spawning git pays all of that for each of the 1,000 lookups.

## What it costs

- Bundles libgit2 and OpenSSL in the native binary
- libgit2's feature set and edge-case behaviour lag the git CLI

## Problems with the evidence

- One run from March 2022 with no hardware, OS, Node.js or git version
- 1,000 child processes were launched concurrently, which also measures the OS's process-spawn throughput
- The speedup is per-call overhead; a single large git operation would not show it

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-08</summary>

> Compared with the `exec` function, which gets the file's latest modified date by spawning a child process. Getting the latest modified date from the file 1000 times:
>
> — [github.com/Brooooooklyn/simple-git/blob/566bf028cae9fe4af07a8e27d53…](https://github.com/Brooooooklyn/simple-git/blob/566bf028cae9fe4af07a8e27d535186f4951d1f3/README.md)

> Child process took 1.9s @napi-rs/simple-git took 65ms
>
> — [github.com/Brooooooklyn/simple-git/blob/566bf028cae9fe4af07a8e27d53…](https://github.com/Brooooooklyn/simple-git/blob/566bf028cae9fe4af07a8e27d535186f4951d1f3/README.md)

> `git log -1 --format=%cd --date=iso ${FILE}`
>
> — [github.com/Brooooooklyn/simple-git/blob/566bf028cae9fe4af07a8e27d53…](https://github.com/Brooooooklyn/simple-git/blob/566bf028cae9fe4af07a8e27d535186f4951d1f3/performance.mjs)

> repo.getFileLatestModifiedDateAsync(FILE)
>
> — [github.com/Brooooooklyn/simple-git/blob/566bf028cae9fe4af07a8e27d53…](https://github.com/Brooooooklyn/simple-git/blob/566bf028cae9fe4af07a8e27d535186f4951d1f3/performance.mjs)

> git2 = { version = "0.21", features = ["default", "vendored-libgit2", "vendored-openssl"] }
>
> — [github.com/Brooooooklyn/simple-git/blob/566bf028cae9fe4af07a8e27d53…](https://github.com/Brooooooklyn/simple-git/blob/566bf028cae9fe4af07a8e27d535186f4951d1f3/Cargo.toml)

</details>
