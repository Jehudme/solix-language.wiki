> **Documentation Snapshot:** Published for **Solix v3.3.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.3.0/docs/spec/tools/cli/test.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix test`

Compiles a Solix project using the `test` profile (or `--profile`) and executes all discovered zero-argument `test_*` functions/methods.

## Usage

```bash
solix test [PATH] [OPTIONS]
```

## Options

| Flag | Description | Default |
| :--- | :--- | :--- |
| `[PATH]` | Project root directory containing `manifest.yaml` | `.` |
| `-p, --profile <PROFILE>` | Target build profile | `test` |
| `--filter <PATTERN>` | Run only tests whose symbol name contains `<PATTERN>` | None |
| `--pkg-dir <DIR>` | Override local package store directory | `~/.solix/packages` |
| `--jit <MODE>` | Global Cranelift JIT mode override (`off`, `tiered`, `eager`) | `None` (per-function) |
| `--no-verify` | Bypass cryptographic SHA-256 verification on dependencies | `false` |
