> **Documentation Snapshot:** Published for **Solix v3.1.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.1.0/docs/spec/tools/cli/check.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix check`

Type-checks a Solix project using `CompilationPipeline::check()` without emitting bytecode or native artifacts.

## Usage

```bash
solix check [PATH] [OPTIONS]
```

## Options

| Flag | Description | Default |
| :--- | :--- | :--- |
| `[PATH]` | Project root directory containing `manifest.yaml` | `.` |
| `-p, --profile <PROFILE>` | Target build profile (`debug`, `release`, `test`, or custom) | `debug` |
| `--pkg-dir <DIR>` | Override local package store directory | `~/.solix/packages` |
| `--no-verify` | Bypass cryptographic SHA-256 verification on dependencies | `false` |
