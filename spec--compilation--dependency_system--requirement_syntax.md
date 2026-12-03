> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/dependency_system/requirement_syntax.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Dependency Requirement Syntax

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-common/src/solver.rs`](../../../../../crates/solix-common/src/solver.rs), [`crates/solix-common/src/project.rs`](../../../../../crates/solix-common/src/project.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Defines structured YAML dependency entries and CLI `--deps` requirement strings supporting version constraints, profile selection, SHA-256 pins, and visibility.

## CLI & YAML Requirement Forms

* **YAML Table Form (`manifest.yaml`):**
  ```yaml
  dependencies:
    helper_pkg:
      version: "^1.2.0"
      profile: "release"
      visibility: "public"
  ```
* **CLI Specifier Syntax (`DependencyRequirement`):** `<name>@<version>[#<profile>][#sha256:<hex>][:<public|private>]`
  * Defaults to `"release"` profile and `private` visibility when omitted.

---

## References

### Uses / Redirects To
- [Dependency System Index](spec--compilation--dependency_system--README) — Parent dependency group.
- [Package Solver](spec--compilation--dependency_system--solver) — Resolves parsed requirement structs.
- [Visibility Rules](spec--compilation--project_config--visibility_rules) — Transitive export behavior.

### Used By / Referenced From
- [Dependency System Index](spec--compilation--dependency_system--README) — Parent group.
- [Toolchain Add Command](spec--toolchain--commands--add) — Parses dependency specifiers.
- [Toolchain Compile Command](spec--toolchain--commands--compile) — Parses `--deps` inputs.
