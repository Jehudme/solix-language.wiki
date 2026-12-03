> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/bundling/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Project Bundling & Packaging Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-toolchain/src/commands/build.rs`](../../../../../crates/solix-toolchain/src/commands/build.rs), [`crates/solix-common/src/project.rs`](../../../../../crates/solix-common/src/project.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Specifies end-to-end project building, `.slxp` ZIP containers, `res://` asset staging, Cargo/CMake native companion bridges, and Docker cross-compilation.

## Bundling Specifications

| Component | Focus |
| :--- | :--- |
| [Project Builder](spec--compilation--bundling--project_builder) | Phases 0–6 orchestration & `build/.cache/` isolation |
| [SLXP Container](spec--compilation--bundling--slxp_container) | ZIP layout: `binaries.slxb`, `bin/<triple>/`, `resources/` & slim `manifest.yaml` |
| [Resource Staging](spec--compilation--bundling--resource_staging) | Zip-Slip checks & `res://` resolution |
| [Native Builders](spec--compilation--bundling--native_builders) | Cargo & CMake auto-detection & checksums |
| [Cross Compilation](spec--compilation--bundling--cross_compilation) | Platform expansion & Docker images |

---

## References

### Uses / Redirects To
- [Project Builder (`solix build` Phase 0–6 Orchestrator)](spec--compilation--bundling--project_builder) — Executes isolated profile builds across Phases 0–6: pre-flight environment/Docker checks, 
- [`.slxp` Package Container Format](spec--compilation--bundling--slxp_container) — Standard ZIP archive bundling root `binaries.slxb`, pruned active-profile `manifest.yaml`,
- [Packaged Resources & `res://` URI Model](spec--compilation--bundling--resource_staging) — Copies project `resources/` into `.slxp`, enforcing Zip-Slip traversal protection and serv
- [Native Cargo (`solix-ffi`) & CMake (`solix::ffi`) Auto-Detection](spec--compilation--bundling--native_builders) — Detects `Cargo.toml` or `CMakeLists.txt` native subprojects under `natives/`, enforces `__
- [Cross-Compilation & Container Matrix](spec--compilation--bundling--cross_compilation) — Expands `--platform` specifiers (`linux`, `macos`, `windows`, `all`, `host`, explicit targ

### Used By / Referenced From
- [Compilation Index](spec--compilation--README) — Parent compilation domain.
- [Toolchain Build Command](spec--toolchain--commands--build) — CLI wrapper.
- [Native Rust Guide](guide--11_native_rust) — Cargo native plugin walkthrough.
- [Native C Guide](guide--12_native_c) — CMake native plugin walkthrough.
