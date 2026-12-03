> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/bundling/cross_compilation.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Cross-Compilation & Container Matrix

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-toolchain/src/commands/build.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Expands `--platform` specifiers (`linux`, `macos`, `windows`, `all`, `host`, explicit target triples) via Docker `cross`, `dockcross`, and `osxcross` (`APPLE_DARWIN_CROSS_IMAGE`) containers (`docker: true` default).

## Packaging Contract
* Expands `--platform` specifiers (`linux`, `macos`, `windows`, `all`, `host`, explicit target triples) via Docker `cross`, `dockcross`, and `osxcross` (`APPLE_DARWIN_CROSS_IMAGE`) containers (`docker: true` default).

---

## References

### Uses / Redirects To
- [Bundling Index](spec--compilation--bundling--README) — Parent bundling group.
- [Manifest Schema](spec--compilation--project_config--manifest_schema) — Project build directives.

### Used By / Referenced From
- [Bundling Index](spec--compilation--bundling--README) — Parent bundling group.
