> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/solixlib/net/udp_socket.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix.net` — Udp Socket

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | [`libraries/solixlib/src/net/UdpSocket.slx`](../../../../../libraries/solixlib/src/net/UdpSocket.slx) |
| **Last Verified** | `2026-12-03` |

## Summary
Connectionless UDP datagram socket (`E0333`).

> [!NOTE]
> **Package:** `package solix.net;` | **Declarations:** class `UdpSocket`
> **Implementation Boundary:** Native-backed via `private static native` -> `__native_solixlib` (`solixlib_native`).

## Exported Public Signatures (Excerpt)
- `static UdpSocket bind(string host_port)`
- `static UdpSocket bind(String host_port)`
- `int32 send_to(int8[] buffer, string target_address)`
- `int32 send_to(int8[] buffer, String target_address)`
- `int8[] recv_from(int32 max_bytes)`
- `bool set_read_timeout(int32 timeout_ms)`
- `bool set_write_timeout(int32 timeout_ms)`
- `void close()`

---

## References

### Uses / Redirects To
- [Net Index](spec--solixlib--net--README) — Parent module category.
- [Native Companion](spec--solixlib--packaging--native_companion) — `__native_solixlib` FFI boundary.
- [Stdlib Errors](spec--solixlib--errors--stdlib_errors) — `E0330`–`E0334` structured error codes.

### Used By / Referenced From
- [Net Index](spec--solixlib--net--README) — Parent module category.
