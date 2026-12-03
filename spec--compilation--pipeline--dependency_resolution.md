> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/pipeline/dependency_resolution.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Dependency Resolution Phase (`DependencyResolutionPhase`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-compilation/src/phases/dependency.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Resolves declared package dependencies via `ModuleSolver`, enforces `private`/`public` `visible_packages` rules (`E0327`), rejects AST-less library `.slxb` dependencies (`E0325`), and loads pre-parsed dependency APIs (`SLXAST01`).

## Phase Contract
* Resolves declared package dependencies via `ModuleSolver`, enforces `private`/`public` `visible_packages` rules (`E0327`), rejects AST-less library `.slxb` dependencies (`E0325`), and loads pre-parsed dependency APIs (`SLXAST01`).

---

## References

### Uses / Redirects To
- [Pipeline Index](spec--compilation--pipeline--README) — Parent compiler pipeline.
- [Dependency Solver](spec--compilation--dependency_system--solver) — SemVer resolution engine.
- [SLXAST Metadata](spec--compilation--outputs--slxast_metadata) — Extracted library APIs.
- [Import Statement](spec--language--statements--declarations--import) — Import bindings resolved.
- [Extern Import Statement](spec--language--statements--declarations--extern_import) — Explicit external imports.
- [Binder Errors](spec--compilation--diagnostics--binder_errors) — `E0232`, `E0325`, `E0327` diagnostics.

### Used By / Referenced From
- [Pipeline Index](spec--compilation--pipeline--README) — Phase 1.
- [LSP Workspace](spec--toolchain--services--lsp--workspace) — Uses resolved dependencies for IDE completion.
