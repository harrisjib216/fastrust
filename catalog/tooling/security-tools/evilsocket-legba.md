# legba (multiprotocol credential bruteforcer)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Build and tooling](../README.md) › [Security scanning and forensics](README.md)</sub>

**Tier C** (first-party numbers) · 🟡 Holds up in part · Open source · `Rust` · `GPL-3.0` · 🟢 active

> Tokio-based credential bruteforcer; its 2023 table shows 1.5x to 4.5x over THC-Hydra on HTTP, MySQL and MSSQL, while the 55x SSH figure most likely reflects sshd throttling Hydra's 16 connections.

| | |
|---|---|
| **Beats** | THC-Hydra (C), the standard network login bruteforcer, installed from Homebrew (version not stated) |
| **Claimed result** | 1000-password wordlist, correct password last, local test servers on an M1 Max: HTTP basic auth Hydra 7.100s vs legba 1.560s (4.5x faster); WordPress POST login 14.854s vs 5.045s (2.9x faster); SSH 7m29.85s vs 8.150s (55.1x faster, Hydra at 16 tasks vs legba at 10); MySQL 9.819s vs 2.542s (3.8x faster, 4 tasks each); Microsoft SQL 7.609s vs 4.789s (1.5x faster) |
| **Workload** | Guess one account's password from a 1000-entry wordlist (correct entry last) against local HTTP basic auth, WordPress login, SSH, MySQL and MSSQL servers; Hydra mostly at 16 tasks, legba at 10 (4 each for MySQL, 16 each for MSSQL) |
| **Metric** | time |
| **Hardware** | macOS laptop with an Apple M1 Max |
| **OS** | macOS |
| **Toolchain** | legba in release mode; Hydra from the Homebrew formula (versions not stated) |
| **Measured** | 2023-10-30 |
| **Last commit** | 2026-08-15 |
| **Platforms** | Linux, macOS and Windows (precompiled binaries), Homebrew tap, Docker image |
| **Install** | brew install legba, cargo install legba, or the evilsocket/legba Docker image |
| **Links** | [repository](https://github.com/evilsocket/legba) · [documentation](https://legba.evilsocket.net/) · [benchmark](https://github.com/evilsocket/legba/blob/dab974b910d52babc4767d06e093b7b86e259604/docs/benchmark.md) |

## Verdict

The table (first published in October 2023 and carried into the current docs unchanged) shows legba 1.5x to 4.5x faster than Hydra on HTTP basic auth, a WordPress POST login, MySQL and MSSQL, which is plausible for an async client against Hydra's process-per-task model. The headline 55.1x comes from SSH, where Hydra ran 16 tasks and took 7m29.85s while legba ran 10; the author could not explain Hydra's time. sshd's default MaxStartups of 10:30:100 starts refusing unauthenticated connections beyond 10, and Hydra itself warns to use -t 4 against SSH, so that row most likely measures sshd throttling Hydra's extra connections rather than client speed. No Hydra version, scripts or target configuration are given.

**Why tier C:** First-party; the machine (M1 Max laptop), the wordlist size and the task counts are stated, but the tool versions, the target server setups and any scripts are not, and the run dates from 2023.

## Use it when

- Authorized password audits over HTTP forms, databases and other supported protocols where request concurrency, not the target, is the limit
- You want one static binary with YAML recipes and a REST/MCP interface for automation

## Skip it when

- The target rate-limits or throttles connections (sshd MaxStartups, fail2ban, account lockout): the server, not the client, sets the pace
- You need a protocol module only Hydra, Medusa or Ncrack ships

## How it is fast

legba drives many login attempts from one process on the Tokio async runtime and reuses connections where the protocol allows, while Hydra forks a child process per task and does blocking I/O in each.

## What it costs

- GPL-3.0 licensed
- High concurrency makes it easier to trip lockouts and intrusion detection on real targets

## Problems with the evidence

- One run per test from 2023 on a laptop against localhost servers; no Hydra version, server configuration or scripts are published
- Task counts differ (Hydra 16, legba 10) except for MySQL and MSSQL
- The SSH row is unexplained by the author; with OpenSSH's default MaxStartups 10:30:100, connections beyond 10 unauthenticated ones are dropped at random, and Hydra warns to use -t 4 for SSH
- Speed only; detection accuracy and lockout handling are not compared

## Evidence

<details>
<summary>12 quotes from the sources, checked 2026-12-09</summary>

> The benchmark has been executed on a macOS laptop with an M1 Max CPU, using a wordlist of 1000 passwords with the correct one being on the last line. Legba was compiled in release mode, Hydra compiled and installed via [brew formula](https://formulae.brew.sh/formula/hydra).
>
> — [github.com/evilsocket/legba/blob/dab974b910d52babc4767d06e093b7b86e…](https://github.com/evilsocket/legba/blob/dab974b910d52babc4767d06e093b7b86e259604/docs/benchmark.md)

> | HTTP basic auth | 16 | 7.100s | 10 | 1.560s **(🚀 4.5x faster)** |
>
> — [github.com/evilsocket/legba/blob/dab974b910d52babc4767d06e093b7b86e…](https://github.com/evilsocket/legba/blob/dab974b910d52babc4767d06e093b7b86e259604/docs/benchmark.md)

> | HTTP POST login (wordpress) | 16 | 14.854s | 10 | 5.045s **(🚀 2.9x faster)** |
>
> — [github.com/evilsocket/legba/blob/dab974b910d52babc4767d06e093b7b86e…](https://github.com/evilsocket/legba/blob/dab974b910d52babc4767d06e093b7b86e259604/docs/benchmark.md)

> | SSH | 16 | 7m29.85s * | 10 | 8.150s **(🚀 55.1x faster)** |
>
> — [github.com/evilsocket/legba/blob/dab974b910d52babc4767d06e093b7b86e…](https://github.com/evilsocket/legba/blob/dab974b910d52babc4767d06e093b7b86e259604/docs/benchmark.md)

> | MySQL | 4 ** | 9.819s | 4 ** | 2.542s **(🚀 3.8x faster)** |
>
> — [github.com/evilsocket/legba/blob/dab974b910d52babc4767d06e093b7b86e…](https://github.com/evilsocket/legba/blob/dab974b910d52babc4767d06e093b7b86e259604/docs/benchmark.md)

> | Microsoft SQL | 16 | 7.609s | 16 | 4.789s **(🚀 1.5x faster)** |
>
> — [github.com/evilsocket/legba/blob/dab974b910d52babc4767d06e093b7b86e…](https://github.com/evilsocket/legba/blob/dab974b910d52babc4767d06e093b7b86e259604/docs/benchmark.md)

> While this result would suggest a default delay between connection attempts used by Hydra. I've tried to study the source code to find such delay but to my knowledge there's none. For some reason it's simply very slow.
>
> — [github.com/evilsocket/legba/blob/dab974b910d52babc4767d06e093b7b86e…](https://github.com/evilsocket/legba/blob/dab974b910d52babc4767d06e093b7b86e259604/docs/benchmark.md)

> "[WARNING] Many SSH configurations limit the number of parallel "                         "tasks, it is recommended to reduce the tasks: use -t 4\n"
>
> — [github.com/vanhauser-thc/thc-hydra/blob/bcd14dc4b3e0798a52227468a1b…](https://github.com/vanhauser-thc/thc-hydra/blob/bcd14dc4b3e0798a52227468a1b4a646475f891a/hydra.c)

> Specifies the maximum number of concurrent unauthenticated connections to the SSH daemon. Additional connections will be dropped until authentication succeeds or the
>
> — [github.com/openssh/openssh-portable/blob/0b7ebf7749a68badb2ef4f85ee…](https://github.com/openssh/openssh-portable/blob/0b7ebf7749a68badb2ef4f85ee7d645780d9ef2d/sshd_config.5)

> The default is 10:30:100.
>
> — [github.com/openssh/openssh-portable/blob/0b7ebf7749a68badb2ef4f85ee…](https://github.com/openssh/openssh-portable/blob/0b7ebf7749a68badb2ef4f85ee7d645780d9ef2d/sshd_config.5)

> | SSH | 16 | 0% | 7m29.85s * | 10 | 10% | 8.150s **(🚀 55.1x faster)** |
>
> — [github.com/evilsocket/legba/blob/9361ac776d351f01dfbef816f9b4584a12…](https://github.com/evilsocket/legba/blob/9361ac776d351f01dfbef816f9b4584a12ae751b/README.md)

> How to install legba on Linux, macOS, and Windows. Precompiled binaries, Homebrew, building from source, and the official Docker image.
>
> — [github.com/evilsocket/legba/blob/dab974b910d52babc4767d06e093b7b86e…](https://github.com/evilsocket/legba/blob/dab974b910d52babc4767d06e093b7b86e259604/docs/install.md)

</details>
