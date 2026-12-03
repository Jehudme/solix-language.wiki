> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/cicd/verification/ffi_runner.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Native FFI End-to-End Test Runner (`run_ffi_suite.py`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `cicd` |
| **Status** | Normative Reference |
| **Source Scope** | `scripts/tests/run_ffi_suite.py` |
| **Last Verified** | `2026-12-03` |

## Summary
Compiles C (`solix_ffi.h`), C++, and Rust (`solix-ffi`) FFI test targets + examples (`examples/ffi_dual_backend`) and executes cross-ABI validation.

## Gate Contract
* Compiles C (`solix_ffi.h`), C++, and Rust (`solix-ffi`) FFI test targets + examples (`examples/ffi_dual_backend`) and executes cross-ABI validation.

---

## References

### Uses / Redirects To
- [Verification Index](spec--cicd--verification--README) — Parent verification group.

### Used By / Referenced From
- [Verification Index](spec--cicd--verification--README) — Parent verification group.
