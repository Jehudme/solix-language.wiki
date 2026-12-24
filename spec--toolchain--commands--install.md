> **Documentation Snapshot:** Published for **Solix v3.11.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.11.0/docs/spec/toolchain/commands/install.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix install` — Local Store, Bundled Stdlib & VS Code Installation

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-toolchain/src/commands/pkg.rs`](https://github.com/Jehudme/solix-language/blob/v3.11.0/crates/solix-toolchain/src/commands/pkg.rs), [`crates/solix-toolchain/src/cli.rs`](https://github.com/Jehudme/solix-language/blob/v3.11.0/crates/solix-toolchain/src/cli.rs) |
| **Last Verified** | `2026-12-04` |

## Summary

The `solix install` command populates the local Solix environment by installing `.slxp` (or `.slxarc`) package archives, building and installing project directories, fetching `github:<owner>/<repo>[@<version>]` packages, or placing standalone `.slxb` executables into `~/.solix/bin/`.

## Synopsis

```bash
solix install [PATH] [OPTIONS]
solix install package <PATH> [OPTIONS]
solix install binaries <PATH> [OPTIONS]
```

## Options & Flags

Positional arguments:
- `[PATH]` (`install`): Path to a `.slxb` binary, `.slxp`/`.slxarc` archive, project directory, or `github:<owner>/<repo>[@<version>]` specifier.
- `<PATH>` (`install package`): Required path to a `.slxp`/`.slxarc` archive or project directory containing `manifest.yaml`.
- `<PATH>` (`install binaries`): Required path to a standalone compiled `.slxb` binary container.

| Flag / Alias | Value | Default | Scope | Description |
| :--- | :--- | :--- | :--- | :--- |
| `-f`, `--force` | flag | `false` | `all` | Overwrite an existing package or standalone binary. |
| `--profile` | `<PROFILE>` | `release` | `all` | Target build profile when building a project directory, or override the recorded `build_profile` for archives/binaries. |
| `--pkg-dir` | `<DIR>` | `~/.solix/packages` | `all` | Override the local package store root (`binaries` resolves to sibling `bin/` if ending in `packages`, else `<DIR>/bin/`). |

## Behavioral Workflow

1. **Mode Dispatch:**
   - **`install github:<owner>/<repo>[@<version>]`:** Resolves the requested version (or latest GitHub release when `@<version>` is omitted), downloads prebuilt `<name>-<version>-<profile>.slxp` release assets first, or falls back to downloading the source tarball into `~/.solix/cache/src/`, building locally, and installing into the local package store.
   - **`install package <PATH>` (and direct `install <PATH>` for archives/directories):** If `<PATH>` is a directory, invokes `solix build` for `--profile` (default `release`) and locates `build/<profile>/<name>.slxp`. Validates host platform compatibility via `validate_archive_host_compatibility`, computes SHA-256 digests, installs into `~/.solix/packages/<name>-<profile>@<version>/` (keeping dual `.slxp`/`.slxarc` compatibility), warms `FilesystemPackageCache`, and registers the record in `registry.json`. For archives where `--profile` is omitted, defaults to `"release"` unless the manifest defines exactly one non-`release` profile.
   - **`install binaries <PATH>`:** Copies `<binary_name>.slxb` (name derived from `program.package_name`, falling back to file stem) into `~/.solix/bin/` (or `$SOLIX_BIN_DIR`, `$SOLIX_HOME/bin`, or derived from `--pkg-dir`) and records a `binaries` entry in `registry.json`.
2. **Collision Protection & Exit Codes:** Aborts with a non-zero exit code if an identical `<name>-<profile>@<version>` or `<binary_name>.slxb` already exists without `-f`/`--force`, if an archive targets an incompatible host platform, or if `<PATH>` is missing. Exits `0` on successful installation.

## Usage Examples

Build and install a Solix library project from its directory, overwriting any prior version:

```bash
solix install package ./my_math_lib --profile release --force
```

```text
Building Solix project '/path/to/my_math_lib' (profile: release)...
Installed package 'my_math_lib-release@0.1.0' into ~/.solix/packages/
```

Install a standalone compiled `.slxb` executable into `~/.solix/bin/`:

```bash
solix install binaries ./build/release/formatter.slxb
```

```text
Installed binary 'formatter.slxb' into ~/.solix/bin/
```

---

## References

### Uses / Redirects To
- [Commands Index](spec--toolchain--commands--README) — Lists all 19 Solix CLI subcommands and links to each command specification.
- [CLI Dispatcher](spec--toolchain--cli--dispatcher) — Documents global CLI argument parsing and subcommand dispatch.
- [Package Store](spec--toolchain--store--package_store) — Specifies the `~/.solix/packages/` and `~/.solix/bin/` directory layouts.
- [Package Cache](spec--toolchain--store--package_cache) — Details `FilesystemPackageCache`, which is warmed during `.slxp` installation.
- [Local Registry](spec--toolchain--store--registry) — Documents `registry.json` schemas and `PackageRecord` fields updated on install.

### Used By / Referenced From
- [Commands Index](spec--toolchain--commands--README) — Indexes `solix install` as the local store and binary installation command.
- [CLI Overview Guide](guide--02_cli_overview) — Introduces `solix install` in the beginner CLI workflow guide.
