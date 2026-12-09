> **Documentation Snapshot:** Published for **Solix v3.8.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.8.0/docs/spec/solixlib/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Solixlib Standard Library Specifications Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | [`libraries/solixlib/`](https://github.com/Jehudme/solix-language/blob/v3.8.0/libraries/solixlib) |
| **Last Verified** | `2026-12-03` |

## Summary

The Solix standard library (`solixlib`) provides the managed and host-native runtime substrate for general-purpose Solix applications. Authored as package `solix` (`version: "2.3.0"`, `kind: library`) under [`libraries/solixlib/manifest.yaml`](https://github.com/Jehudme/solix-language/blob/v3.8.0/libraries/solixlib/manifest.yaml), the library organizes its public API across ten namespaces—`solix.core`, `solix.collections`, `solix.io`, `solix.json`, `solix.compress`, `solix.crypto`, `solix.math`, `solix.net`, `solix.system`, and `solix.time`—while delegating operating-system descriptors, codecs, cryptography, networking, and scalar intrinsics to its dedicated Rust companion crate `solixlib_native` (`__native_solixlib`).

Unlike toolchains that hardcode standard-library symbols inside compiler internals, `solixlib` compiles through Solix's declarative package manifest and `.slxarc`/`.slxp` archive pipeline. Library profiles enforce `embed_ast: true` and `strip_dead_code: false` so every public generic class, interface, and exception survives into `binaries.slxb` alongside serialized `SLXAST01` metadata, while the CLI toolchain embeds the compiled `solix.slxarc` archive for offline first-run materialization into `~/.solix/packages/`.

Memory safety and deterministic resource cleanup across `solixlib` rest on Automatic Reference Counting (ARC) invariants reinforced at every container and OS wrapper boundary. Linked structures use `weak` back-pointers and iterative `~ClassName()` destructors to avoid reference cycles, array-backed collections clear vacated slots immediately, and OS handle wrappers close native descriptors deterministically on destruction.

> [!NOTE]
> Projects that pass `--no-std` (or `--no-default-deps`) to `solix new` omit `solixlib` entirely and compile freestanding binaries backed solely by language primitives and the eight runtime-embedded builtins. For the end-to-end architectural treatise, see the [Solixlib Architecture](architecture--solixlib).

## Standard Library Domains

| Domain | Package Prefix | Description | Specification |
| :--- | :--- | :--- | :--- |
| **Packaging & Companion** | `solix` + `solixlib_native` | Root manifest layout, `solixlib_native` C-ABI companion crate, and offline store bootstrap. | [Packaging Index](spec--solixlib--packaging--README) |
| **Core** | `solix.core` | Primitive utilities, immutable UTF-8 `String`, `StringBuilder`, `Optional<T>`, `Result<T, E>`, trait interfaces, and the `Exception` hierarchy. | [Core Index](spec--solixlib--core--README) |
| **Collections** | `solix.collections` | Generic container traits, `List<T>`, `LinkedList<T>`, `Deque<T>`, `Queue<T>`, `Stack<T>`, `PriorityQueue<T>`, `CircularBuffer<T>`, `HashMap<K, V>`, `HashSet<T>`, `TreeMap<K, V>`, `TreeSet<T>`, `BitSet`, and `Algorithms`. | [Collections Index](spec--solixlib--collections--README) |
| **I/O & Streams** | `solix.io` | Console, host filesystem (`File`, `Directory`, `Path`), `mount://` resource resolution, and layered byte/text streams. | [I/O Index](spec--solixlib--io--README) |
| **JSON** | `solix.json` | Managed DOM `JsonValue`, JSON Pointer queries, builders (`JsonObject`, `JsonArray`), and `serde_json`-backed parsing and serialization. | [JSON Specification](spec--solixlib--json) |
| **Compression** | `solix.compress` | RFC-compliant `Gzip`, `Zlib`, and `Deflate` buffer codecs over `flate2`. | [Compress Index](spec--solixlib--compress--README) |
| **Cryptography & Encodings** | `solix.crypto` | Cryptographic digest hashing (`Hash`), `Base64`, and `Hex` transport encodings. | [Crypto Index](spec--solixlib--crypto--README) |
| **Mathematics & PRNG** | `solix.math` | Pure bytecode arithmetic, transcendental `Math` intrinsics, and SplitMix64 `Random`. | [Math Index](spec--solixlib--math--README) |
| **Networking** | `solix.net` | Descriptor-backed `TcpListener`, `TcpStream`, `UdpSocket`, `NetworkException`, and HTTP/1.1 `HttpClient`. | [Net Index](spec--solixlib--net--README) |
| **System & VM Control** | `solix.system` | `Environment`, `Process`, `ProcessResult`, system `Console`, and 56-channel `Vm` / `VmMetrics` introspection. | [System Index](spec--solixlib--system--README) |
| **Time & Clocks** | `solix.time` | Calendar `DateTime`, signed nanosecond `Duration`, monotonic `Instant`, and `Stopwatch`. | [Time Index](spec--solixlib--time--README) |
| **Stdlib Errors** | `E0330`–`E0334` | Normative catalog of structured `[E0330]`–`[E0334]` diagnostic codes emitted by `solixlib` and `solixlib_native`. | [Errors Index](spec--solixlib--errors--README) |

---

## References

### Uses / Redirects To
- [Packaging Index](spec--solixlib--packaging--README) — Specifies `libraries/solixlib/manifest.yaml` layout, the `solixlib_native` companion crate, and offline toolchain bootstrap.
- [Core Index](spec--solixlib--core--README) — Documents primitive helpers, `String`, `StringBuilder`, `Optional<T>`, `Result<T, E>`, core traits, and exception classes.
- [Collections Index](spec--solixlib--collections--README) — Documents all generic sequence, associative, bit-level, and algorithmic utilities in `solix.collections`.
- [IO Index](spec--solixlib--io--README) — Documents console I/O, host filesystem facades, `mount://` protections, and layered stream classes.
- [JSON Specification](spec--solixlib--json) — Documents `JsonValue` DOM construction, pointer queries, builders, and `JsonException` handling.
- [Compress Index](spec--solixlib--compress--README) — Documents `Gzip`, `Zlib`, and `Deflate` compression and decompression codecs.
- [Crypto Index](spec--solixlib--crypto--README) — Documents cryptographic hashing and `Base64` / `Hex` encoding utilities.
- [Math Index](spec--solixlib--math--README) — Documents `Math` constants, transcendental functions, and the `Random` PRNG.
- [Net Index](spec--solixlib--net--README) — Documents `TcpListener`, `TcpStream`, `UdpSocket`, `HttpClient`, and `NetworkException`.
- [System Index](spec--solixlib--system--README) — Documents `Environment`, `Process`, `ProcessResult`, `Console`, `Vm`, and `VmMetrics`.
- [Synchronization Specification](spec--solixlib--sync) — Documents `Channel<T>`, `ThreadPool`, `Semaphore`, `Barrier`, `Once`, and `OnceLock<T>` in `solix.sync`.
- [Time Index](spec--solixlib--time--README) — Documents `DateTime`, `Duration`, `Instant`, and `Stopwatch`.
- [Errors Index](spec--solixlib--errors--README) — Documents structured `[E0330]`–`[E0334]` standard-library diagnostics and recovery paths.

### Used By / Referenced From
- [Solixlib Architecture](architecture--solixlib) — Parent architecture monograph linking to this specification tree as the authoritative per-module reference.
- [Specifications Hub](spec--README) — Top-level repository specifications index routing standard-library readers to this directory.
- [Packaging Index](spec--solixlib--packaging--README) — Child domain organizing manifest layout, native companion packaging, and bootstrap mechanics.
- [Core Index](spec--solixlib--core--README) — Child domain defining foundational types and exceptions used by all sibling namespaces.
- [Collections Index](spec--solixlib--collections--README) — Child domain providing generic data structures across `solixlib`.
- [IO Index](spec--solixlib--io--README) — Child domain providing filesystem, console, and stream abstractions.
- [JSON Specification](spec--solixlib--json) — Child specification providing structured JSON parsing and serialization.
- [Compress Index](spec--solixlib--compress--README) — Child domain providing RFC compression codecs.
- [Crypto Index](spec--solixlib--crypto--README) — Child domain providing hashing and binary-to-text encodings.
- [Math Index](spec--solixlib--math--README) — Child domain providing numerical constants, intrinsics, and PRNG facilities.
- [Net Index](spec--solixlib--net--README) — Child domain providing socket and HTTP/1.1 networking.
- [System Index](spec--solixlib--system--README) — Child domain providing host process and VM introspection APIs.
- [Synchronization Specification](spec--solixlib--sync) — Child specification providing high-level `solix.sync` concurrency primitives.
- [Time Index](spec--solixlib--time--README) — Child domain providing monotonic and calendar time types.
- [Errors Index](spec--solixlib--errors--README) — Child domain cataloging standard-library diagnostic codes.
