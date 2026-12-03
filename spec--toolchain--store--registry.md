> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/toolchain/store/registry.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Local Package Registry Index (`registry.json`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-toolchain/src/registry.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Tracks installed package/binary entries, versions, target kinds, profiles, timestamps, and digests under `~/.solix/registry.json` for fast `solix list` and exact `solix uninstall`.

## Store Contract
* Tracks installed package/binary entries, versions, target kinds, profiles, timestamps, and digests under `~/.solix/registry.json` for fast `solix list` and exact `solix uninstall`.

---

## References

### Uses / Redirects To
- [Package Store Index](spec--toolchain--store--README) — Parent store group.
- [Checksum Verification](spec--compilation--dependency_system--checksum_verification) — Digest enforcement rules.

### Used By / Referenced From
- [Package Store Index](spec--toolchain--store--README) — Parent store group.
