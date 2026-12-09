# File managers

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md)</sub>

**The default:** Windows File Explorer (Finder or Nautilus elsewhere).

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**rustyfiles (Windows file manager)**](gelenmedya-rustyfiles.md) | GPU-drawn Rust file manager for Windows that opened folders about 5x faster than File Explorer from a cold start and copied 10,000 small files 17x faster. | A | ✅ Holds up |
| [**Arke (Windows file manager with an MFT search index)**](koimsurai-arke.md) | Rust file manager for Windows that indexes a disk about 2x faster than Everything and opens a 100,000-file folder 3x faster than File Explorer. | C | ✅ Holds up |
| [**FileView (fv, terminal file browser with previews and git status)**](hiro-chiba-fileview.md) | Rust terminal file browser with previews; drew a 10,000-file directory in 50.21 ms against ranger's 259.76 ms and Yazi's 78.30 ms, level with nnn but at nearly five times nnn's memory. | C | ✅ Holds up |
| [**RimStack (native RimWorld mod manager)**](theforgotten69-rimstack.md) | A native RimWorld mod manager that shows a 1,853-mod list in 0.2 s against 7.0 s for RimSort, measured by different methods on one install. | C | 🟡 Holds up in part |
