> **Documentation Snapshot:** Published for **Solix v3.1.1** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.1.1/docs/spec/tools/cli/init.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix init`

Initializes a `manifest.yaml` using `vars:` YAML anchors inside an existing project directory without overwriting existing source files.

## Usage

```bash
solix init [PATH] [OPTIONS]
```

## Options

| Flag | Description | Default |
| :--- | :--- | :--- |
| `[PATH]` | Target directory to initialize | `.` |
| `--name <NAME>` | Package name | Directory name |
| `--force` | Overwrite existing `manifest.yaml` if present | `false` |
