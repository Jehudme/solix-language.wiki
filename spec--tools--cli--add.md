> **Documentation Snapshot:** Published for **Solix v3.3.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.3.0/docs/spec/tools/cli/add.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix add`

Resolves and adds a package dependency to the project's `manifest.yaml`.

## Usage

```bash
solix add <PACKAGE> [OPTIONS]
```

## Options

| Flag | Description | Default |
| :--- | :--- | :--- |
| `<PACKAGE>` | Package specification (`name` or `name@version`) | Required |
| `--path <PATH>` | Project root directory containing `manifest.yaml` | `.` |
| `--dep-profile <PROFILE>` | Dependency build profile to link against | `release` |
| `--visibility <VISIBILITY>` | Dependency re-export visibility (`private` or `public`) | `private` |
| `--pkg-dir <DIR>` | Override local package store directory | `~/.solix/packages` |
