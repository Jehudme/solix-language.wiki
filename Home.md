> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Solix Documentation Hub

| Field | Value |
| :--- | :--- |
| **Tier** | Documentation Hub |
| **Architecture** | All (`language`, `compilation`, `runtime`, `toolchain`, `solixlib`, `cicd`) |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/`](https://github.com/Jehudme/solix-language/blob/v3.4.0/crates), [`ffi/`](https://github.com/Jehudme/solix-language/blob/v3.4.0/ffi), [`libraries/solixlib/`](https://github.com/Jehudme/solix-language/blob/v3.4.0/libraries/solixlib), [`scripts/`](https://github.com/Jehudme/solix-language/blob/v3.4.0/scripts) |
| **Last Verified** | `2026-12-03` |

## Summary
Central navigation portal organizing Solix learning tutorials (`guide/`), top-level system architectures (`architecture/`), single-subject specifications (`spec/`), and contributor engineering standards (`guidelines/`).

> [!TIP]
> New to Solix? Follow the step-by-step tutorials in [User Guides](guide--README), starting with [Installation](guide--01_installation), and use the [Architectures Hub](architecture--README) whenever you need exact specifications or internal mechanics.

---

## Documentation Structure

```text
docs/
├── README.md             # Master Documentation Hub
├── guide/                # Concise hands-on tutorials & language showcases
├── architecture/         # 6 Domain Architectures (high-level design & subsystem routing)
├── spec/                 # Single-subject specifications grouped by architecture
└── guidelines/           # Engineering, naming, testing & zero-drift doc governance
```

| Section | Purpose | Entrypoint |
| :--- | :--- | :--- |
| **User Guides** | Hands-on installation, everyday CLI usage, and concise feature showcases | [docs/guide/](guide--README) |
| **Architectures** | System-level conceptual boundaries and cross-subsystem navigation | [docs/architecture/](architecture--README) |
| **Specifications** | Single-subject normative contracts for grammar, compiler, VM, CLI, stdlib & CI/CD | [docs/spec/](spec--README) |
| **Guidelines** | Commit, branching, Rust safety (`GL-0011`), release & documentation standards | [docs/guidelines/](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/guidelines/README.md) |

---

## References

### Uses / Redirects To
- [User Guides Index](guide--README) — Step-by-step onboarding and language showcase tutorials.
- [Architectures Index](architecture--README) — Conceptual entrypoints for all six Solix domain architectures.
- [Specifications Index](spec--README) — Complete normative specification directory tree.
- [Engineering Guidelines Suite](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/guidelines/README.md) — Contributor governance and pre-merge audit rules.

### Used By / Referenced From
- [Repository Root README](https://github.com/Jehudme/solix-language/blob/v3.4.0/README.md) — Primary repository landing documentation.
