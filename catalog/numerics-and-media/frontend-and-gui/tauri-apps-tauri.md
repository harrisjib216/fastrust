# Tauri (desktop and mobile apps on the system webview)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Numerics and media](../README.md) › [Web frontend frameworks and GUI toolkits](README.md)</sub>

**Tier B** (independent measurement) · 🟡 Holds up in part · Ships with Rust · `Rust` · `Apache-2.0 OR MIT` · 🟢 active

> Desktop and mobile app shell on the OS webview with a Rust backend; builds are 54x to 125x smaller than Electron's and memory is lower on macOS and Linux, but not on Windows.

| | |
|---|---|
| **Beats** | Electron 45 (bundled Chromium and Node.js) for the same empty app |
| **Claimed result** | Claims: tiny, blazingly fast binaries; a minimal Tauri app can be less than 600KB; the since-removed README table, Linux: installer 3.1 MB vs 52.1 MB, memory 180 MB vs 462 MB, launch 0.39s vs 0.80s. Independent CI, empty app, Electron vs Tauri: build size Windows x64 ≈374MB vs ≈3MB, macOS arm64 ≈268MB vs ≈5MB, Linux x64 ≈286MB vs ≈4MB. Release-build memory summed over the main and child processes: Windows ≈282MB vs ≈313MB, macOS ≈368MB vs ≈97MB, Linux ≈595MB vs ≈95MB; measured as the drop in free system memory: Windows ≈84MB vs ≈181MB, macOS ≈131MB vs ≈83MB, Linux ≈84MB vs ≈12MB. Release start duration: Windows ≈193ms vs ≈658ms, macOS ≈248ms vs ≈1392ms, Linux ≈111ms vs ≈30228ms. Build time on Linux ≈832ms vs ≈169570ms. That is 54x to 125x smaller builds, 3.8x and 6.3x less process memory on macOS and Linux but 1.1x more on Windows (ratios derived from page data) |
| **Workload** | An empty window showing one paragraph of HTML, built in release mode by each framework's standard tooling on GitHub Actions runners, then launched; memory sampled over about 10 seconds; start duration is the time from spawning the process to the app printing a ready line on stdout. |
| **Metric** | build output size (MB), memory (MB, two methods), start duration (ms), build time (ms) |
| **Hardware** | GitHub Actions runners: Apple M2 Pro (virtual) for macOS; AMD EPYC 7763 for Windows; AMD EPYC 9V45 for Linux |
| **OS** | macOS 26.7.2, Windows Server 2025, Ubuntu 22.04.5 |
| **Toolchain** | Electron ^45.5.0 (packaged with electron-packager, run with --disable-gpu); @tauri-apps/cli ^2.12.6 and @tauri-apps/api ^2.13.0 (tauri build) |
| **Measured** | 2026-12-03 |
| **Last commit** | 2026-12-08 |
| **Platforms** | Windows (WebView2), macOS and iOS (WKWebView), Linux (WebKitGTK), Android (system WebView) |
| **Install** | npm create tauri-app@latest, or cargo install create-tauri-app |
| **Links** | [repository](https://github.com/tauri-apps/tauri) · [documentation](https://v2.tauri.app/) · [benchmark](https://github.com/Elanis/web-to-desktop-framework-comparison/blob/f2623facb36bdbf4b04a6c0d7f175e374259a829/README.md#benchmarks) |

## Verdict

Tauri's size claim holds by a wide margin: in an independent CI comparison, an empty Tauri 2 app built to 3 to 6 MB against Electron 45's 268 to 374 MB. Memory is lower on macOS and Linux (about 97 MB against 368 MB and 95 MB against 595 MB summed over processes) but not on Windows, where WebView2 made Tauri's processes use about 313 MB against Electron's 282 MB. Its removed 2021 README claim of half Electron's launch time on Linux finds no independent support: the same CI measured Electron starting faster on every OS, though that harness stops Electron's clock before its page loads and Tauri's after, so it is biased against Tauri and its 30-second Linux figure looks like an artefact.

**Why tier B:** Independent, continuously updated comparison with public app sources, harness, framework versions and CI machine types stated; single CI runs on shared virtual machines, a start-time signal that differs between the two apps, and memory measured two ways that disagree.

## Use it when

- Download and install size matter: a Tauri build is a few megabytes against hundreds for Electron.
- You target macOS or Linux and want a lighter resident footprint than a bundled Chromium.
- Your back-end logic is, or can be, Rust.

## Skip it when

- You need identical rendering everywhere: Tauri uses three different engines, and WebKitGTK on Linux lags Chromium in features and speed.
- Your users are mostly on Windows and memory is the concern: WebView2 used as much or more than Electron in this test.
- Build time matters: Tauri's Rust release build took minutes on CI where Electron's packaging took about a second.

## How it is fast

Tauri ships no browser engine: the app is a small Rust binary that opens the operating system's own webview (WebView2, WKWebView or WebKitGTK) and talks to it over IPC, so the download holds only app code and assets. Memory savings depend on that webview: WebKit on macOS and Linux is lighter than a private Chromium, while WebView2 on Windows is itself Chromium with its own helper processes.

## What it costs

- Dependence on the user's system webview: behaviour and supported web features vary by OS and OS version.
- Node.js APIs are not available in the back end; native work is done in Rust or through plugins and sidecars.
- Much longer build times than Electron because the Rust back end is compiled in release mode.

## Problems with the evidence

- Start duration is not comparable: the Electron app prints its ready line straight after calling loadFile, without waiting for the page, while the Tauri app waits for the page's load event and an IPC round trip. The Linux Tauri figure of about 30 s suggests a CI problem with WebKitGTK rather than real start-up time.
- Each number is from a single CI run on shared virtual machines; the project's note says to read them as rough comparisons within one OS.
- The two memory methods disagree badly (Electron on Linux: 595 MB summed over processes, 84 MB by free memory); summing per-process figures counts shared pages more than once.
- Sizes are on-disk app footprints, not installers: the packaged Electron folder against the Tauri executable (Windows, Linux) or .app bundle (macOS). Tauri's old README compared installers, which put Electron at 52.1 MB compressed.
- The old README's launch and memory figures came from the Tauri team with no method or machine given, and were removed in September 2022.

## Evidence

<details>
<summary>21 quotes from the sources, checked 2026-12-08</summary>

> Tauri is a framework for building tiny, blazingly fast binaries for all major operating systems.
>
> — [github.com/tauri-apps/tauri/blob/4d6afebc6b90d1390b136d32b4a527ef01…](https://github.com/tauri-apps/tauri/blob/4d6afebc6b90d1390b136d32b4a527ef019593e4/README.md)

> This means that a minimal Tauri app can be less than 600KB in size.
>
> — [v2.tauri.app/start/](https://v2.tauri.app/start/)

> | Installer Size Linux       | 3.1 MB | 52.1 MB              | | Memory Consumption Linux   | 180 MB | 462 MB               | | Launch Time Linux          | 0.39s  | 0.80s                |
>
> — [github.com/tauri-apps/tauri/blob/a06dc6993148f10ff7623c9dcc81f313dd…](https://github.com/tauri-apps/tauri/blob/a06dc6993148f10ff7623c9dcc81f313dd960ad0/README.md)

> *Note:* These benchmarks are done on GitHub CI. There are ways to make measurements more accurate (e.g., multiple runs), but they will never be perfectly accurate, as they totally depend on system load and resources.
>
> — [github.com/Elanis/web-to-desktop-framework-comparison/blob/f2623fac…](https://github.com/Elanis/web-to-desktop-framework-comparison/blob/f2623facb36bdbf4b04a6c0d7f175e374259a829/README.md)

> |  | [Electron](https://github.com/electron/electron) | [Tauri](https://github.com/tauri-apps/tauri) | [NW.JS](https://github.com/nwjs/nw.js) | [Wails](https://github.com/wailsapp/wails) | [NodeGui](https://github.com/nodegui/nodegui) | [Neutralino](https://github.com/neutralinojs/neutralinojs) | [Flutter](https://github.com/flutter/flutter) | [.Net MAUI w/ Vue](https://github.com/dotnet/maui) |
>
> — [github.com/Elanis/web-to-desktop-framework-comparison/blob/f2623fac…](https://github.com/Elanis/web-to-desktop-framework-comparison/blob/f2623facb36bdbf4b04a6c0d7f175e374259a829/README.md)

> | ***Windows (x64)*** | ≈374MB | ≈3MB | ≈585MB | ≈11MB | ≈171MB | ≈2MB | ≈25MB | N/A<sup>1</sup>| | ***Windows (x86)*** | ≈306MB | ? | ≈512MB | ? | ? | ? | ? | N/A<sup>1</sup>| | ***Windows (ARM64)*** | ≈373MB | ? | ≈561MB | ? | ? | ? | ? | N/A<sup>1</sup>| | ***MacOS (x64)*** | ≈275MB | ? | ≈478MB | ? | ? | ? | ? | N/A<sup>1</sup>| | ***MacOS (arm64)*** | ≈268MB | ≈5MB | ≈437MB | ≈8MB | ? | ≈2MB …
>
> — [github.com/Elanis/web-to-desktop-framework-comparison/blob/f2623fac…](https://github.com/Elanis/web-to-desktop-framework-comparison/blob/f2623facb36bdbf4b04a6c0d7f175e374259a829/README.md)

> | ***Windows (x64)*** | ≈363MB (Debug) => ≈282MB (Release) | ≈451MB (Debug) => ≈313MB (Release) | ≈548MB (Debug) => ≈367MB (Release) | ≈506MB (Debug) => ≈318MB (Release) | ≈13MB (Debug) | ≈573MB (Debug) => ≈515MB (Release) | ≈891MB (Debug) => ≈104MB (Release) | N/A<sup>1</sup>| | ***MacOS (arm64)*** | ≈480MB (Debug) => ≈368MB (Release) | ≈236MB (Debug) => ≈97MB (Release) | ≈835MB (Debug) => ≈474MB…
>
> — [github.com/Elanis/web-to-desktop-framework-comparison/blob/f2623fac…](https://github.com/Elanis/web-to-desktop-framework-comparison/blob/f2623facb36bdbf4b04a6c0d7f175e374259a829/README.md)

> | ***Windows (x64)*** | ≈159MB (Debug) => ≈84MB (Release) | ≈250MB (Debug) => ≈181MB (Release) | ≈390MB (Debug) => ≈137MB (Release) | ≈362MB (Debug) => ≈188MB (Release) | ≈9MB (Debug) | ≈372MB (Debug) => ≈327MB (Release) | ≈861MB (Debug) => ≈82MB (Release) | N/A<sup>1</sup>| | ***MacOS (arm64)*** | ≈204MB (Debug) => ≈131MB (Release) | ≈76MB (Debug) => ≈83MB (Release) | ≈468MB (Debug) => ≈146MB (Re…
>
> — [github.com/Elanis/web-to-desktop-framework-comparison/blob/f2623fac…](https://github.com/Elanis/web-to-desktop-framework-comparison/blob/f2623facb36bdbf4b04a6c0d7f175e374259a829/README.md)

> | ***Windows (x64)*** | ≈617ms (Debug) => ≈193ms (Release) | ≈2076ms (Debug) => ≈658ms (Release) | ≈12190ms (Debug) => ≈674ms (Release) | ≈5485ms (Debug) => ≈575ms (Release) | ? | ? | ≈14245ms (Debug) => ≈126ms (Release) | N/A<sup>1</sup>| | ***MacOS (arm64)*** | ≈414ms (Debug) => ≈248ms (Release) | ≈1819ms (Debug) => ≈1392ms (Release) | ≈4258ms (Debug) => ≈495ms (Release) | ≈4044ms (Debug) => ≈13…
>
> — [github.com/Elanis/web-to-desktop-framework-comparison/blob/f2623fac…](https://github.com/Elanis/web-to-desktop-framework-comparison/blob/f2623facb36bdbf4b04a6c0d7f175e374259a829/README.md)

> ### Build time
>
> — [github.com/Elanis/web-to-desktop-framework-comparison/blob/f2623fac…](https://github.com/Elanis/web-to-desktop-framework-comparison/blob/f2623facb36bdbf4b04a6c0d7f175e374259a829/README.md)

> | ***Linux (x64)*** | ≈832ms | ≈169570ms | ≈10772ms | ≈14388ms | ≈397ms | ≈212ms | ? | N/A<sup>1</sup>|
>
> — [github.com/Elanis/web-to-desktop-framework-comparison/blob/f2623fac…](https://github.com/Elanis/web-to-desktop-framework-comparison/blob/f2623facb36bdbf4b04a6c0d7f175e374259a829/README.md)

> "cpu": "Apple M2 Pro (Virtual) 5x2.4Ghz",             "os": "macOS 26.7.2"
>
> — [github.com/Elanis/web-to-desktop-framework-comparison/blob/f2623fac…](https://github.com/Elanis/web-to-desktop-framework-comparison/blob/f2623facb36bdbf4b04a6c0d7f175e374259a829/runner/benchmarks.json)

> "cpu": "AMD EPYC 7763 64-Core Processor 2x2.45Ghz",             "os": "Microsoft Windows Server 2025 Datacenter 10.0.26100"
>
> — [github.com/Elanis/web-to-desktop-framework-comparison/blob/f2623fac…](https://github.com/Elanis/web-to-desktop-framework-comparison/blob/f2623facb36bdbf4b04a6c0d7f175e374259a829/runner/benchmarks.json)

> "cpu": "AMD EPYC 9V45 96-Core Processor 2x0Ghz",             "os": "Ubuntu 22.04.5 LTS"
>
> — [github.com/Elanis/web-to-desktop-framework-comparison/blob/f2623fac…](https://github.com/Elanis/web-to-desktop-framework-comparison/blob/f2623facb36bdbf4b04a6c0d7f175e374259a829/runner/benchmarks.json)

> "versions": {                     "electron": "^45.5.0"                 },
>
> — [github.com/Elanis/web-to-desktop-framework-comparison/blob/f2623fac…](https://github.com/Elanis/web-to-desktop-framework-comparison/blob/f2623facb36bdbf4b04a6c0d7f175e374259a829/runner/benchmarks.json)

> "versions": {                     "@tauri-apps/cli": "^2.12.6",                     "@tauri-apps/api": "^2.13.0"                 },
>
> — [github.com/Elanis/web-to-desktop-framework-comparison/blob/f2623fac…](https://github.com/Elanis/web-to-desktop-framework-comparison/blob/f2623facb36bdbf4b04a6c0d7f175e374259a829/runner/benchmarks.json)

> 	win.loadFile('index.html');  	console.log('App started and loaded !');
>
> — [github.com/Elanis/web-to-desktop-framework-comparison/blob/f2623fac…](https://github.com/Elanis/web-to-desktop-framework-comparison/blob/f2623facb36bdbf4b04a6c0d7f175e374259a829/benchmark/01-empty-app/electron/main.js)

>       app.listen("load", |_event| {         println!("App started and loaded !");
>
> — [github.com/Elanis/web-to-desktop-framework-comparison/blob/f2623fac…](https://github.com/Elanis/web-to-desktop-framework-comparison/blob/f2623facb36bdbf4b04a6c0d7f175e374259a829/benchmark/01-empty-app/tauri/src-tauri/src/main.rs)

> window.addEventListener('load', () => {
>
> — [github.com/Elanis/web-to-desktop-framework-comparison/blob/f2623fac…](https://github.com/Elanis/web-to-desktop-framework-comparison/blob/f2623facb36bdbf4b04a6c0d7f175e374259a829/benchmark/01-empty-app/tauri/dist/index.html)

> exe: './APPNAME --disable-gpu'
>
> — [github.com/Elanis/web-to-desktop-framework-comparison/blob/f2623fac…](https://github.com/Elanis/web-to-desktop-framework-comparison/blob/f2623facb36bdbf4b04a6c0d7f175e374259a829/runner/config.js)

> const starTimeLine = lines.find((elt) => elt.includes('App started and loaded !')); 			if (starTimeLine) { 				startTime = performance.now() - startTimestamp;
>
> — [github.com/Elanis/web-to-desktop-framework-comparison/blob/f2623fac…](https://github.com/Elanis/web-to-desktop-framework-comparison/blob/f2623facb36bdbf4b04a6c0d7f175e374259a829/runner/runner.js)

</details>
