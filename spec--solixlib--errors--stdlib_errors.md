> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/solixlib/errors/stdlib_errors.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Standard Library Error Codes (`E0330`–`E0334`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | [`libraries/solixlib/natives/solixlib_native/`](../../../../../libraries/solixlib/natives/solixlib_native/) |
| **Last Verified** | `2026-12-03` |

## Summary
Normative catalog of structured `[E0330]`–`[E0334]` diagnostic codes embedded in Solixlib exceptions.

| Code | Category | Module | Condition | Remediation |
| :--- | :--- | :--- | :--- | :--- |
| **`E0330`** | `ReadOnlyArchivePath` | `solix.io.File` | Attempted write/mutation on read-only `mount://` packaged archive resource. | Write outputs to a host filesystem path rather than `mount://`. |
| **`E0331`** | `InvalidFormatString` | `solix.core.String::format` (`string_prim.rs`) | Malformed `{...}` placeholder, invalid index, or unexpected format specifier. | Balance `{}` placeholders and supply matching format argument indices. |
| **`E0332`** | `JsonParseError` | `solix.json.JsonValue` (`json_bridge.rs`) | Null input or invalid JSON token/syntax during parsing (`JsonException`). | Validate JSON text before calling `JsonValue::parse` and catch `JsonException`. |
| **`E0333`** | `NetworkError` | `solix.net` (`HttpClient`, `Tcp*`, `UdpSocket`) | Null/empty URL, unsupported `https://` TLS scheme, socket bind/connect failure, or empty HTTP response (`NetworkException`). | Verify `http://` URL, host address, open port, and wrap socket I/O in `try`/`catch (NetworkException)`. |
| **`E0334`** | `CompressionError` | `solix.compress` (`Gzip`, `Zlib`, `Deflate`) | Corrupt or truncated compressed payload during decompression (`CompressionException`). | Match codec (`Gzip`/`Zlib`/`Deflate`) to input bytes and handle `CompressionException`. |

---

## References

### Uses / Redirects To
- [Errors Index](spec--solixlib--errors--README) — Parent errors group.
- [Core Exceptions](spec--solixlib--core--exceptions) — Thrown exception hierarchy.

### Used By / Referenced From
- [Errors Index](spec--solixlib--errors--README) — Parent errors group.
- [File Spec](spec--solixlib--io--file) — Emits `E0330`.
- [String Spec](spec--solixlib--core--string) — Emits `E0331`.
- [JsonValue Spec](spec--solixlib--json--json_value) — Emits `E0332`.
- [HttpClient Spec](spec--solixlib--net--http_client) — Emits `E0333`.
- [Gzip Spec](spec--solixlib--compress--gzip) — Emits `E0334`.
