> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/solixlib/net/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Networking Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | [`libraries/solixlib/src/net/`](../../../../../libraries/solixlib/src/net/) |
| **Last Verified** | `2026-12-03` |

## Summary
HTTP/1.1 client (`http://`, chunked responses), TCP listener/stream, UDP datagram sockets, and `NetworkException` (`E0333`) (`solix.net`).

## Module Types

| Spec | Description |
| :--- | :--- |
| [http_client](spec--solixlib--net--http_client) | `HttpClient` & `HttpResponse` supporting chunked/content-length bodies (`E0333` on `https://` without TLS). |
| [tcp_listener](spec--solixlib--net--tcp_listener) | Bound TCP server listener (`E0333`). |
| [tcp_stream](spec--solixlib--net--tcp_stream) | Connected TCP bidirectional socket stream (`E0333`). |
| [udp_socket](spec--solixlib--net--udp_socket) | Connectionless UDP datagram socket (`E0333`). |
| [network_exception](spec--solixlib--net--network_exception) | `NetworkException` raised across socket/HTTP failures. |

---

## References

### Uses / Redirects To
- [http_client](spec--solixlib--net--http_client) — `HttpClient` & `HttpResponse` supporting chunked/content-length bodies (`E0333` on `h
- [tcp_listener](spec--solixlib--net--tcp_listener) — Bound TCP server listener (`E0333`).
- [tcp_stream](spec--solixlib--net--tcp_stream) — Connected TCP bidirectional socket stream (`E0333`).
- [udp_socket](spec--solixlib--net--udp_socket) — Connectionless UDP datagram socket (`E0333`).
- [network_exception](spec--solixlib--net--network_exception) — `NetworkException` raised across socket/HTTP failures.
- [Packaging Native Companion](spec--solixlib--packaging--native_companion) — Native `__native_solixlib` backing boundary.

### Used By / Referenced From
- [Solixlib Index](spec--solixlib--README) — Parent stdlib tree.
