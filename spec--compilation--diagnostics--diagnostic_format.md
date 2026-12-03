> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/diagnostics/diagnostic_format.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Diagnostic Representation & Display Hygiene

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/diagnostics/mod.rs`](../../../../../crates/solix-compilation/src/diagnostics/mod.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Defines the unified `CompilationDiagnostic` wrapper, `miette` labeled source spans, remediation help hints, and the ban on Rust `{:?}` formatting in user-facing error text.

> [!IMPORTANT]
> User-facing error templates and builders **MUST** render human-readable `Display` text without leaking Rust `{:?}` debug structures or obsolete manifest filenames (`verify_docs.py` Section 7).

---

## References

### Uses / Redirects To
- [Diagnostics Index](spec--compilation--diagnostics--README) — Parent diagnostics group.
- [Spans & Tokens](spec--compilation--inputs--spans_and_tokens) — Labeled source spans.

### Used By / Referenced From
- [Diagnostics Index](spec--compilation--diagnostics--README) — Parent diagnostics group.
