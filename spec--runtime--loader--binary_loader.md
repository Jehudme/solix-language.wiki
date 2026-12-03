> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/runtime/loader/binary_loader.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Binary Container Loader

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-runtime/src/context.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Deserializes `.slxb` and extracted `.slxp` payloads via checked `BinaryProgram::from_bytes`, interns UTF-8 string constants on `VirtualHeap`, computes single-pass `content_sha256`, and relocates multi-binary class/vtable/function tables (`R0013`, `R0024`).

## Loader Contract
* Deserializes `.slxb` and extracted `.slxp` payloads via checked `BinaryProgram::from_bytes`, interns UTF-8 string constants on `VirtualHeap`, computes single-pass `content_sha256`, and relocates multi-binary class/vtable/function tables (`R0013`, `R0024`).

---

## References

### Uses / Redirects To
- [Loader Index](spec--runtime--loader--README) — Parent loader group.
- [Runtime Traps](spec--runtime--errors--runtime_traps) — `R0008`, `R0013`, `R0020`, `R0023`–`R0025`.
- [SLXB Format](spec--compilation--outputs--slxb_format) — Binary layout decoded.
- [SLXB Symbols](spec--compilation--outputs--slxb_symbols) — Content-addressed symbols.

### Used By / Referenced From
- [Loader Index](spec--runtime--loader--README) — Parent loader group.
