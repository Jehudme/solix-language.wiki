> **Documentation Snapshot:** Published for **Solix v1.6.3** ([repository source](https://github.com/Jehudme/solix-language/blob/v1.6.3/docs/spec/libraries/solixlib/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Solix Standard Library Specification (`solixlib`)

The standard library specifications cover every module family shipped inside `solixlib`:

- [`string.md`](spec--libraries--solixlib--string) — `String`, `StringBuilder`, UTF-8 manipulation, and formatting
- [`list.md`](spec--libraries--solixlib--list) — Generic resizable `List<T>` dynamic array container
- [`map.md`](spec--libraries--solixlib--map) — Generic hash-bucket `Map<K, V>` associative container
- [`set.md`](spec--libraries--solixlib--set) — Generic hash-based `Set<T>` unique element set
- [`streams.md`](spec--libraries--solixlib--streams) — Abstract streams, byte streams, and memory buffers
- [`filesystem.md`](spec--libraries--solixlib--filesystem) — `File`, `Directory`, `Path`, and filesystem operations
- [`crypto.md`](spec--libraries--solixlib--crypto) — Cryptographic hashes (SHA-256, MD5) and secure random numbers
- [`time.md`](spec--libraries--solixlib--time) — Timestamps, duration, clock intervals, and calendar dates
- [`math.md`](spec--libraries--solixlib--math) — Trigonometric functions, exponentials, roots, and constants
- [`console.md`](spec--libraries--solixlib--console) — Console I/O, terminal styling, color formatting
- [`environment.md`](spec--libraries--solixlib--environment) — Environment variables, command line arguments, and process info
- [`exceptions.md`](spec--libraries--solixlib--exceptions) — Standard exception hierarchy, stack traces, and unwinding
- [`linear_collections.md`](spec--libraries--solixlib--linear_collections) — Stack, Queue, Deque, and linear buffers
- [`collections_core.md`](spec--libraries--solixlib--collections_core) — Collection interfaces, iterators, and enumeration contracts
- [`primitives.md`](spec--libraries--solixlib--primitives) — Primitive boxing wrappers, parsing, and bit-level inspection
- [`resource.md`](spec--libraries--solixlib--resource) — Embedded asset extraction from `.slxarc` containers
- [`scaffolding.md`](spec--libraries--solixlib--scaffolding) — Project templates, boilerplate scaffolding, and test harnesses
- [`json.md`](spec--libraries--solixlib--json) — Structured JSON parsing and JSON pointer queries
- [`net.md`](spec--libraries--solixlib--net) — Cross-platform TCP/UDP sockets and HTTP client
- [`compress.md`](spec--libraries--solixlib--compress) — Gzip, Zlib, and Deflate buffer compression engines
- [`vm.md`](spec--libraries--solixlib--vm) — VM telemetry, memory inspection, and cycle collector controls
