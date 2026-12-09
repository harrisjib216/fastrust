# Scientific data formats (HDF5, NetCDF)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md)</sub>

**The default:** The HDF5 C library (libhdf5) through hdf5-rust, h5py or netCDF4.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**zarrs (Zarr V3 in Rust, and its zarr-python codec pipeline)**](zarrs-zarrs.md) | A Rust implementation of Zarr V3 whose tools read a 2 GB array 2x to 4.5x and round-trip it 5x to 9x faster than zarr-python, with a drop-in codec pipeline that brings part of that to zarr-python. | A | ✅ Holds up |
| [**hidefix (concurrent HDF5/NetCDF4 reader)**](gauteh-hidefix.md) | A thread-safe HDF5/NetCDF4 reader that indexes chunks once; about 1.7x native HDF5 sequentially and about 26x with 8 concurrent reader threads. | C | ✅ Holds up |
| [**@niivue/zarrita-rs (drop-in zarrita.js with Rust/WebAssembly chunk decoding in worker pools)**](niivue-zarrita-rs.md) | zarrita.js with chunk decoding moved to Rust/WebAssembly workers: a sharded zstd volume reads in 96 ms instead of 177 ms in the one case the README measures. | D | ✅ Holds up |
| [**WFDB-x Rust implementation (wfdbx, PhysioNet WFDB reader/writer)**](alphanumericslab-wfdb-x.md) | Rust WFDB library from WFDB-x reads ECG records 2.0-6.9x faster than PhysioNet's C library thanks to block reading, but is slower than C at writing records and reading annotations. | A | 🟡 Holds up in part |
| [**WfmOxide (Rust oscilloscope .wfm parser for Python, PyPI: wfm-oxide)**](sgavrl-wfmoxide.md) | A Rust oscilloscope waveform parser 5-7x faster than Python parsers, partly by decoding channels in parallel; only the Rigol 1000Z row is scripted. | C | 🟡 Holds up in part |
