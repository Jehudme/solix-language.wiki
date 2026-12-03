> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/toolchain/store/package_store.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Local Package & Binary Store Layout

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-common/src/solver.rs, crates/solix-toolchain/src/solver.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Manages `~/.solix/packages/<name>-<profile>@<version>/` package installations and `~/.solix/bin/` standalone compiled `.slxb` executables, honoring `--pkg-dir`, `SOLIX_PKG_DIR`, and `SOLIX_HOME` resolution priority.

## Store Contract
* Manages `~/.solix/packages/<name>-<profile>@<version>/` package installations and `~/.solix/bin/` standalone compiled `.slxb` executables, honoring `--pkg-dir`, `SOLIX_PKG_DIR`, and `SOLIX_HOME` resolution priority.

---

## References

### Uses / Redirects To
- [Package Store Index](spec--toolchain--store--README) — Parent store group.
- [Checksum Verification](spec--compilation--dependency_system--checksum_verification) — Digest enforcement rules.

### Used By / Referenced From
- [Package Store Index](spec--toolchain--store--README) — Parent store group.
