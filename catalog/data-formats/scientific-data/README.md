# Scientific data formats (HDF5, NetCDF)

<sub>[fastrust](../../../README.md) › [Catalog](../../README.md) › [Data formats](../README.md)</sub>

**The default:** The HDF5 C library (libhdf5) through hdf5-rust, h5py or netCDF4.

| Entry | What it is | Tier | Verdict |
|---|---|:-:|---|
| [**hidefix (concurrent HDF5/NetCDF4 reader)**](gauteh-hidefix.md) | A thread-safe HDF5/NetCDF4 reader that indexes chunks once; about 1.7x native HDF5 sequentially and about 26x with 8 concurrent reader threads. | C | ✅ Holds up |
