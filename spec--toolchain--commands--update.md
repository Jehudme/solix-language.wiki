> **Documentation Snapshot:** Published for **Solix v3.10.1** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.10.1/docs/spec/toolchain/commands/update.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix update` — Dependency Refresh & Lockfile Sync

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-toolchain/src/commands/pkg.rs`](https://github.com/Jehudme/solix-language/blob/v3.10.1/crates/solix-toolchain/src/commands/pkg.rs), [`crates/solix-toolchain/src/cli.rs`](https://github.com/Jehudme/solix-language/blob/v3.10.1/crates/solix-toolchain/src/cli.rs) |
| **Last Verified** | `2026-12-14` |

## Summary

The `solix update` command refreshes dependencies declared in `manifest.yaml` (re-fetching `github:` packages, rebuilding `path:` dependencies, or re-hashing store packages) and updates `solix.lock` with the newly resolved versions and SHA-256 digests.

## Synopsis

```bash
solix update [PATH] [PACKAGE] [OPTIONS]
```

## Options & Flags

Positional arguments:
- `[PATH]` (`update`): Project root directory containing `manifest.yaml` (defaults to `.`).
- `[PACKAGE]` (`update`): Optional single dependency package name to update (updates all dependencies in the target profile when omitted).

| Flag / Alias | Value | Default | Scope | Description |
| :--- | :--- | :--- | :--- | :--- |
| `--profile` | `<PROFILE>` | `release` | `update` | Target build profile whose dependencies should be updated. |
| `--pkg-dir` | `<DIR>` | `~/.solix/packages` | `update` | Override the local package store root directory. |

## Behavioral Workflow

1. **Manifest & Lockfile Loading:** Resolves `<PATH>`, parses `manifest.yaml`, selects `--profile`, and loads any existing `solix.lock` in the project root.
2. **Dependency Refresh:**
   - **`github:` dependencies:** Re-resolves the version constraint from GitHub, downloads prebuilt `.slxp`/`.slxarc` release assets (or builds from the source tarball fallback), and installs into the package store with `--force`.
   - **`path:` dependencies:** Rebuilds the local project at the declared path for the dependency's profile and hashes the resulting `.slxp` archive.
   - **Store dependencies:** Resolves the highest compatible version in the local store and computes its SHA-256 digest.
3. **Lockfile Persistence:** Writes the updated `solix.lock` back to the project root.

## Usage Examples

Update all dependencies for the current project:

```bash
solix update
```

Update a single GitHub dependency:

```bash
solix update . raylib --profile release
```

---

## References

### Uses / Redirects To
- [`solix build`](spec--toolchain--commands--build) — Verifies locked SHA-256 digests in `solix.lock` and auto-fetches missing `github:` dependencies.
- [`solix install`](spec--toolchain--commands--install) — Installs local archives, project directories, or `github:<owner>/<repo>[@<version>]` packages.

### Used By / Referenced From
- [CLI Subcommands Reference Index](spec--toolchain--commands--README) — Master index of all CLI subcommands.
