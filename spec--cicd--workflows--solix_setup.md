> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/cicd/workflows/solix_setup.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Composite Setup Action (`.github/actions/solix-setup`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `cicd` |
| **Status** | Normative Reference |
| **Source Scope** | `.github/actions/solix-setup/action.yml` |
| **Last Verified** | `2026-12-03` |

## Summary
Reusable composite action configuring Rust toolchain, `Swatinem/rust-cache`, Python 3.12, Node.js, prebuilt CI binaries (`~/.cache/solix-ci-tools`), and bundled stdlib artifact caches cleanly across jobs.

> [!IMPORTANT]
> Third-party actions **MUST** pin full 40-character commit SHAs alongside exact version comments (`# vX.Y.Z`) enforced by `zizmor` and `GL-0014`.

## Trigger, Permissions & Execution Contract
* Reusable composite action configuring Rust toolchain, `Swatinem/rust-cache`, Python 3.12, Node.js, prebuilt CI binaries (`~/.cache/solix-ci-tools`), and bundled stdlib artifact caches cleanly across jobs.

---

## References

### Uses / Redirects To
- [Workflows Index](spec--cicd--workflows--README) — Parent workflows group.
- [Verification Index](spec--cicd--verification--README) — CI gates executed.
- [Publishing Index](spec--cicd--publishing--README) — Release scripts executed.

### Used By / Referenced From
- [Workflows Index](spec--cicd--workflows--README) — Parent workflows group.
