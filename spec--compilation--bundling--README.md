> **Documentation Snapshot:** Published for **Solix v3.10.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.10.0/docs/spec/compilation/bundling/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Project Bundling & Packaging Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-toolchain/src/commands/build.rs`](https://github.com/Jehudme/solix-language/blob/v3.10.0/crates/solix-toolchain/src/commands/build.rs), [`crates/solix-toolchain/assets/scripts/solix_build.py`](https://github.com/Jehudme/solix-language/blob/v3.10.0/crates/solix-toolchain/assets/scripts/solix_build.py), [`crates/solix-common/src/project.rs`](https://github.com/Jehudme/solix-language/blob/v3.10.0/crates/solix-common/src/project.rs) |
| **Last Verified** | `2026-12-03` |

## Summary

The Project Bundling subsystem governs how Solix transforms a project directory containing `manifest.yaml`, `.slx` source trees, optional native Rust or C/C++ subprojects under `natives/`, and static assets under `resources/` into a self-contained, verifiable `.slxp` distribution archive. Rather than treating bytecode compilation and native library distribution as separate manual steps, the [Project Builder](spec--compilation--bundling--project_builder) orchestrates a deterministic multi-phase pipeline that isolates build caches under `build/.cache/`, rebuilds staging trees from scratch on every invocation, and binds compiled bytecode together with platform-indexed native shared libraries and cryptographic integrity metadata.

Because Solix applications frequently pair portable VM bytecode with platform-specific FFI bindings, the bundling layer separates portable compilation from target-specific native compilation. [Native Builders](spec--compilation--bundling--native_builders) auto-detects `Cargo.toml` and `CMakeLists.txt` subprojects, enforces shared-library emission conventions, and routes compilation through the [Cross-Compilation & Container Matrix](spec--compilation--bundling--cross_compilation) using Docker `cross`, `dockcross`, and OSXCross containers—or composable Zig and `cargo-xwin` toolchains in the Python build engine. Static assets follow a parallel path through [Packaged Resources & `res://` URI Model](spec--compilation--bundling--resource_staging), which stages `resources/` into the archive and enforces Zip-Slip path sanitization during extraction.

> [!NOTE]
> For CLI flag ergonomics, positional arguments, and package-store installation triggers (`--install`, `--check-env`, `--platform`, `--target`), consult the [Toolchain Build Command](spec--toolchain--commands--build). For the underlying project manifest schema consumed by the builder, see the [Manifest Schema](spec--compilation--project_config--manifest_schema).

Once native compilation, resource staging, and Solix bytecode emission finish, the [`.slxp` Package Container Format](spec--compilation--bundling--slxp_container) serializes the staging directory into a deterministic ZIP archive (`build/<profile>/<name>.slxp` and its `.slxarc` mirror). Each archive embeds a pruned single-profile `manifest.yaml`, root `binaries.slxb`, platform-qualified `bin/<target_triple>/` shared libraries with SHA-256 digests, and `resources/`, enabling the runtime loader to verify host compatibility and extract artifacts safely into sidecar caches without re-parsing source trees.

## Bundling Specifications

| Component | Focus | Source Scope |
| :--- | :--- | :--- |
| [Project Builder](spec--compilation--bundling--project_builder) | Multi-phase `solix build` orchestration, `pre_compile`/`post_compile` hooks, `build/.cache/` isolation, and slim manifest generation | `crates/solix-toolchain/src/commands/build.rs`, `solix_build.py` |
| [`.slxp` Package Container Format](spec--compilation--bundling--slxp_container) | Deterministic ZIP layout (`binaries.slxb`, `manifest.yaml`, `bin/<triple>/`, `resources/`), compression presets, and sidecar extraction cache | `crates/solix-common/src/project.rs` |
| [Native Builders](spec--compilation--bundling--native_builders) | Cargo (`solix-ffi`) and CMake (`solix::ffi`) auto-detection, `SOLIX_NATIVE_BUILD` injection, and shared-library staging | `crates/solix-toolchain/src/commands/build.rs` |
| [Packaged Resources & `res://` URI Model](spec--compilation--bundling--resource_staging) | `resources/` staging, `validate_archive_relative_path` Zip-Slip protection, `SOLIX_RESOURCE_ROOT`, and `res://` resolution | `crates/solix-common/src/project.rs`, `Resource.slx`, `fs_path.rs` |
| [Cross-Compilation & Container Matrix](spec--compilation--bundling--cross_compilation) | `--platform` and `--target` triple expansion, Docker `cross`/`dockcross`/`osxcross` containers, `Cross.toml` merging, and Zig toolchains | `crates/solix-toolchain/src/commands/build.rs`, `project.rs`, `solix_build.py` |

## References

### Uses / Redirects To
- [Project Builder (`solix build` Phase 0–6 Orchestrator)](spec--compilation--bundling--project_builder) — Specifies the end-to-end declarative build lifecycle, hook environment variables, dependency native staging, and cache isolation under `build/.cache/`.
- [`.slxp` Package Container Format](spec--compilation--bundling--slxp_container) — Defines the deterministic ZIP structure, pruned `manifest.yaml` serialization, SHA-256 verification, and sidecar cache extraction rules.
- [Native Cargo (`solix-ffi`) & CMake (`solix::ffi`) Auto-Detection](spec--compilation--bundling--native_builders) — Documents how native subprojects under `natives/` are discovered, compiled with local FFI source patching, and staged into `bin/<triple>/`.
- [Packaged Resources & `res://` URI Model](spec--compilation--bundling--resource_staging) — Details how `resources/` trees are filtered, validated against Zip-Slip traversal, and resolved at runtime via `SOLIX_RESOURCE_ROOT` and `res://`.
- [Cross-Compilation & Container Matrix](spec--compilation--bundling--cross_compilation) — Explains platform token expansion, Docker `cross`/`dockcross` container mapping, OSXCross Darwin image provisioning, and Zig CMake toolchains.
- [Manifest Schema](spec--compilation--project_config--manifest_schema) — Defines the `manifest.yaml` configuration, profile, dependency, and native target fields consumed by the bundling pipeline.

### Used By / Referenced From
- [Compilation Index](spec--compilation--README) — Routes compilation readers to the bundling subsystem for packaging, native builds, and cross-compilation contracts.
- [Toolchain Build Command](spec--toolchain--commands--build) — Delegates CLI build execution semantics, container orchestration, and `.slxp` packaging details to this subsystem.
- [Native Rust Guide](guide--11_native_rust) — Provides a developer-facing walkthrough of Cargo native plugins built by this subsystem.
- [Native C Guide](guide--12_native_c) — Provides a developer-facing walkthrough of CMake native plugins built by this subsystem.
