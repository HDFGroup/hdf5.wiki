# 18 January 2024

## Agenda
* Discuss how the chunk cache discussion went
* Library changes, etc.

## Notes

# 11 January 2024

## Agenda

* Discuss https://github.com/HDFGroup/hdf5/pull/3927
* Determine 2024 / 1.14.4 priorities
* Quincey's warnhist improvements
* John Mainzer has a question about chunk cache documentation
* Elena Pourmal wants to discuss behavior when a compressed buffer is bigger after "compression"
* We need an updated guide for updating across major/minor releases
* Always need to reclaim vlen memory, even when using strings?

## Notes
### Citing HDF5
* Tentative okay on #3927, but we should look into how other software does things. Is this the way people will do this in the future?
* Do we have a DOI for HDF5? That should be a thing we add.
### Priorities
* Unicode
* MinGW (especially w/ MSYS2 - AND DOCUMENT AND TEST)
* Update to handle recent MPI session changes
* Support modern C and ML/DL data types (float16, bool, complex, etc.)
### Behavior when a buffer is bigger after "compression"
* Existing behavior: Larger buffer is written out as "compressed"
* Responsibility lies with filter
* Need to fix the zlib deflate filter (Elena will file a bug report, may also affect szip)
### Changes to bin/warnhist
* Now can produce warning density and has more options
### Chunk cache documentation?
* Read the source, Luke
* Rob Matzke may have an old document (location?)
* John wants to discuss creating a more flexible chunk cache that can support sparse data better (will be in Champaign T/W next week)
### Version updating
* Version on web has dead links, is out of date
### Vlen string cleanup
* h5py not doing a great job at cleaning up after itself, has a memory leak
* h5py needs updating to avoid the leak
* Is h5py doing the right thing with new-style references? <-- New-style references in general probably need better documentation