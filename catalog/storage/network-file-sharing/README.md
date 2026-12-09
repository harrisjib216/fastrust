# Network file sharing clients (SMB, NFS)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Storage](../README.md)</sub>

**The default:** The OS built-in SMB client (kernel mount), or the smb crate.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**smb2 (pure-Rust SMB2/3 client)**](vdavid-smb2.md) | Pipelined pure-Rust SMB2/3 client; on one QNAP NAS it beat the native macOS SMB client by 1.3x to 5.1x in most operations and the smb crate by 3x to 8x. | C | ✅ Holds up |
