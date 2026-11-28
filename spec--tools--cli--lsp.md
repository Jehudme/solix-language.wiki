> **Documentation Snapshot:** Published for **Solix v3.2.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.2.0/docs/spec/tools/cli/lsp.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix lsp` — Language Server Protocol Service

The `lsp` subcommand starts the embedded Solix Language Server (`solix-lsp`) speaking LSP 3.17 JSON-RPC over standard input/output for IDE integrations.

---

## Synopsis

```bash
solix lsp [path] [options]
```

---

## Positional Arguments

| Argument | Type | Required | Default | Description |
|---|---|---|---|---|
| `[path]` | Path | No | `.` (Current Directory) | Optional project workspace root directory containing `manifest.yaml`. |

---

## Options & Flags

| Option | Shorthand | Type | Default | Description |
|---|---|---|---|---|
| `--stdio` | | Flag | `true` | Runs the LSP server over standard input and standard output JSON-RPC streams. |
| `--pkg-dir <dir>` | | Path | `~/.solix/packages` | Override directory used by `ClientModuleSolver` to resolve installed dependencies. |
| `--help` | `-h` | Flag | `false` | Prints CLI help summary. |

---

## Related Documentation

* [LSP Wiki Reference](wiki--commands--lsp)
* [LSP Architecture & Protocol Spec](spec--tools--lsp--protocol)
