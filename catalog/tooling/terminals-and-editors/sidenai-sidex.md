# SideX (VS Code workbench on Tauri with a Rust backend)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Terminals, editors and shells](README.md)</sub>

**Tier D** (directional only) · ❌ Doesn't hold up · Open source · `Rust and TypeScript` · `MIT` · 🟢 active

> Port of the VS Code workbench from Electron to Tauri and the system webview; its 16.4 MB vs 797.8 MB figure is app bundle size on disk, not memory, and no memory or speed benchmark is published.

| | |
|---|---|
| **Beats** | Visual Studio Code (Electron with bundled Chromium) |
| **Claimed result** | README image: SideX 16.4 MB vs Visual Studio Code 797.8 MB, presented alongside RAM savings; stated target under 200 MB at idle on macOS. |
| **Workload** | None measured; the image compares the size of the two installed .app bundles in Finder |
| **Metric** | app bundle size on disk (presented as memory) |
| **OS** | macOS |
| **Measured** | 2026-04 |
| **Last commit** | 2026-08-26 |
| **Platforms** | macOS, Windows and Linux (Tauri) |
| **Install** | brew install --cask sidex |
| **Links** | [repository](https://github.com/sidenai/sidex) · [documentation](https://github.com/Sidenai/sidex/blob/ad978652682270a593e7029269beff5411477a70/README.md) · [benchmark](https://github.com/Sidenai/sidex/blob/ad978652682270a593e7029269beff5411477a70/README.md) |

## Verdict

The README's only number, 'SideX 16.4 MB vs Visual Studio Code 797.8 MB', sits under a paragraph about VS Code's memory use and RAM savings, but the screenshot it captions shows two macOS Finder Get Info windows: 16,355,217 bytes for the Apple-silicon-only SideX 0.1.0 app bundle against 797,790,918 bytes for the Universal VS Code 1.114.0 bundle. That is download/disk size, not memory. The authors' own stated memory target is 'under 200 MB at idle' on macOS, they note WebView2 memory on Windows can look higher, and they say real benchmarks will come later; no memory or speed measurement is published.

**Why tier D:** The figures exist only in a screenshot (and its alt text); nothing was measured or published as a benchmark.

## Use it when

- You want a much smaller VS Code-like install and accept an early-stage editor

## Skip it when

- You need the extension host or debugger, which the README lists as still in progress
- You chose it for lower RAM: no measurement backs that yet, and the authors' own idle target is up to 200 MB

## How it is fast

Replaces Electron's bundled Chromium and Node.js host with Tauri: a Rust backend for the terminal, file system, Git and search, and the operating system's webview (WKWebView, WebView2) for the TypeScript workbench, which makes the download much smaller and can share webview memory with other apps.

## What it costs

- Rendering depends on the system webview, so behaviour differs between WebKit on macOS, WebView2 on Windows and WebKitGTK on Linux
- Not all VS Code extensions and features work yet

## Problems with the evidence

- The 16.4 MB vs 797.8 MB image shows Finder app-bundle sizes, not resident memory
- The VS Code bundle in the image is Universal (x86_64 and arm64) while SideX's is Apple-silicon only, which inflates the size ratio
- Early release; webview memory behaviour differs by platform, and the README says Windows can look higher

## Evidence

<details>
<summary>5 quotes from the sources, checked 2026-12-09</summary>

> alt="SideX 16.4 MB vs Visual Studio Code 797.8 MB"
>
> — [github.com/Sidenai/sidex/blob/ad978652682270a593e7029269beff5411477…](https://github.com/Sidenai/sidex/blob/ad978652682270a593e7029269beff5411477a70/README.md)

> VSCode's memory useage is almost entirely from its bundled Chromium, not the editor itself.
>
> — [github.com/Sidenai/sidex/blob/ad978652682270a593e7029269beff5411477…](https://github.com/Sidenai/sidex/blob/ad978652682270a593e7029269beff5411477a70/README.md)

> The target is **under 200 MB at idle** on macOS. We'll publish real benchmarks once the app is stable enough for them to be meaningful.
>
> — [github.com/Sidenai/sidex/blob/ad978652682270a593e7029269beff5411477…](https://github.com/Sidenai/sidex/blob/ad978652682270a593e7029269beff5411477a70/README.md)

> On Windows the picture is more nuanced — WebView2 memory can look higher depending on how it's measured
>
> — [github.com/Sidenai/sidex/blob/ad978652682270a593e7029269beff5411477…](https://github.com/Sidenai/sidex/blob/ad978652682270a593e7029269beff5411477a70/README.md)

> The extension host and debugger are still in progress.
>
> — [github.com/Sidenai/sidex/blob/ad978652682270a593e7029269beff5411477…](https://github.com/Sidenai/sidex/blob/ad978652682270a593e7029269beff5411477a70/README.md)

</details>
