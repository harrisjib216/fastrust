# Dynamic loading

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md)</sub>

**The default:** glibc dlopen/dlsym, usually through libloading.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Relink (elf_loader, ELF loader and runtime linker)**](weizhiao-relink.md) | ELF loader and runtime linker in Rust for plugins and JITs; loads common shared libraries 6-33% faster than dlopen through libloading and finds symbols in about a third of the time. | A | ✅ Holds up |
