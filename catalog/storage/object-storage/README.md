# S3-compatible object storage

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md)</sub>

**The default:** MinIO.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**arroyo (crash-resumable Parquet streaming to S3, Rust, PyPI: arroyo-python)**](4thel00z-arroyo-python.md) | Crash-resumable Parquet streaming to S3 that writes about 1.7-2x faster than pyarrow's S3FileSystem and reads slower than obstore. | A | ✅ Holds up |
| [**asanypath (async pathlib-style API over S3, Azure, GCS, HTTP, SFTP and FTP, with a Rust/reqwest transport)**](axiscommunications-asanypath.md) | One async path API across cloud stores with a Rust HTTP/SFTP transport; level with or slightly ahead of reused SDK clients, with bigger S3 wins against handicapped baselines. | C | 🟡 Holds up in part |
| [**croit ceph-rust (FlashStore OSD, librustyrados, librustyrbd)**](croit-ceph-rust.md) | Clean-room Rust rewrite of the Ceph OSD and RADOS/RBD clients that drops into Ceph clusters; about 1.5x BlueStore throughput on NVMe in vendor tests. | C | 🟡 Holds up in part |
| [**Garage (geo-distributed S3-compatible object store)**](git-deuxfleurs-fr-deuxfleurs-garage.md) | A lightweight geo-distributed S3 server; its 2022 self-study beat MinIO on tiny-object inserts and cross-site latency but trailed it on throughput. | C | 🟡 Holds up in part |
| [**RustFS (S3-compatible object storage in Rust)**](rustfs-rustfs.md) | Apache-licensed S3-compatible object store in Rust; one migration report shows ~2x MinIO's PUT throughput but 2.7-3.2x slower small-object reads. | C | 🟡 Holds up in part |
