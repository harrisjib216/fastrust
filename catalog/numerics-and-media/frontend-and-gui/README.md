# Web frontend frameworks and GUI toolkits

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md)</sub>

**The default:** React for web frontends; Electron or Qt for desktop apps.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**Leptos (fine-grained reactive web framework, WebAssembly)**](leptos-rs-leptos.md) | Rust web framework with fine-grained signals compiled to WebAssembly; in the independent js-framework-benchmark it beats React 19 by about 1.2x and Yew by up to 1.4x, but trails vanilla JS by 1.27x. | B | ✅ Holds up |
| [**Sycamore (fine-grained reactive web framework, WebAssembly)**](sycamore-rs-sycamore.md) | Rust web framework with fine-grained signals compiled to WebAssembly; about 1.2x faster than React 19 in the independent js-framework-benchmark, with less memory, but 1.26x behind vanilla JS. | B | ✅ Holds up |
| [**mocanvas**](symbio-mocanvas.md) | tldraw-compatible infinite canvas with a Rust/WebAssembly engine and WebGL2 renderer: 2.4x-3.1x faster shape creation and up to 2.3x faster drags than tldraw 5.4. | C | ✅ Holds up |
| [**zgui**](zortax-zgui.md) | Native Rust GUI with signals, real CSS and a retained wgpu renderer; fastest hover and sort at scale in its author's benchmark, not faster to build UI. | A | 🟡 Holds up in part |
| [**Dioxus (React-like Rust UI framework, web renderer)**](dioxuslabs-dioxus.md) | React-like Rust UI framework; on the web it is level with Leptos and about 1.2x faster than React 19 on DOM updates, but in the benchmark app its bundle is 2.2x React's and first paint 2.3x slower. | B | 🟡 Holds up in part |
| [**Tauri (desktop and mobile apps on the system webview)**](tauri-apps-tauri.md) | Desktop and mobile app shell on the OS webview with a Rust backend; builds are 54x to 125x smaller than Electron's and memory is lower on macOS and Linux, but not on Windows. | B | 🟡 Holds up in part |
| [**rari (React Server Components framework on a Rust runtime)**](rari-build-rari.md) | React Server Components framework whose server runs on a Rust/V8 runtime; it serves a static test page 4x to 60x faster than Next.js, but ties it on a Suspense streaming route. | C | 🟡 Holds up in part |
| [**Quill (GPUI-based Telegram desktop client)**](shinycake-quill.md) | Telegram desktop client drawn with GPUI on TDLib; its README reports about a third of Telegram Desktop's memory and a 2x to 4x faster launch, as rounded ratios only. | D | 🟡 Holds up in part |
| [**Floem**](lapce-floem.md) | Signals-based native Rust UI library (Lapce's toolkit) that claims high performance; an independent benchmark finds it slow to build UI and memory-hungry at scale. | B | ❌ Doesn't hold up |
| [**Yew (virtual-DOM Rust web framework, WebAssembly)**](yewstack-yew.md) | The longest-standing Rust web framework, React-like with a virtual DOM; in the independent js-framework-benchmark it is no faster than React 19 and about 1.5x to 1.7x slower than vanilla JS. | B | ❌ Doesn't hold up |
| [**matrix-rust-sdk (Element X)**](matrix-org-matrix-rust-sdk.md) | Rust Matrix client SDK behind Element X; the launch claim of 'up to 6000x faster' has no published measurements and the gain came from the sliding sync API. | D | ❌ Doesn't hold up |
| [**Redlib (formerly Libreddit, private Reddit front end)**](redlib-org-redlib.md) | A self-hosted, JavaScript-free Reddit front end in Rust (the continuation of Libreddit) whose speed table against reddit.com mixes a 2024 run with a stale 2022 Time to Interactive figure. | D | ❌ Doesn't hold up |
| [**Table RS (WASM data table for Yew, Dioxus and Leptos)**](opensass-table-rs.md) | Paginated table component for Rust WASM frontends; its 5x-faster-than-TanStack claim compares a 50-row page with a virtualized million-row React table, without published runs. | D | ❌ Doesn't hold up |
