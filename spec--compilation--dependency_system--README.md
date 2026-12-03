> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/dependency_system/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Dependency System Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-common/src/solver.rs`](../../../../../crates/solix-common/src/solver.rs), [`crates/solix-common/src/hash.rs`](../../../../../crates/solix-common/src/hash.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Specifies dependency requirement strings, SemVer compatibility resolution (`ModuleSolver`), and SHA-256 package & native library verification.

## Dependency Components

| Component | Focus | Link |
| :--- | :--- | :--- |
| **Requirement Syntax** | Version constraints, `#profile`, `#sha256` digest pinning & `:public`/`:private` visibility | [requirement_syntax.md](spec--compilation--dependency_system--requirement_syntax) |
| **Package Solver** | `ModuleSolver` trait, `ClientModuleSolver`, `InMemoryModuleSolver` & SemVer matching | [solver.md](spec--compilation--dependency_system--solver) |
| **Checksum Verification** | SHA-256 `.slxp`/native digest authentication & `--no-verify` bypass | [checksum_verification.md](spec--compilation--dependency_system--checksum_verification) |

---

## References

### Uses / Redirects To
- [Requirement Syntax](spec--compilation--dependency_system--requirement_syntax) — Dependency specifier strings & YAML format.
- [Package Solver](spec--compilation--dependency_system--solver) — SemVer solver implementations.
- [Checksum Verification](spec--compilation--dependency_system--checksum_verification) — Cryptographic verification guarantees.

### Used By / Referenced From
- [Compilation Index](spec--compilation--README) — Parent compilation domain.
- [Dependency Resolution Phase](spec--compilation--pipeline--dependency_resolution) — Invokes solver during compilation.
- [Package Store Spec](spec--toolchain--store--package_store) — Physical package layout searched by `ClientModuleSolver`.
