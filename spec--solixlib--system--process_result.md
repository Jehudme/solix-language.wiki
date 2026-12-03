> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/solixlib/system/process_result.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix.system` — Process Result

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | [`libraries/solixlib/src/system/ProcessResult.slx`](../../../../../libraries/solixlib/src/system/ProcessResult.slx) |
| **Last Verified** | `2026-12-03` |

## Summary
Captured exit code, stdout & stderr record.

> [!NOTE]
> **Package:** `package solix.system;` | **Declarations:** class `ProcessResult`
> **Implementation Boundary:** Pure Solix implementation.

## Exported Public Signatures (Excerpt)
- `bool success()`
- `String to_string()`

---

## References

### Uses / Redirects To
- [System Index](spec--solixlib--system--README) — Parent module category.
- [Native Companion](spec--solixlib--packaging--native_companion) — `__native_solixlib` FFI boundary.

### Used By / Referenced From
- [System Index](spec--solixlib--system--README) — Parent module category.
