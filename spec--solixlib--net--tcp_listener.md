> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/solixlib/net/tcp_listener.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix.net` — Tcp Listener

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | [`libraries/solixlib/src/net/TcpListener.slx`](../../../../../libraries/solixlib/src/net/TcpListener.slx) |
| **Last Verified** | `2026-12-03` |

## Summary
Bound TCP server listener (`E0333`).

> [!NOTE]
> **Package:** `package solix.net;` | **Declarations:** class `TcpListener`
> **Implementation Boundary:** Native-backed via `private static native` -> `__native_solixlib` (`solixlib_native`).

## Exported Public Signatures (Excerpt)
- `static TcpListener bind(string host_port)`
- `static TcpListener bind(String host_port)`
- `TcpStream accept()`
- `void close()`

---

## References

### Uses / Redirects To
- [Net Index](spec--solixlib--net--README) — Parent module category.
- [Native Companion](spec--solixlib--packaging--native_companion) — `__native_solixlib` FFI boundary.
- [Stdlib Errors](spec--solixlib--errors--stdlib_errors) — `E0330`–`E0334` structured error codes.

### Used By / Referenced From
- [Net Index](spec--solixlib--net--README) — Parent module category.
