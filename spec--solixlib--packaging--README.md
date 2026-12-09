> **Documentation Snapshot:** Published for **Solix v3.8.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.8.0/docs/spec/solixlib/packaging/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Solixlib Packaging Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | [`libraries/solixlib/manifest.yaml`](https://github.com/Jehudme/solix-language/blob/v3.8.0/libraries/solixlib/manifest.yaml), [`libraries/solixlib/natives/solixlib_native/Cargo.toml`](https://github.com/Jehudme/solix-language/blob/v3.8.0/libraries/solixlib/natives/solixlib_native/Cargo.toml), [`crates/solix-toolchain/src/assets.rs`](https://github.com/Jehudme/solix-language/blob/v3.8.0/crates/solix-toolchain/src/assets.rs) |
| **Last Verified** | `2026-12-03` |

## Summary

The Solixlib packaging subsystem defines how the Solix standard library is declared as a buildable library package, compiled alongside its Rust native companion crate, and materialized offline into user workspaces. Rather than embedding standard-library classes as special-case compiler builtins, Solix builds `libraries/solixlib/` through the same declarative `manifest.yaml` and `.slxarc`/`.slxp` archive pipeline used by third-party packages, preserving full `SLXAST01` type metadata so downstream projects compile against prebuilt bytecode without redistributing `.slx` sources.

To bridge managed Solix bytecode with operating-system interfaces, codecs, and cryptography, the packaging layer pairs `solixlib` with a standalone Cargo workspace at [`libraries/solixlib/natives/solixlib_native/`](https://github.com/Jehudme/solix-language/blob/v3.8.0/libraries/solixlib/natives/solixlib_native). When the `solix` CLI toolchain initializes a local package registry, its embedded-asset bootstrapper unpacks the prebuilt `solix-release@2.3.0` archive into `~/.solix/packages/` automatically, ensuring zero-network first-run builds while allowing air-gapped or freestanding `--no-std` workflows to opt out cleanly.

> [!NOTE]
> Archive container mechanics, native builder invocation, and the toolchain-side store layout are governed by sibling specifications in [Bundling Index](spec--compilation--bundling--README) and [Package Store Index](spec--toolchain--store--README).

## Packaging Specifications

| Component | Focus | Specification |
| :--- | :--- | :--- |
| **Package & Manifest Layout** | `libraries/solixlib/manifest.yaml` profiles (`release`, `debug`, `test`), `kind: library` invariants, `src/lib.slx`, and staged `.slxp`/`.slxarc` contents. | [Solixlib Package & Root Manifest Layout](spec--solixlib--packaging--layout) |
| **Native Companion Crate** | Standalone `solixlib_native` Cargo `cdylib`/`rlib` crate, `Cross.toml` multi-target builds, `SolixCValue` ABI, and `solix_register_natives`. | [Native Companion Library (`__native_solixlib`)](spec--solixlib--packaging--native_companion) |
| **Toolchain Store Bootstrap** | Build-time archive embedding, target stripping, six-step package resolution, and `.bundled_bootstrapped_v<ver>` offline extraction. | [Toolchain Store Auto-Bootstrap](spec--solixlib--packaging--bootstrap) |

---

## References

### Uses / Redirects To
- [Solixlib Package & Root Manifest Layout](spec--solixlib--packaging--layout) — Specifies `manifest.yaml` profiles, `TargetKind::Library` overrides, `src/lib.slx`, and staged archive contents.
- [Native Companion Library (`__native_solixlib`)](spec--solixlib--packaging--native_companion) — Specifies the `solixlib_native` Rust crate, cross-compilation targets, `SolixCValue` / `SolixVmContext` ABI, and native registration.
- [Toolchain Store Auto-Bootstrap](spec--solixlib--packaging--bootstrap) — Specifies offline `solix.slxarc` embedding, resolution priority, and `~/.solix/packages/` materialization.
- [Target Kinds](spec--compilation--project_config--target_kinds) — Defines `kind: library` compiler defaults (`embed_ast: true`, `strip_dead_code: false`).
- [Bundling Index](spec--compilation--bundling--README) — Documents `.slxp` and `.slxarc` container assembly and resource staging.
- [FFI Index](spec--runtime--ffi--README) — Documents runtime `SharedLibraryLoader` verification and C-ABI dispatch.
- [Bundled Bootstrap](spec--toolchain--store--bundled_bootstrap) — Documents `crates/solix-toolchain/src/assets.rs` store extraction mechanics.

### Used By / Referenced From
- [Solixlib Index](spec--solixlib--README) — Parent standard-library index routing packaging and native-bridge readers here.
- [Solixlib Architecture](architecture--solixlib) — Architectural monograph delegating formal packaging contracts to this category.
- [Library Builder CI](spec--cicd--publishing--library_builder) — CI workflow that compiles universal multi-platform `solix` archives from these packaging rules.
