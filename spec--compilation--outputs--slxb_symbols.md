> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/outputs/slxb_symbols.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Content-Addressed Symbol & External Name Schema

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-common/src/bytecode/symbols.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Canonical `pkg::Symbol`, `@`-prefixed synthetic names (`@ctor`, `@dtor`, `@init`, `@lambda`, `@op`), and `<pkg>#<sha256_16>::<Symbol>(<params>)` external relocation descriptors.

## Format Contract
* Canonical `pkg::Symbol`, `@`-prefixed synthetic names (`@ctor`, `@dtor`, `@init`, `@lambda`, `@op`), and `<pkg>#<sha256_16>::<Symbol>(<params>)` external relocation descriptors.

---

## References

### Uses / Redirects To
- [Outputs Index](spec--compilation--outputs--README) — Parent outputs group.
- [Runtime VM ISA](spec--runtime--execution--isa) — Encoded bytecode instruction words.

### Used By / Referenced From
- [Outputs Index](spec--compilation--outputs--README) — Parent outputs group.
- [Runtime Binary Loader](spec--runtime--loader--binary_loader) — Consumes emitted formats.
