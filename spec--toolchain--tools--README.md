> **Documentation Snapshot:** Published for **Solix v3.10.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.10.0/docs/spec/toolchain/tools/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Developer Tools Specifications Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-lsp/src/formatter.rs`](https://github.com/Jehudme/solix-language/blob/v3.10.0/crates/solix-lsp/src/formatter.rs), [`crates/solix-toolchain/src/commands/fmt.rs`](https://github.com/Jehudme/solix-language/blob/v3.10.0/crates/solix-toolchain/src/commands/fmt.rs), [`crates/solix-toolchain/src/commands/doc.rs`](https://github.com/Jehudme/solix-language/blob/v3.10.0/crates/solix-toolchain/src/commands/doc.rs), [`crates/solix-toolchain/src/commands/wiki.rs`](https://github.com/Jehudme/solix-language/blob/v3.10.0/crates/solix-toolchain/src/commands/wiki.rs), [`scripts/docs/build_docs_site.py`](https://github.com/Jehudme/solix-language/blob/v3.10.0/scripts/docs/build_docs_site.py) |
| **Last Verified** | `2026-12-03` |

## Summary

The Developer Tools subsystem specifies the three standalone engines that power source formatting, API documentation extraction, and offline HTML portal generation across the Solix toolchain. Unlike build and execution commands that must run full semantic binding, bytecode emission, and virtual machine initialization, these engines operate directly on raw `.slx` source text, resilient parser ASTs, or repository Markdown documents so they remain fast, deterministic, and usable even on incomplete workspaces.

Each tool engine is decoupled from its command-line wrapper so multiple surfaces share a single canonical implementation. The [Source Formatter Engine](spec--toolchain--tools--formatter) (`solix_lsp::formatter`) enforces 4-space indentation, comment preservation, and operator spacing identically for both [`solix fmt`](spec--toolchain--commands--fmt) and the [LSP Formatting Integration](spec--toolchain--services--lsp--formatter_integration). Similarly, the [API Documentation Extractor](spec--toolchain--tools--doc_generator) backs [`solix doc`](spec--toolchain--commands--doc) by invoking the compiler's lexer and resilient parser to extract `///` and `/* ... */` doc comments into standalone HTML or Markdown references without requiring downstream linking.

> [!NOTE]
> For how these standalone tools integrate into the broader `#![forbid(unsafe_code)]` toolchain workspace, consult the [Toolchain Architecture](architecture--toolchain). For how the compiled offline documentation portal is packed into the `solix` binary and materialized on disk at runtime, see [Embedded Assets](spec--toolchain--cli--embedded_assets).

Documentation distribution is completed by the [Offline HTML Portal Generator](spec--toolchain--tools--wiki_generator) (`scripts/docs/build_docs_site.py`), which compiles user-facing Markdown from `docs/README.md`, `docs/guide/`, `docs/architecture/`, and `docs/spec/` (excluding repository-internal `docs/guidelines/`) into a zero-server static HTML portal with client-side search (`assets/search_index.js`) served by [`solix wiki`](spec--toolchain--commands--wiki).

## Developer Tools Catalog

| Tool Engine | Primary Consumers | Source Implementation | Specification |
| :--- | :--- | :--- | :--- |
| **Source Formatter Engine** | [`solix fmt`](spec--toolchain--commands--fmt), LSP `textDocument/formatting` & `textDocument/rangeFormatting` | [`crates/solix-lsp/src/formatter.rs`](https://github.com/Jehudme/solix-language/blob/v3.10.0/crates/solix-lsp/src/formatter.rs), [`crates/solix-toolchain/src/commands/fmt.rs`](https://github.com/Jehudme/solix-language/blob/v3.10.0/crates/solix-toolchain/src/commands/fmt.rs) | [formatter.md](spec--toolchain--tools--formatter) |
| **API Documentation Extractor** | [`solix doc`](spec--toolchain--commands--doc), `--api-dir` portal integration | [`crates/solix-toolchain/src/commands/doc.rs`](https://github.com/Jehudme/solix-language/blob/v3.10.0/crates/solix-toolchain/src/commands/doc.rs) | [doc_generator.md](spec--toolchain--tools--doc_generator) |
| **Offline HTML Portal Generator** | [`solix wiki`](spec--toolchain--commands--wiki), `build.rs` asset staging | [`scripts/docs/build_docs_site.py`](https://github.com/Jehudme/solix-language/blob/v3.10.0/scripts/docs/build_docs_site.py), [`crates/solix-toolchain/src/commands/wiki.rs`](https://github.com/Jehudme/solix-language/blob/v3.10.0/crates/solix-toolchain/src/commands/wiki.rs) | [wiki_generator.md](spec--toolchain--tools--wiki_generator) |

---

## References

### Uses / Redirects To
- [Source Formatter Engine](spec--toolchain--tools--formatter) — Specifies the comment-preserving lexical scanner, 4-space indentation rules, operator spacing, and LSP/CLI formatting contracts.
- [API Documentation Extractor](spec--toolchain--tools--doc_generator) — Specifies manifest source discovery, resilient AST extraction, `///` and `/* ... */` tag parsing, and HTML/Markdown output generation.
- [Offline HTML Portal Generator](spec--toolchain--tools--wiki_generator) — Specifies static HTML rendering for `guide/`, `architecture/`, and `spec/`, offline `search_index.js` generation, and `file://` launch behavior.
- [Toolchain Architecture](architecture--toolchain) — Provides the domain-level overview of how formatting, documentation, and IDE services fit into the `solix` toolchain.
- [Docs Site CI Builder](spec--cicd--publishing--docs_site_builder) — Documents how CI workflows invoke `build_docs_site.py` when staging release binaries.

### Used By / Referenced From
- [Toolchain Index](spec--toolchain--README) — Parent toolchain specification index that routes readers to the Developer Tools subsystem.
- [`solix fmt`](spec--toolchain--commands--fmt) — CLI command specification that delegates source formatting to the Source Formatter Engine.
- [`solix doc`](spec--toolchain--commands--doc) — CLI command specification that delegates API extraction and rendering to the API Documentation Extractor.
- [`solix wiki`](spec--toolchain--commands--wiki) — CLI command specification that serves and exports the portal built by the Offline HTML Portal Generator.
- [LSP Formatting Integration](spec--toolchain--services--lsp--formatter_integration) — Editor service specification that exposes the Source Formatter Engine over LSP.
