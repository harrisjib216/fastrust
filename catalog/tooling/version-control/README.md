# Version control

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md)</sub>

**The default:** git (C) and libgit2 (through git2).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**@napi-rs/simple-git (libgit2 for Node.js, against spawning git)**](brooooooklyn-simple-git.md) | Node.js binding of git2-rs/libgit2 that answered 1,000 last-modified-date queries in 65 ms where spawning git took 1.9 s. | C | ✅ Holds up |
| [**git-graft (copy-on-write checkouts, against git worktree)**](mprync-git-graft.md) | Gives each coding agent its own repository via copy-on-write clones: 17% faster than git worktree to a usable checkout on Homebrew, 3.1x with node_modules, 99% less disk. | C | ✅ Holds up |
| [**gitoxide (gix, pure-Rust Git: pack resolution, checkout, status)**](gitoxidelabs-gitoxide.md) | Pure-Rust Git implementation whose parallel pack resolution and checkout beat Git by 1.6x to 3.3x on many cores in its own 2026 runs, at near parity on one thread. | C | ✅ Holds up |
| [**Mercurial's Rust extensions (hg-core, Rust status, rhg)**](foss-heptapod-net-mercurial-mercurial-devel.md) | The Rust core of Mercurial made hg status about 3x faster on large working copies in its developers' 2020 measurements, and update from an empty working copy up to 4x faster in 2024. | C | ✅ Holds up |
| [**git-bolt-b3 (BLAKE3 + zstd Git storage prototype)**](jasonhadler25-git-bolt-b3.md) | Experimental Git storage engine on BLAKE3 and zstd; 24x faster ingest and 23x faster fsck than Git on Linux, but slower status and 10x larger history. | C | 🟡 Holds up in part |
| [**git-lazy-mount (FUSE-mounted lazy git checkout)**](mohsen1-git-lazy-mount.md) | FUSE-mounted lazy git checkout for agent microVMs: ready 3x sooner than a shallow clone across 20 repos, but not compared with git partial clone. | C | 🟡 Holds up in part |
| [**gitui (terminal UI for Git)**](gitui-org-gitui.md) | Rust terminal Git client whose README claims it loaded the Linux history 2.4x faster than lazygit and in 15x less memory, from a single May 2020 run. | C | 🟡 Holds up in part |
| [**gix (gitoxide's library) as a replacement for git2/libgit2**](gitoxidelabs-gitoxide-gix-vs-git2.md) | Pure-Rust Git library that sped up every tool ported to it from git2, typically by about 25%; the 40x-plus headline gains came from changing what the tools did, not from the swap alone. | C | 🟡 Holds up in part |
| [**Oxen (data version control)**](oxen-ai-oxen.md) | Git-like version control for large datasets; pushes ImageNet 4.4x faster than DVC + S3 in its own test, though its 18x lead over Git LFS is measured against GitHub's LFS server. | C | 🟡 Holds up in part |
| [**pore**](jmgao-pore.md) | A Rust reimplementation of Android's repo tool; the author's recording shows status about 13x faster than repo on an NDK tree. | C | 🟡 Holds up in part |
| [**rs-git-fsmonitor**](jgavris-rs-git-fsmonitor.md) | A core.fsmonitor hook that asks Watchman which files changed so git status skips the full tree scan; one README run shows 0.129s down to 0.067s on a 30,737-file repo. | C | 🟡 Holds up in part |
| [**xet-core / hf-xet (Hugging Face Xet storage client)**](huggingface-xet-core.md) | Rust chunk-deduplicating client for Hugging Face's Xet storage; on an iteratively updated dataset it moved data about 2x faster than Git LFS, by not re-sending unchanged chunks. | C | 🟡 Holds up in part |
| [**rgit (gitweb/cgit-style repository browser)**](w4-rgit.md) | Self-hosted cgit-like git web frontend that indexes repository metadata into RocksDB, claimed up to 97% faster page loads on large repositories with no numbers behind it. | D | 🟡 Holds up in part |
| [**GitX (Git replacement with lazy workspaces and a zero-clone server)**](cube-one-ber-gitx.md) | Rust version-control system with lazy workspaces and a server that answers grep and diff without a clone; its 25x to 344x wins over git compare a warm server query with a full clone. | C | ❌ Doesn't hold up |
| [**lazygitrs (Rust fork of the lazygit terminal UI)**](blankeos-lazygitrs.md) | Personal Rust 'slopfork' of lazygit; its one benchmark times --version startup, so the speed claim is untested on real git work. | D | ❌ Doesn't hold up |
