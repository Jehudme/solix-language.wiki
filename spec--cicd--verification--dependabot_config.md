> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/cicd/verification/dependabot_config.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Dependabot Update & Grouping Policy (`.github/dependabot.yml`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `cicd` |
| **Status** | Normative Reference |
| **Source Scope** | `.github/dependabot.yml` |
| **Last Verified** | `2026-12-03` |

## Summary
Configures weekly Cargo, GitHub Actions, and npm (`editors/vscode`) dependency updates targeting `dev` with 7-day cooldowns and atomic groups (`cranelift*`, `clap*`, `serde*`, `github/codeql-action*`, `actions/*`, security tools, `vscode-lsp-client*`).

## Gate Contract
* Configures weekly Cargo, GitHub Actions, and npm (`editors/vscode`) dependency updates targeting `dev` with 7-day cooldowns and atomic groups (`cranelift*`, `clap*`, `serde*`, `github/codeql-action*`, `actions/*`, security tools, `vscode-lsp-client*`).

---

## References

### Uses / Redirects To
- [Verification Index](spec--cicd--verification--README) — Parent verification group.

### Used By / Referenced From
- [Verification Index](spec--cicd--verification--README) — Parent verification group.
