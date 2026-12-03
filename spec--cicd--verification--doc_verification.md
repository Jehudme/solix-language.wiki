> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/cicd/verification/doc_verification.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Comprehensive Documentation Verifier (`verify_docs.py`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `cicd` |
| **Status** | Normative Reference |
| **Source Scope** | `scripts/ci/verify_docs.py` |
| **Last Verified** | `2026-12-03` |

## Summary
Verifies all active CLI subcommands (`cli.rs`), `--long` flag parity, deprecated terms (`DEPRECATED_TERMS`), manifest sections, 1:1 error-code parity, `{:?}` diagnostic hygiene, standard headers, bidirectional refs, and C FFI `solix_vm_*` parity.

## Gate Contract
* Verifies all active CLI subcommands (`cli.rs`), `--long` flag parity, deprecated terms (`DEPRECATED_TERMS`), manifest sections, 1:1 error-code parity, `{:?}` diagnostic hygiene, standard headers, bidirectional refs, and C FFI `solix_vm_*` parity.

---

## References

### Uses / Redirects To
- [Verification Index](spec--cicd--verification--README) — Parent verification group.

### Used By / Referenced From
- [Verification Index](spec--cicd--verification--README) — Parent verification group.
