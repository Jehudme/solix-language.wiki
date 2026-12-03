> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/dependency_system/solver.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Package Version Solver (`ModuleSolver`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-common/src/solver.rs`](../../../../../crates/solix-common/src/solver.rs), [`crates/solix-toolchain/src/solver.rs`](../../../../../crates/solix-toolchain/src/solver.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Specifies SemVer `Major.Medium.Minor` compatibility rules and the pluggable `ModuleSolver` trait implemented by `ClientModuleSolver` and `InMemoryModuleSolver`.

> [!IMPORTANT]
> Candidate `Major.Medium.Minor` matches minimum requirement `(maj, med, min)` iff `cand.major == req.major` and `(cand.medium, cand.minor) >= (req.medium, req.minor)`. Multiple incompatible versions remain isolated side-by-side in `~/.solix/packages/<name>-<profile>@<version>/`.

## Solver Implementations
* **`ClientModuleSolver` (`solix-toolchain`):** Scans `~/.solix/packages/`, inspects `.slxp` manifests, validates checksums, and loads dependency `.slxb` containers with cache reuse.
* **`InMemoryModuleSolver` (`solix-common`):** Hermetic in-memory solver used for compiler tests and isolated diagnostics.

---

## References

### Uses / Redirects To
- [Dependency System Index](spec--compilation--dependency_system--README) — Parent dependency group.
- [Package Store](spec--toolchain--store--package_store) — Store directory hierarchy resolved by `ClientModuleSolver`.
- [Checksum Verification](spec--compilation--dependency_system--checksum_verification) — Digest enforcement during resolution.

### Used By / Referenced From
- [Dependency System Index](spec--compilation--dependency_system--README) — Parent group.
- [Dependency Resolution Phase](spec--compilation--pipeline--dependency_resolution) — Compiler Phase 1 caller.
- [Extern Import Statement](spec--language--statements--declarations--extern_import) — External library resolution.
