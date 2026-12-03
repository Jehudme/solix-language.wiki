> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/toolchain/store/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Local Package Store Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-toolchain/src/`](../../../../../crates/solix-toolchain/src/) |
| **Last Verified** | `2026-12-03` |

## Summary
Specifies local `~/.solix/` storage for installed packages, standalone binaries, extraction caches, digest helpers, `registry.json`, and embedded stdlib bootstrap.

## Store Components

| Component | Purpose |
| :--- | :--- |
| [Package Store](spec--toolchain--store--package_store) | Directory hierarchy (`~/.solix/packages/` & `~/.solix/bin/`) |
| [Package Cache](spec--toolchain--store--package_cache) | SHA-256 keyed sidecar extraction caches |
| [SHA-256 Utils](spec--toolchain--store--sha256_utils) | Streaming digest helpers |
| [Local Registry](spec--toolchain--store--registry) | `registry.json` inventory metadata |
| [Bundled Bootstrap](spec--toolchain--store--bundled_bootstrap) | Automatic first-run `solixlib` extraction |

---

## References

### Uses / Redirects To
- [Local Package & Binary Store Layout](spec--toolchain--store--package_store) — Manages `~/.solix/packages/<name>-<profile>@<version>/` package installations and `~/.soli
- [Extracted Archive & Native Build Caches](spec--toolchain--store--package_cache) — Maintains `InMemoryPackageCache`, `FilesystemPackageCache`, and `NoopPackageCache` keyed b
- [Store & Registry SHA-256 Utilities](spec--toolchain--store--sha256_utils) — Provides streaming SHA-256 hashing (`sha256_bytes`, `sha256_file`, `sha256_hex`) for verif
- [Local Package Registry Index (`registry.json`)](spec--toolchain--store--registry) — Tracks installed package/binary entries, versions, target kinds, profiles, timestamps, and
- [First-Run Bundled Standard Library Bootstrap](spec--toolchain--store--bundled_bootstrap) — Automatically installs embedded bundled `solixlib` archives matching the running toolchain
- [Dependency Solver](spec--compilation--dependency_system--solver) — Queries local store packages.
- [Solixlib Bootstrap](spec--solixlib--packaging--bootstrap) — Bundled stdlib archive consumer.

### Used By / Referenced From
- [Toolchain Index](spec--toolchain--README) — Parent toolchain domain.
- [Dependency Solver](spec--compilation--dependency_system--solver) — Scans installed packages.
- [Commands Index](spec--toolchain--commands--README) — `install`/`uninstall`/`export`/`list`/`clean` target store.
