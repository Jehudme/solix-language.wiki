> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/solixlib/packaging/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Solixlib Packaging Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | [`libraries/solixlib/manifest.yaml`](../../../../../libraries/solixlib/manifest.yaml) |
| **Last Verified** | `2026-12-03` |

## Summary
Specifies how `solixlib` is built, bundled with its Rust native companion, and bootstrapped into `~/.solix/packages/`.

## Packaging Specs

- [Solixlib Package & Root Manifest Layout](spec--solixlib--packaging--layout) — Defines `libraries/solixlib/` declarative `manifest.yaml` (`kind: library`, `embed_ast: true`, `Solix::version()`), bundled `.slxp` distribution archive, and multi-target `bin/<triple>/` native packaging.
- [Native Companion Library (`__native_solixlib`)](spec--solixlib--packaging--native_companion) — Rust Cargo `cdylib` (`solix-ffi`) implementing OS, filesystem, string formatting, JSON parsing, compression, crypto, networking, and clock `native` callbacks bound into `solixlib`.
- [Toolchain Store Auto-Bootstrap](spec--solixlib--packaging--bootstrap) — Extracts the matching bundled `solixlib-<profile>@<version>.slxp` artifact into `~/.solix/packages/` on first CLI launch unless suppressed via `--no-std`.

---

## References

### Uses / Redirects To
- [Solixlib Package & Root Manifest Layout](spec--solixlib--packaging--layout) — Defines `libraries/solixlib/` declarative `manifest.yaml` (`kind: library`, `embed_ast: tr
- [Native Companion Library (`__native_solixlib`)](spec--solixlib--packaging--native_companion) — Rust Cargo `cdylib` (`solix-ffi`) implementing OS, filesystem, string formatting, JSON par
- [Toolchain Store Auto-Bootstrap](spec--solixlib--packaging--bootstrap) — Extracts the matching bundled `solixlib-<profile>@<version>.slxp` artifact into `~/.solix/
- [Target Kinds](spec--compilation--project_config--target_kinds) — Library target kind.
- [Bundling Index](spec--compilation--bundling--README) — `.slxp` archive construction.
- [FFI Index](spec--runtime--ffi--README) — Native C-ABI dispatch.
- [Bundled Bootstrap](spec--toolchain--store--bundled_bootstrap) — Toolchain extraction driver.

### Used By / Referenced From
- [Solixlib Index](spec--solixlib--README) — Parent stdlib index.
- [Library Builder CI](spec--cicd--publishing--library_builder) — Builds universal multi-platform `solixlib` archives.
