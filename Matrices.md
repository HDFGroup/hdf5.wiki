Purpose: distinguishing between **safe because serialized** and **safe because truly concurrent**

** Legend**

- **U** = unsupported / not a contract
- **S** = supported, but serialized by the library
- **C** = supported with true overlap
- **CF** = conditionally concurrent; requires explicit prerequisites and otherwise must fall back to **S**
- **O** = orthogonal process-scope feature, not part of the in-process thread contract