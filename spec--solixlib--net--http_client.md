> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/solixlib/net/http_client.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix.net` — Http Client

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | [`libraries/solixlib/src/net/HttpClient.slx`](../../../../../libraries/solixlib/src/net/HttpClient.slx) |
| **Last Verified** | `2026-12-03` |

## Summary
`HttpClient` & `HttpResponse` supporting chunked/content-length bodies (`E0333` on `https://` without TLS).

> [!NOTE]
> **Package:** `package solix.net;` | **Declarations:** class `HttpResponse`, class `HttpClient`
> **Implementation Boundary:** Pure Solix implementation.

## Exported Public Signatures (Excerpt)
- `bool is_ok()`
- `String get_header(string header_name)`
- `String get_header(String header_name)`
- `static String get(string url)`
- `static String get(String url)`
- `static HttpResponse get_response(string url)`
- `static HttpResponse get_response(String url)`
- `static HttpResponse post(string url, string body)`
- `static HttpResponse post(String url, String body)`
- `static HttpResponse put(string url, string body)`
- `static HttpResponse put(String url, String body)`
- `static HttpResponse delete(string url)`
- `static HttpResponse delete(String url)`
- `static HttpResponse request(string method, string url)`
- `static HttpResponse request(string method, string url, string body)`
- `static HttpResponse request( String method, String url, String body, HashMap<String, String> custom_headers )`

---

## References

### Uses / Redirects To
- [Net Index](spec--solixlib--net--README) — Parent module category.
- [Native Companion](spec--solixlib--packaging--native_companion) — `__native_solixlib` FFI boundary.
- [Stdlib Errors](spec--solixlib--errors--stdlib_errors) — `E0330`–`E0334` structured error codes.

### Used By / Referenced From
- [Net Index](spec--solixlib--net--README) — Parent module category.
