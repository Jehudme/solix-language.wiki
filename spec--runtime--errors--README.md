> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/runtime/errors/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Runtime Errors & Traps Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-runtime/src/exceptions/errors.rs`](../../../../../crates/solix-runtime/src/exceptions/errors.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Indexes all deterministic VM runtime traps (`R0000`–`R0027`) and CLI cycle-collector configuration error `E0341`.

## Error Categories

| Spec | Code Range | Focus |
| :--- | :--- | :--- |
| [Runtime Traps](spec--runtime--errors--runtime_traps) | `R0000`–`R0027` | Execution, heap, bounds, cast, FFI & verification traps |
| [Cycle Config Error](spec--runtime--errors--cycle_config) | `E0341` | Invalid CLI `--cycle-threshold` / `--cycle-budget-us` flags |

---

## References

### Uses / Redirects To
- [Runtime Traps](spec--runtime--errors--runtime_traps) — Complete `R0000`–`R0027` trap reference.
- [Cycle Config Error](spec--runtime--errors--cycle_config) — `E0341` cycle-collector flag validation error.

### Used By / Referenced From
- [Runtime Index](spec--runtime--README) — Parent runtime tree.
- [Diagnostics Index](spec--compilation--diagnostics--README) — Repository error catalog.
- [LSP Diagnostics](spec--toolchain--services--lsp--diagnostics) — Error code URL routing.
