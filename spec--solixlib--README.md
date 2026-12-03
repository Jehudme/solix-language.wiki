> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/solixlib/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Solixlib Standard Library Specifications Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | [`libraries/solixlib/`](../../../../libraries/solixlib/) |
| **Last Verified** | `2026-12-03` |

## Summary
Organizes package layout, core types, generic collections, I/O streams, JSON, compression, crypto, math, networking, system controls, time, and stdlib error diagnostics.

## Standard Library Domains

| Domain | Package Prefix | Link |
| :--- | :--- | :--- |
| **Packaging & Companion** | Root `solixlib` + `__native_solixlib` | [packaging/README.md](spec--solixlib--packaging--README) |
| **Core** | `solix.core` | [core/README.md](spec--solixlib--core--README) |
| **Collections** | `solix.collections` | [collections/README.md](spec--solixlib--collections--README) |
| **I/O & Streams** | `solix.io` | [io/README.md](spec--solixlib--io--README) |
| **JSON** | `solix.json` | [json/README.md](spec--solixlib--json--README) |
| **Compression** | `solix.compress` | [compress/README.md](spec--solixlib--compress--README) |
| **Cryptography & Encodings** | `solix.crypto` | [crypto/README.md](spec--solixlib--crypto--README) |
| **Mathematics & PRNG** | `solix.math` | [math/README.md](spec--solixlib--math--README) |
| **Networking** | `solix.net` | [net/README.md](spec--solixlib--net--README) |
| **System & VM Control** | `solix.system` | [system/README.md](spec--solixlib--system--README) |
| **Time & Clocks** | `solix.time` | [time/README.md](spec--solixlib--time--README) |
| **Stdlib Errors** | `E0330`–`E0334` | [errors/README.md](spec--solixlib--errors--README) |

---

## References

### Uses / Redirects To
- [Packaging Index](spec--solixlib--packaging--README) — Manifest layout, `solixlib_native` & bootstrap.
- [Core Index](spec--solixlib--core--README) — `String`, `Optional`, `Result`, interfaces & exceptions.
- [Collections Index](spec--solixlib--collections--README) — 16 generic collections & algorithms.
- [IO Index](spec--solixlib--io--README) — Console, files, directories, resources & streams.
- [JSON Index](spec--solixlib--json--README) — JSON parser, objects & arrays.
- [Compress Index](spec--solixlib--compress--README) — Gzip, Zlib & Deflate codecs.
- [Crypto Index](spec--solixlib--crypto--README) — Hashing, Base64 & Hex codecs.
- [Math Index](spec--solixlib--math--README) — Transcendental math & Random PRNG.
- [Net Index](spec--solixlib--net--README) — HTTP, TCP & UDP sockets.
- [System Index](spec--solixlib--system--README) — Environment, Process, System Console & VM.
- [Time Index](spec--solixlib--time--README) — DateTime, Duration, Instant & Stopwatch.
- [Errors Index](spec--solixlib--errors--README) — `E0330`–`E0334` stdlib error catalog.

### Used By / Referenced From
- [Solixlib Architecture](architecture--solixlib) — Parent domain architecture.
- [Specifications Hub](spec--README) — Top-level specifications tree.
- [Packaging Index](spec--solixlib--packaging--README) — Member group.
- [Core Index](spec--solixlib--core--README) — Member group.
- [Collections Index](spec--solixlib--collections--README) — Member group.
- [IO Index](spec--solixlib--io--README) — Member group.
- [JSON Index](spec--solixlib--json--README) — Member group.
- [Compress Index](spec--solixlib--compress--README) — Member group.
- [Crypto Index](spec--solixlib--crypto--README) — Member group.
- [Math Index](spec--solixlib--math--README) — Member group.
- [Net Index](spec--solixlib--net--README) — Member group.
- [System Index](spec--solixlib--system--README) — Member group.
- [Time Index](spec--solixlib--time--README) — Member group.
- [Errors Index](spec--solixlib--errors--README) — Member group.
