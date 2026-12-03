> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/solixlib/system/process.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix.system` — Process

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | [`libraries/solixlib/src/system/Process.slx`](../../../../../libraries/solixlib/src/system/Process.slx) |
| **Last Verified** | `2026-12-03` |

## Summary
Spawns child OS processes returning `ProcessResult`.

> [!NOTE]
> **Package:** `package solix.system;` | **Declarations:** class `Process`
> **Implementation Boundary:** Native-backed via `private static native` -> `__native_solixlib` (`solixlib_native`).

## Exported Public Signatures (Excerpt)
- `void add_argument(string argument_text)`
- `void add_argument(String argument_object)`
- `void start()`
- `int32 wait_for_exit()`
- `String get_stdout()`
- `String get_stderr()`
- `bool kill()`
- `ProcessResult execute()`
- `static ProcessResult run(string command_text)`
- `static ProcessResult run(String command_object)`
- `static ProcessResult run(String command_object, List<String> arguments)`

---

## References

### Uses / Redirects To
- [System Index](spec--solixlib--system--README) — Parent module category.
- [Native Companion](spec--solixlib--packaging--native_companion) — `__native_solixlib` FFI boundary.

### Used By / Referenced From
- [System Index](spec--solixlib--system--README) — Parent module category.
