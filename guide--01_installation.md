> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/guide/01_installation.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# 01. Installation

> [!TIP]
> Install the `solix` toolchain using one of the methods below, then verify your setup with `solix --version`.

## 1. Official Release Installers

### Linux & macOS (bash / zsh)
```bash
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/Jehudme/solix-language/releases/latest/download/solix-toolchain-installer.sh | sh
```

### Windows (PowerShell)
```powershell
irm https://github.com/Jehudme/solix-language/releases/latest/download/solix-toolchain-installer.ps1 | iex
```

---

## 2. Rolling Dev (Nightly) Channel

Track bleeding-edge builds from `dev` on Linux/macOS:
```bash
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/Jehudme/solix-language/releases/download/dev/solix-toolchain-installer.sh | sh
```

---

## 3. Install via Cargo (From Source)

Install directly from Git using Rust's Cargo toolchain:
```bash
cargo install --git https://github.com/Jehudme/solix-language.git solix-toolchain
```

Or clone and build a local release binary:
```bash
git clone https://github.com/Jehudme/solix-language.git
cd solix-language
cargo build --release -p solix-toolchain
```

---

## 4. Verify Installation & Bundled Standard Library

Run `solix --version` to verify your installation (on first run, Solix also bootstraps bundled `solixlib` automatically into `~/.solix/packages/`):
```bash
solix --version
solix install --bundled --force
```

---

## Next & Further Reading
- Next Tutorial: [CLI Overview](guide--02_cli_overview)
- Deep Reference: [CLI Dispatcher Spec](spec--toolchain--cli--dispatcher)
- Store Bootstrap Mechanics: [Bundled Bootstrap Spec](spec--toolchain--store--bundled_bootstrap)
- Optional VS Code Extension: `solix install --vscode` ([Install Command Spec](spec--toolchain--commands--install))
