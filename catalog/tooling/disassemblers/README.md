# Disassemblers and instruction decoders

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md)</sub>

**The default:** Capstone (C) through the capstone crate bindings.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**iced-x86 (x86/x64 decoder, disassembler and assembler)**](icedland-iced.md) | Pure-Rust x86/x64 decoder, formatter and assembler that decoded at 257 MB/s and disassembled to text at 149 MB/s, 10.6x Capstone, in its authors' 2021 benchmark. | A | ✅ Holds up |
