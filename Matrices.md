Purpose: distinguishing between **safe because serialized** and **safe because truly concurrent**

**Legend**

- **U** = unsupported / not a contract
- **S** = supported, but serialized by the library
- **C** = supported with true overlap
- **CF** = conditionally concurrent; requires explicit prerequisites and otherwise must fall back to **S**
- **O** = orthogonal process-scope feature, not part of the in-process thread contract

## User-facing Phase 0 matrix

Scope | Preconditions | Phase 0 contract | Promotion target
-- | -- | -- | --
Any API on a non-threadsafe build | More than one app thread may enter HDF5 | U | none
Any sequentially valid API on a threadsafe build | HDF5_ENABLE_THREADSAFE build | S | per-row below
H5close() / library shutdown | Any HDF5-using thread may still run | U | stay U
Same physical file reopened independently | Separate opens of same physical file/path | U | stay U by default
Distinct physical files, read/read | Independent file IDs; no shared mutable helper objects | S | C early
Shared file ID, distinct objects, read/read | Same open handle graph; safe stack | S | CF early
Same dataset, disjoint simple hyperslabs, read/read | Native VOL, safe VFD/filters, no type conversion, no vlen, no app callbacks | S | CF early
Shared H5P/H5S/H5T objects, read-only | No concurrent mutation | S | C later
Same H5P/H5S/H5T object mutated while another op may use it | Any concurrent mutation | U | stay U unless redesign
Distinct physical files, write/write | Independent file IDs | S | C late
Shared file, different datasets, write/write | Disjointness not assumed by default | S | CF late
Same dataset, disjoint chunk write/write | Only when explicitly supported | S | CF late
Same dataset, overlapping write/write | Same chunk or overlapping logical region | S | stay S
Same object lifetime race | One thread may close while another uses same ID | U | stay U