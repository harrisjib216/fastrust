# Files and directories

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md)</sub>

**The default:** std::fs and walkdir.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**rcp (parallel local and remote file copy tool, with rrm/rcmp companions)**](wykurz-rcp.md) | Parallel cp/scp replacement: 13-23x faster than serial cp or rsync on million-file trees on shared filesystems, about 7x faster than rsync between hosts, no faster than cp's reflink copies locally. | A | ✅ Holds up |
| [**UltraFastFileSearch (UFFS, NTFS file search engine)**](skyllc-ai-ultrafastfilesearch.md) | A Rust NTFS search engine that reads the Master File Table into a compact index served by a daemon, answering filename queries about 2.8x faster than Everything at the median. | A | ✅ Holds up |
| [**linereader (borrowed-slice line reader)**](freaky-rust-linereader.md) | Buffered reader that hands out lines as borrowed byte slices; 1.3x BufRead::read_until and 2.1x lines() in a 2019 benchmark. | C | ✅ Holds up |
| [**magic-rs (pure-magic crate and wiza CLI; safe Rust libmagic-compatible file type detection)**](qjerome-magic-rs.md) | Memory-safe libmagic-compatible file type detection, 1.04x-4.40x faster than libmagic per lookup, though the wiza CLI only overtakes file beyond about 250 files. | C | ✅ Holds up |
| [**std fs::DirEntry::metadata relative to the open directory, fstatat instead of lstat (Rust 1.28)**](std-fs-direntry-metadata-fstatat.md) | Since Rust 1.28, DirEntry::metadata stats the entry relative to the open directory instead of by full path: about 1.3-1.6x faster on a warm cache in its PR. | C | ✅ Holds up |
| [**std::io::copy offloaded to copy_file_range, sendfile and splice on Linux (Rust 1.50)**](std-io-copy-kernel-copy.md) | Since Rust 1.50, io::copy between std file descriptors on Linux uses copy_file_range, sendfile or splice: 1.4-5.8x faster on 128 KiB copies in its PR. | C | ✅ Holds up |
| [**xsz (multi-threaded Btrfs compression analysis, compsize rewrite)**](saltykitkat-xsz.md) | compsize-compatible Btrfs compression reporter; on cold cache 1.5x faster single-threaded and 5.4x with 4 threads than compsize on an SSD volume, 2.5x-2.9x on an HDD. | C | ✅ Holds up |
| [**dircpy (run_par parallel directory copy)**](woelper-dircpy.md) | Recursive directory copy for Rust with filters; its run_par mode beat cp -r 2.2x-3.9x on an NVMe SSD, while the default sequential run is no faster than cp -r. | A | 🟡 Holds up in part |
| [**io-uring (raw io_uring bindings, file reads)**](tokio-rs-io-uring.md) | Low-level io_uring bindings from the Tokio project; 35x a sync pread loop on queue-depth-128 O_DIRECT NVMe reads, slower than plain read() on cached files. | B | 🟡 Holds up in part |
| [**memmap2 (memory-mapped file reading)**](razrfalcon-memmap2-rs.md) | Memory-mapped files for Rust; in ripgrep's 2016 tests about 25-39% faster than buffered reads on one big file, 2.5-4.8x slower across thousands of small files. | B | 🟡 Holds up in part |
| [**dirinventory (multithreaded directory traversal, against GNU find)**](cehteh-dirinventory.md) | Many-thread directory walker: 15.8x faster than single-threaded GNU find on a huge cached RAID tree, 1.8x on a USB HDD. | C | 🟡 Holds up in part |
| [**fts**](dalance-fts-rs.md) | A directory walker over libc's fts(3); its 2016 README measured it 2.2x faster than walkdir 0.1.5 when walking /usr. | C | 🟡 Holds up in part |
| [**jwalk (parallel directory walk)**](byron-jwalk.md) | Parallel, sorted, streaming directory walker on rayon; about 3.6x walkdir on deep trees with 8 threads, no faster on one thread. | C | 🟡 Holds up in part |
| [**ripline (line reader extracted from ripgrep)**](sstadick-ripline.md) | ripgrep's line buffer as a standalone crate: 8% faster than BufRead::read_until and about 1.9x faster than lines(), with an mmap mode that is faster still. | C | 🟡 Holds up in part |
| [**rust_search (parallel file search library)**](parthjadhav-rust-search.md) | A file-search library built on the ignore crate's parallel walker; 17x faster than glob in its README, but only 1.09x faster than fd. | C | 🟡 Holds up in part |
| [**scandir-rs (parallel directory walk for Rust and Python)**](brmmm3-scandir-rs.md) | Parallel directory walker for Rust and Python; 1.5-1.7x faster than walkdir on Linux, 7-42x when every entry's metadata is read. | C | 🟡 Holds up in part |
| [**simple_lines (bounded, buffer-reusing line iterator)**](mineichen-simple-lines.md) | Line iterator over any Read with a maximum line length that reuses its String buffer; 2.6x faster than BufReader::lines() on a 34 MB file, but slower than linereader and never compared with read_line. | C | 🟡 Holds up in part |
| [**soft-canonicalize (canonicalize paths that may not exist yet)**](dk26-soft-canonicalize-rs.md) | Canonicalizes not-yet-existing paths; '3x faster' is against Python's pathlib under WSL, not against any Rust path routine. | C | 🟡 Holds up in part |
| [**tree_magic_mini (MIME type detection by type tree; fork of tree_magic)**](mbrubeck-tree-magic.md) | MIME detection by walking a type tree; its "much faster than file" numbers are a 2017 run of an ancestor on a private folder. | C | ❌ Doesn't hold up |
