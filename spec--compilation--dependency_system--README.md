> **Documentation Snapshot:** Published for **Solix v3.11.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.11.0/docs/spec/compilation/dependency_system/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Dependency System Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-common/src/solver.rs`](https://github.com/Jehudme/solix-language/blob/v3.11.0/crates/solix-common/src/solver.rs), [`crates/solix-common/src/hash.rs`](https://github.com/Jehudme/solix-language/blob/v3.11.0/crates/solix-common/src/hash.rs), [`crates/solix-common/src/cache.rs`](https://github.com/Jehudme/solix-language/blob/v3.11.0/crates/solix-common/src/cache.rs) |
| **Last Verified** | `2026-12-03` |

## Summary

The Solix dependency system governs how external package requirements are declared, resolved across semantic versions and build profiles, cached on disk, and cryptographically authenticated before compilation or execution proceeds. Rather than relying on mutable global search paths or unverified archive extraction, Solix models every dependency as a structured `DependencyRequirement` carrying a canonical package name, an optional build profile, a minimum compatible `PackageVersion`, an optional SHA-256 digest pin, and an explicit re-export visibility (`private` or `public`). This model ensures that transitive dependency graphs remain deterministic, profile-isolated, and tamper-evident across both local developer builds and automated CI pipelines.

During compilation, [Dependency Resolution Phase](spec--compilation--pipeline--dependency_resolution) reads direct requirements from `manifest.yaml` and CLI `--deps` arguments, then drives a pluggable `ModuleSolver` implementation in breadth-first order to locate compatible packages and expand unbroken `public` transitive chains. Installed packages reside side-by-side in profile- and version-qualified directories managed by the [Package Store](spec--toolchain--store--package_store), allowing multiple major versions or build profiles (`debug`, `release`, `test`) to coexist without collision. For hermetic compiler testing, an in-memory solver mirrors the exact same SemVer and digest-matching contract without touching the host filesystem.

Every resolved bytecode container (`.slxb`) and host-platform native shared library (`.so`, `.dylib`, `.dll`) is guarded by a self-contained, `#![forbid(unsafe_code)]` FIPS 180-4 SHA-256 engine. The compiler pins the resolved 64-character hex digest into dynamic dependency metadata and encodes 16-character content-addressed prefixes into [SLXB Symbols](spec--compilation--outputs--slxb_symbols) so the runtime loader can reject substituted or corrupted artifacts at load time.

> [!NOTE]
> Use the navigation table below to inspect the formal [Requirement Syntax](spec--compilation--dependency_system--requirement_syntax) grammar, the [Package Solver](spec--compilation--dependency_system--solver) resolution and caching mechanics, or the [Checksum Verification](spec--compilation--dependency_system--checksum_verification) cryptographic guarantees.

## Dependency Components

| Component | Focus | Link |
| :--- | :--- | :--- |
| **Requirement Syntax** | Version constraints, `#profile`, `#sha256` digest pinning, `:public`/`:private` visibility, and `manifest.yaml` tables | [requirement_syntax.md](spec--compilation--dependency_system--requirement_syntax) |
| **Package Solver** | `ModuleSolver` trait, `ClientModuleSolver`, `InMemoryModuleSolver`, `PackageCache`, and graph ordering | [solver.md](spec--compilation--dependency_system--solver) |
| **Checksum Verification** | FIPS 180-4 SHA-256 hashing, `.slxb` and native library digest authentication, and `--no-verify` bypass | [checksum_verification.md](spec--compilation--dependency_system--checksum_verification) |

---

## References

### Uses / Redirects To
- [Requirement Syntax](spec--compilation--dependency_system--requirement_syntax) — Specifies `DependencyRequirement` string parsing, `PackageVersion` constraints, and `manifest.yaml` dependency tables.
- [Package Solver](spec--compilation--dependency_system--solver) — Defines the `ModuleSolver` trait, `ClientModuleSolver` and `InMemoryModuleSolver` ordering, and `PackageCache` validation.
- [Checksum Verification](spec--compilation--dependency_system--checksum_verification) — Details the FIPS 180-4 SHA-256 implementation, `.slxb` and native library digest checks, and `--no-verify` behavior.

### Used By / Referenced From
- [Compilation Index](spec--compilation--README) — Parent compilation specification index that groups the dependency system alongside pipeline phases, outputs, and diagnostics.
- [Dependency Resolution Phase](spec--compilation--pipeline--dependency_resolution) — Invokes `ModuleSolver` during compiler Phase 1 to resolve direct and transitive packages.
- [Package Store](spec--toolchain--store--package_store) — Defines the on-disk `~/.solix/packages/` directory layout scanned by `ClientModuleSolver`.
