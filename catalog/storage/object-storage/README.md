# S3-compatible object storage

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md)</sub>

**The default:** MinIO.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**croit ceph-rust (FlashStore OSD, librustyrados, librustyrbd)**](croit-ceph-rust.md) | Clean-room Rust rewrite of the Ceph OSD and RADOS/RBD clients that drops into Ceph clusters; about 1.5x BlueStore throughput on NVMe in vendor tests. | C | 🟡 Holds up in part |
| [**Garage (geo-distributed S3-compatible object store)**](git-deuxfleurs-fr-deuxfleurs-garage.md) | A lightweight geo-distributed S3 server; its 2022 self-study beat MinIO on tiny-object inserts and cross-site latency but trailed it on throughput. | C | 🟡 Holds up in part |
| [**RustFS (S3-compatible object storage in Rust)**](rustfs-rustfs.md) | Apache-licensed S3-compatible object store in Rust; one migration report shows ~2x MinIO's PUT throughput but 2.7-3.2x slower small-object reads. | C | 🟡 Holds up in part |
