> **Documentation Snapshot:** Published for **Solix v3.9.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.9.0/docs/spec/toolchain/store/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Local Package Store Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-toolchain/src/`](https://github.com/Jehudme/solix-language/blob/v3.9.0/crates/solix-toolchain/src), [`crates/solix-common/src/`](https://github.com/Jehudme/solix-language/blob/v3.9.0/crates/solix-common/src) |
| **Last Verified** | `2026-12-03` |

## Summary

The local package store subsystem manages persistent on-disk storage under `~/.solix/` (or `$SOLIX_HOME`) for installed Solix library packages, standalone compiled executables, extracted native shared libraries, cryptographic content caches, inventory metadata, and first-run standard library bootstrapping. Rather than scattering build artifacts across per-project directories or requiring network access during offline compilation, the toolchain centralizes all resolved dependencies in a deterministic, profile-aware directory hierarchy that both the compiler's [Dependency Solver](spec--compilation--dependency_system--solver) and runtime dynamic library loaders query directly.

Every artifact entering the store passes through strict structural and cryptographic boundaries. Installed packages are isolated by name, build profile, and semantic version in the [Local Package & Binary Store Layout](spec--toolchain--store--package_store), while an atomic JSON inventory in [Local Package Registry Index (`registry.json`)](spec--toolchain--store--registry) tracks installed records and self-heals from on-disk directories if the manifest is missing or out of sync. To avoid repeatedly decompressing `.slxarc` or `.slxp` ZIP containers on every build, the [Extracted Archive & Native Build Caches](spec--toolchain--store--package_cache) validate archive size, modification timestamps, and FIPS 180-4 digests computed by the [Store & Registry SHA-256 Utilities](spec--toolchain--store--sha256_utils) before reusing cached `.slxb` bytecode and host-platform shared libraries.

> [!NOTE]
> On the first CLI invocation for a given toolchain version, [First-Run Bundled Standard Library Bootstrap](spec--toolchain--store--bundled_bootstrap) automatically materializes and installs the embedded `solixlib` archives into the default package store so standard library imports resolve immediately without manual setup.

## Store Components

| Component | Purpose | Backing Source |
| :--- | :--- | :--- |
| [Local Package & Binary Store Layout](spec--toolchain--store--package_store) | Governs `~/.solix/packages/<name>-<profile>@<version>/`, `~/.solix/bin/`, environment overrides, and ZIP-Slip extraction guards. | [`solver.rs`](https://github.com/Jehudme/solix-language/blob/v3.9.0/crates/solix-common/src/solver.rs), [`pkg.rs`](https://github.com/Jehudme/solix-language/blob/v3.9.0/crates/solix-toolchain/src/commands/pkg.rs) |
| [Extracted Archive & Native Build Caches](spec--toolchain--store--package_cache) | Specifies `PackageCache`, `InMemoryPackageCache`, `FilesystemPackageCache`, `NoopPackageCache`, and `meta.json` sidecar validation. | [`cache.rs`](https://github.com/Jehudme/solix-language/blob/v3.9.0/crates/solix-common/src/cache.rs), [`toolchain/cache.rs`](https://github.com/Jehudme/solix-language/blob/v3.9.0/crates/solix-toolchain/src/cache.rs) |
| [Local Package Registry Index (`registry.json`)](spec--toolchain--store--registry) | Documents `PackageRegistry`, `PackageRecord`, atomic persistence, self-healing backfill, and `parse_package_spec`. | [`registry.rs`](https://github.com/Jehudme/solix-language/blob/v3.9.0/crates/solix-toolchain/src/registry.rs) |
| [First-Run Bundled Standard Library Bootstrap](spec--toolchain--store--bundled_bootstrap) | Details embedded asset decoding, `.bundled_bootstrapped_v<version>` markers, and `SOLIX_NO_AUTO_BOOTSTRAP` controls. | [`assets.rs`](https://github.com/Jehudme/solix-language/blob/v3.9.0/crates/solix-toolchain/src/assets.rs) |
| [Store & Registry SHA-256 Utilities](spec--toolchain--store--sha256_utils) | Defines the dependency-free `#![forbid(unsafe_code)]` FIPS 180-4 `Sha256Hasher` and streaming `sha256_file` helpers. | [`hash.rs`](https://github.com/Jehudme/solix-language/blob/v3.9.0/crates/solix-common/src/hash.rs) |

---

## References

### Uses / Redirects To
- [Local Package & Binary Store Layout](spec--toolchain--store--package_store) — Specifies directory resolution priority, profile-aware package folders, standalone binary storage, and ZIP-Slip path sanitization.
- [Extracted Archive & Native Build Caches](spec--toolchain--store--package_cache) — Defines the `PackageCache` trait, cache directory resolution, and `CachedPackageMeta` fast-path invalidation rules.
- [Local Package Registry Index (`registry.json`)](spec--toolchain--store--registry) — Details the JSON schema, atomic write protocol, profile fallback ranking, and directory self-healing logic.
- [First-Run Bundled Standard Library Bootstrap](spec--toolchain--store--bundled_bootstrap) — Explains compile-time embedded package materialization, versioned bootstrap markers, and environment overrides.
- [Store & Registry SHA-256 Utilities](spec--toolchain--store--sha256_utils) — Specifies the streaming FIPS 180-4 SHA-256 implementation used across store verification and cache keying.
- [Dependency Solver](spec--compilation--dependency_system--solver) — Consumes the local store layout and `ClientModuleSolver` to resolve compile-time package dependencies.
- [Solixlib Bootstrap](spec--solixlib--packaging--bootstrap) — Documents the standard library consumer side of the bundled archive bootstrap lifecycle.

### Used By / Referenced From
- [Toolchain Index](spec--toolchain--README) — Aggregates the store subsystem alongside CLI commands, tools, and IDE protocol services.
- [Toolchain Architecture](architecture--toolchain) — Integrates the local package store into the end-to-end toolchain architecture monograph.
- [Commands Index](spec--toolchain--commands--README) — Uses the store, registry, and caches during `install`, `uninstall`, `export`, `list`, and `clean` operations.
- [Dependency Solver](spec--compilation--dependency_system--solver) — Scans installed packages under `~/.solix/packages/` during dependency resolution.
