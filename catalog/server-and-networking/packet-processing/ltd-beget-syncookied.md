# syncookied (netmap SYN-cookie responder)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Server and networking](../README.md) › [Packet parsing, capture and eBPF](README.md)</sub>

**Tier D** (directional only) · 🟡 Holds up in part · Open source · `Rust (with a C kernel module, tcpsecrets)` · `GPL-2.0` · 🔴 abandoned

> Kernel-bypass (netmap) box that answers SYN floods with the protected server's own SYN cookies; 12.65 Mpps on 12 cores in 2016, about twice the cited kernel rate, now unmaintained.

| | |
|---|---|
| **Beats** | The Linux kernel's own SYN cookies (net.ipv4.tcp_syncookies) answering the flood on the protected server |
| **Claimed result** | syncookied under a 12.65 Mpps SYN flood on 12 cores of a Xeon E5-2680v3 ("12 ядер процессора Intel Xeon E5-2680v3 могут обрабатывать 10 гигабит трафика syn/ack/data флуда"), against 6M packets/s cited for the vanilla kernel after Eric Dumazet's fixes, about 2x (derived from page data); the first syncookied version reached 5M on 16 cores, and prebuilding reply packets from a template gained about 30% |
| **Workload** | SYN flood of minimum-size packets against a protected IP, answered with kernel-compatible SYN cookies by a separate netmap box on Intel X520/X710 NICs |
| **Metric** | packets per second answered |
| **Hardware** | Intel Xeon E5-2680v3 (12 cores used), Intel X520 and X710 10GbE NICs |
| **OS** | Linux with netmap |
| **Measured** | 2016-09 |
| **Last commit** | 2017-05-29 |
| **Platforms** | Linux x86_64 with netmap-patched NIC drivers; AVX (or SSE3) for the SHA-1 cookie hash |
| **Install** | Build from source with cargo build --release after installing netmap and libpcap; install the tcpsecrets kernel module on each protected server |
| **Links** | [repository](https://github.com/LTD-Beget/syncookied) · [documentation](https://habr.com/ru/companies/beget/articles/301892/) · [benchmark](https://habr.com/ru/companies/beget/articles/301892/) |

## Verdict

Beget's 2016 write-up reports syncookied answering a 12.65 Mpps SYN flood on 12 cores of a Xeon E5-2680v3 through netmap, about twice the 6M packets per second it cites for a vanilla kernel after Eric Dumazet's listener fixes (derived from page data). The kernel number is quoted from a mailing-list post on other hardware, not measured side by side, and its own first version managed only 5M on 16 cores. The design idea still stands, but the tool has had no commits since May 2017 and the kernel now offers the same bypass in XDP, with bpf_tcp_raw_gen_syncookie helpers and an in-tree XDP SYN-proxy example.

**Why tier D:** First-party blog post and README; the throughput is a single figure (the README's graph is an image) and the kernel figure is second-hand, with no shared test setup.

## Use it when

- Studying how to offload SYN-cookie generation to a separate box without breaking connections when protection is switched off.

## Skip it when

- You need maintained SYN-flood protection: an XDP SYN proxy (bpf_tcp_raw_gen_syncookie_ipv4/ipv6) keeps the work in the kernel on the same host.
- Your NIC or kernel lacks netmap drivers; the generic netmap driver still goes through the kernel stack.

## How it is fast

Packets never enter the kernel network stack: netmap maps the NIC rings into the process, one thread per queue reads SYNs and writes SYN-ACKs back to the wire, replies are copied from a prebuilt packet template, per-thread copies of the configuration avoid locks, and the cookie is computed with an AVX SHA-1 using the secret and timestamp exported from the protected host's kernel by the tcpsecrets module, so the server accepts the final ACK as if it had sent the cookie itself.

## What it costs

- Needs a dedicated box, netmap drivers, routing changes and a kernel module on every protected server.
- Busy-polls the NIC, so idle CPU load is non-zero.

## Problems with the evidence

- The 6M kernel figure is cited from a kernel mailing-list post, not measured by Beget on the same machine.
- Only SYN-reply throughput is reported; latency and the cost on the protected server are not.
- The kernel's SYN handling has changed a great deal since 2016 (lockless listeners, XDP and BPF SYN-cookie helpers).

## Evidence

<details>
<summary>7 quotes from the sources, checked 2026-12-09</summary>

> Технология Syncookie выносится из ядра операционной системы на отдельный сервер.
>
> — [habr.com/ru/companies/beget/articles/301892/](https://habr.com/ru/companies/beget/articles/301892/)

> В первой реализации мы добились производительности 5М пакетов на 16 ядрах, примерно в это же время сотрудник Google Eric Dumazet написал в рассылку ядра о том, что все починил и ему удалось заставить ванильное ядро обрабатывать 6М пакетов.
>
> — [habr.com/ru/companies/beget/articles/301892/](https://habr.com/ru/companies/beget/articles/301892/)

> Выигрыш производительности составил порядка 30%.
>
> — [habr.com/ru/companies/beget/articles/301892/](https://habr.com/ru/companies/beget/articles/301892/)

> Фактически 12 ядер процессора Intel Xeon E5-2680v3 могут обрабатывать 10 гигабит трафика syn/ack/data флуда.
>
> — [habr.com/ru/companies/beget/articles/301892/](https://habr.com/ru/companies/beget/articles/301892/)

> syncookied under 12.65 Mpps syn flood attack utilizing 12 cores of Xeon E5-2680v3:
>
> — [github.com/LTD-Beget/syncookied/blob/c9c524dee07d591247e75e50839fe1…](https://github.com/LTD-Beget/syncookied/blob/c9c524dee07d591247e75e50839fe13026a5d76e/README.md)

> It can achieve better performance under SYN flood attacks thanks to kernel bypass (netmap).
>
> — [github.com/LTD-Beget/syncookied/blob/c9c524dee07d591247e75e50839fe1…](https://github.com/LTD-Beget/syncookied/blob/c9c524dee07d591247e75e50839fe13026a5d76e/README.md)

> value = bpf_tcp_raw_gen_syncookie_ipv4(hdr->ipv4, hdr->tcp,
>
> — [github.com/torvalds/linux/blob/b83b037f934ea2bca81cc159e11e6814bb43…](https://github.com/torvalds/linux/blob/b83b037f934ea2bca81cc159e11e6814bb435ac7/tools/testing/selftests/bpf/progs/xdp_synproxy_kern.c)

</details>
