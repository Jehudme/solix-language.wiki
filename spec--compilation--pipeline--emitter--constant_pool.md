> **Documentation Snapshot:** Published for **Solix v3.11.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.11.0/docs/spec/compilation/pipeline/emitter/constant_pool.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Constant Pool Builder (`constant_pool.rs`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/emitter/constant_pool.rs`](https://github.com/Jehudme/solix-language/blob/v3.11.0/crates/solix-compilation/src/phases/emitter/constant_pool.rs), [`crates/solix-common/src/bytecode/binary.rs`](https://github.com/Jehudme/solix-language/blob/v3.11.0/crates/solix-common/src/bytecode/binary.rs) |
| **Last Verified** | `2026-12-03` |

## Summary

The constant pool builder (`ConstantPoolBuilder`) manages deduplication and registration of immutable 64-bit integer, 64-bit floating-point, and UTF-8 string literals during bytecode emission. Rather than embedding large 64-bit immediates or repeated string literals inline inside fixed-width 8-byte instructions, the emitter stores each unique literal once in `BinaryProgram::constant_pool` and references it by a compact 16-bit pool index.

Deduplication is essential both for binary size and for runtime constant loading efficiency. Identical string literals, external mangled symbol names (`AllocObjectExtern`, `GetStaticGlobal`, `CallExtern`), and 64-bit numeric constants share a single canonical slot across all functions in a module, and `f64` values are normalized to raw IEEE-754 `u64` bit patterns so equality checks remain exact and deterministic.

> [!IMPORTANT]
> Because `Format B` instructions (`LoadConst`, `LoadI64`, `LoadF64`, `GetStaticGlobal`, `AllocObjectExtern`) address constant pool entries with a 16-bit unsigned index, the pool is strictly capped at `u16::MAX` (`65,535`) entries; exceeding this capacity triggers `E0301` (`EmissionError::ConstantPoolOverflow`).

## Constant Pool Builder & Value Representation

`ConstantPoolBuilder` in `constant_pool.rs` wraps `solix_common::bytecode::ConstantPool` and exposes a focused builder API (`new`, `add_i64`, `add_f64`, `add_string`, `get`, `len`, `is_empty`, and `finish`). When `emit_context` finishes lowering all functions and synthesized lambdas, `pool.finish()` extracts the finalized `ConstantPool` and stores it on `BinaryProgram::constant_pool`, which is subsequently serialized into the constant pool section of the [SLXB container](spec--compilation--outputs--slxb_format).

Inside `solix_common::bytecode::binary`, `ConstantPool` stores `values: Vec<ConstantPoolValue>`, where `ConstantPoolValue` is an enum with three variants: `Int64(i64)`, `Float64(u64)`, and `String(String)`. Storing floating-point constants via `ConstantPoolValue::from_f64(value)` converts the `f64` into its raw `u64` bit representation (`f64::to_bits()`). This guarantees that distinct bit patterns such as `+0.0` and `-0.0` are preserved faithfully and that `NaN` bit patterns can be compared with standard `PartialEq` without IEEE-754 `NaN != NaN` anomalies.

## Deduplication Mechanics & Capacity Bounds

Each insertion method (`add_i64`, `add_f64`, `add_string`) constructs the target `ConstantPoolValue` variant and performs an equality scan over `self.values` using `iter().position(|existing| *existing == entry)`. If a matching entry already exists, the existing index is returned immediately as `Ok(pos as u16)` without mutating the pool.

If no matching entry is found, `push_value` checks whether `self.values.len() >= u16::MAX as usize`. When the pool is full, `push_value` returns `Err(EmissionError::ConstantPoolOverflow { count, max })`, which maps to diagnostic code `E0301` in [Emission Diagnostics](spec--compilation--diagnostics--emission_errors). Otherwise, it appends the new entry, returns its newly assigned `u16` index, and leaves the entry immutable for the remainder of compilation.

> [!NOTE]
> Small 32-bit signed integers and boolean/character immediates are encoded directly in `LoadI32` instructions without consuming constant pool slots; only `i64` values requiring full 64-bit precision (`LoadI64`), `f64` values (`LoadF64`), and string/symbol literals (`LoadConst`, `GetStaticGlobal`, `AllocObjectExtern`) are interned into `ConstantPool`.

---

## References

### Uses / Redirects To
- [Emitter Index](spec--compilation--pipeline--emitter--README) — Situates constant pool building within the overall emitter architecture.
- [SLXB Format](spec--compilation--outputs--slxb_format) — Defines how `ConstantPool` is serialized into the binary container.
- [Runtime VM ISA](spec--runtime--execution--isa) — Specifies `LoadConst`, `LoadI64`, and `LoadF64` instruction encodings that index the constant pool.
- [Emission Errors](spec--compilation--diagnostics--emission_errors) — Documents `E0301` (`ConstantPoolOverflow`) raised when the 65,535-entry limit is exceeded.

### Used By / Referenced From
- [Emitter Index](spec--compilation--pipeline--emitter--README) — Indexes this specification as the literal deduplication module.
- [Bytecode Emitter Driver](spec--compilation--pipeline--emitter--bytecode_emitter) — Borrows a shared `ConstantPoolBuilder` across `@init`, class methods, functions, and lambdas.
