# Security scanning and forensics

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md)</sub>

**The default:** nmap, gobuster, gitleaks, YARA or python-evtx, per task.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**boreal (YARA-compatible scanning engine)**](vthib-boreal.md) | YARA-compatible scanning engine in Rust; in its own benchmark scans 2x to 9x faster than libyara on 27 of 28 rule-set and file pairs, with compile times close to YARA's. | A | ✅ Holds up |
| [**Cracken (mask wordlist generator, against hashcat maskprocessor and crunch)**](shmuelamar-cracken.md) | Mask and hybrid wordlist generator about 25% faster than hashcat's maskprocessor and 30x+ faster than crunch. | A | ✅ Holds up |
| [**evtx (Windows event log parser and evtx_dump)**](omerbenamram-evtx.md) | Windows .evtx parser in Rust; dumps a 30 MB log about 34x faster than libevtx and over 2,000x faster than python-evtx on one thread, and uses all cores. | A | ✅ Holds up |
| [**Kingfisher (secret scanner)**](mongodb-kingfisher.md) | Secret scanner derived from Nosey Parker; in MongoDB's own run about 2.6x to 9x faster than Gitleaks and 4x to 94x faster than TruffleHog across nine repositories. | A | ✅ Holds up |
| [**Nosey Parker (secret scanner)**](praetorian-inc-noseyparker.md) | Retired Hyperscan-based secret scanner; in a competitor's 2026 run about 3x to 8x faster than Gitleaks and 3x to 70x faster than TruffleHog on nine repositories. | B | ✅ Holds up |
| [**lemmeknow (identify strings and file contents)**](swanandx-lemmeknow.md) | Rust replacement for pywhat that identifies what a string or file contains, about 33x faster on an 8.7 MB file and 3x on a single string. | C | ✅ Holds up |
| [**YARA-X (Rust rewrite of YARA)**](virustotal-yara-x.md) | VirusTotal's Rust rewrite of YARA; scans faster than libyara in nearly every independent case, but compiles and loads rules several times slower. | A | 🟡 Holds up in part |
| [**haylxon (hxn, headless-Chrome web screenshotter)**](pwnwriter-haylxon.md) | Headless-Chrome screenshot CLI with tab pooling, reported 8x to 14x faster than gowitness, a gap that mostly reflects gowitness's default 3-second delay. | C | 🟡 Holds up in part |
| [**Impacket-RS (Rust rewrite of the Impacket Windows-protocol toolkit)**](nestho-impacket-rs.md) | Single-binary Rust rewrite of Impacket whose README reports 67x to 139x speedups over the Python original, with no benchmark code to back them. | C | 🟡 Holds up in part |
| [**legba (multiprotocol credential bruteforcer)**](evilsocket-legba.md) | Tokio-based credential bruteforcer; its 2023 table shows 1.5x to 4.5x over THC-Hydra on HTTP, MySQL and MSSQL, while the 55x SSH figure most likely reflects sshd throttling Hydra's 16 connections. | C | 🟡 Holds up in part |
| [**Pyscan (Python dependency vulnerability scanner)**](ohaswin-pyscan.md) | A Rust scanner for vulnerable Python dependencies that queries OSV in one batch request and peaks near 50 MB, several times less than pip-audit or Safety, while matching or beating their run time. | C | 🟡 Holds up in part |
| [**Qryon (formerly rust-monorepo-analyzer; static security scanner, against Semgrep)**](bumahkib7-qryon.md) | Rust security scanner compiling Semgrep-style rules to native matchers; its 10x over Semgrep is one unnamed repository with a quarter of the rules. | C | 🟡 Holds up in part |
| [**ripsecrets (pre-commit secret scanner)**](sirwart-ripsecrets.md) | Rust secret scanner for pre-commit hooks built on ripgrep's search libraries; claims 95x over trufflehog from a single 2022 run with unstated versions. | C | 🟡 Holds up in part |
| [**rwalk (web directory scanner)**](cestef-rwalk.md) | Async Rust web path brute-forcer; 3.5x faster than dirsearch, but level with ffuf (2.41 s vs 2.55 s, within error) in its own benchmark. | C | 🟡 Holds up in part |
| [**zff (forensic container format and zffacquire tooling)**](zff-team-zff-rs.md) | Forensic container format with zstd/lz4 chunks; its tool imaged a ~20 GB disk 6.6x faster than ewfacquire in one first-party run, but the published chart is internally inconsistent. | C | 🟡 Holds up in part |
| [**Ares (project_ares, now ciphey in Rust)**](bee-san-ares.md) | Rust rewrite of the Ciphey auto-decoder, claimed to do ~7 decodes per Ciphey decode; no benchmark or inputs are published. | D | 🟡 Holds up in part |
| [**rust_ASC (on-demand APK/DEX decompiler and cross-reference search, against JADX)**](mg1937-rust-asc.md) | Stateless APK decompiler answering one cross-reference or single-class query in about 0.05-0.14 s where JADX takes seconds to minutes, though its largest-app speedups compare different APKs. | D | 🟡 Holds up in part |
| [**RustScan (port scanner that hands open ports to Nmap)**](rustscan-rustscan.md) | Fast TCP connect port discovery that pipes open ports into Nmap; its '65k ports in 3 seconds' and '17 minutes to 19 seconds' claims are unmeasured or GIF-only. | D | 🟡 Holds up in part |
| [**zip-password-finder (ZIP and 7z password recovery)**](agourlay-zip-password-finder.md) | A multi-threaded Rust ZIP/7z password cracker; in its author's own test hashcat on a laptop iGPU found the password twice as fast, at about 10x the hash rate. | C | ❌ Doesn't hold up |
