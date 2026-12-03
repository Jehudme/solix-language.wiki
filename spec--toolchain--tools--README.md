> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/toolchain/tools/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Developer Tools Specifications Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-toolchain/src/commands/`](../../../../../crates/solix-toolchain/src/commands/), [`scripts/docs/build_docs_site.py`](../../../../../scripts/docs/build_docs_site.py) |
| **Last Verified** | `2026-12-03` |

## Summary
Specifies formatting, API documentation extraction, and offline HTML documentation bundling tools.

## Tools

| Tool | Purpose |
| :--- | :--- |
| [Formatter](spec--toolchain--tools--formatter) | Canonical `.slx` formatting rules (`solix fmt` & LSP) |
| [Doc Generator](spec--toolchain--tools--doc_generator) | `///` API docs generator (`solix doc`) |
| [Wiki Generator](spec--toolchain--tools--wiki_generator) | Offline HTML bundle (`solix wiki`) |

---

## References

### Uses / Redirects To
- [Source Formatter Engine](spec--toolchain--tools--formatter) — Formats Solix `.slx` source files deterministically (4-space indentation, brace spacing, `
- [API Documentation Extractor (`solix doc`)](spec--toolchain--tools--doc_generator) — Parses project `.slx` files and `///` doc comments into browsable HTML or Markdown API ref
- [Offline HTML Portal Generator (`build_docs_site.py`)](spec--toolchain--tools--wiki_generator) — Compiles `docs/README.md`, `docs/guide/`, `docs/architecture/` (including Language and Too
- [Language Architecture](architecture--language) — Language docs highlighted in portal.
- [Docs Site CI Builder](spec--cicd--publishing--docs_site_builder) — CI staging integration.

### Used By / Referenced From
- [Toolchain Index](spec--toolchain--README) — Parent toolchain domain.
- [Fmt Command](spec--toolchain--commands--fmt) — CLI wrapper.
- [Doc Command](spec--toolchain--commands--doc) — CLI wrapper.
- [Wiki Command](spec--toolchain--commands--wiki) — CLI wrapper.
