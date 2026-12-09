# UI layout

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** Yoga (C++) through bindings, such as the yoga crate.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**taffy (Flexbox, Grid and Block layout)**](dioxuslabs-taffy.md) | Pure-Rust CSS Flexbox, Grid and Block layout used by Servo, Bevy, Zed and Slint; 1.2x to 1.6x faster than Yoga on most Flexbox trees and over 10x on deep auto-sized ones. | C | ✅ Holds up |
| [**Rosin (layout solver)**](sailbrush-rosin.md) | GUI library whose Subform-style single-pass layout claims to lay out 10,000 nodes in 1.8 ms, 2.3x faster than Yoga and Taffy. | C | 🟡 Holds up in part |
