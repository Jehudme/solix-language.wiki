> **Documentation Snapshot:** Published for **Solix v3.2.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.2.0/docs/wiki/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Solix Atomic Reference Wiki

The Solix Wiki serves as a fast, atomic dictionary and cheat sheet for software engineers, IDE tooling, and compiler developers.

Per [`GL-0012`](https://github.com/Jehudme/solix-language/blob/v3.2.0/docs/guidelines/authoring-features-and-wiki.md), articles in the wiki are strictly modular, each providing direct root-cause explanations and minimal reproducible examples without deep architectural expositions.

---

## Wiki Reference Categories

### 1. [Diagnostic Error Code Encyclopedia (`errors/`)](wiki--errors--README)
Exhaustive reference for every diagnostic code emitted by the compiler and virtual machine:
* [**Lexer Errors (`E0000`–`E0015`)**](wiki--errors--lexer-errors): Unterminated string literals, invalid escape sequences, unrecognized tokens.
* [**Parser Errors (`E0101`–`E0200`)**](wiki--errors--parser-errors): Grammar violations, mismatched delimiters, missing semicolons, malformed signatures.
* [**Binder & Semantic Errors (`E0201`–`E0299`)**](wiki--errors--binder-errors): Type mismatches, undefined symbols, invalid static access (`.` vs `::`), vtable conflicts, missing interface methods.
* [**Emission Errors (`E0300`–`E0350`)**](wiki--errors--emission-errors): Register overflow, malformed container headers, constant pool exhaustion.
* [**Runtime Execution Errors (`R0000`–`R0027`)**](wiki--errors--runtime-errors): Stack overflow, null reference dereference, division by zero, invalid cast traps, entrypoint signature mismatches.

### 2. [Built-in Primitive Types (`primitives/`)](wiki--primitives--README)
All built-in primitive scalar and structural types, memory layouts, ranges, and conversion rules:
* [**Integer Types**](wiki--primitives--integers): Signed (`int8`, `int16`, `int32`, `int64`) and unsigned (`uint8`, `uint16`, `uint32`, `uint64`), plus friendly aliases (`byte`, `short`, `int`, `long`).
* [**Floating-Point Types**](wiki--primitives--floats): IEEE-754 single (`float32` / `float`) and double (`float64` / `double`).
* [**Booleans**](wiki--primitives--booleans): `bool` logical truth values.
* [**Characters**](wiki--primitives--chars): 8-bit ASCII primitive `char` (`0x00`–`0x7F`, 1 byte).
* [**Tuples**](wiki--primitives--tuples): Structural anonymous composite values.
* [**Void**](wiki--primitives--void): Absence of return values.

### 3. [CLI Commands & Tooling (`commands/`)](wiki--commands--README)
Comprehensive flag descriptions, usage syntax, and output options:
* [**`compile` & `build`**](wiki--commands--compile-and-build): Compiling standalone files and orchestrating multi-language `manifest.yaml` projects into `.slxb` and `.slxp`.
* [**`run` & `info`**](wiki--commands--run-and-info): Executing bytecode containers and inspecting binary sections, disassemblies, and metadata.
* [**Package & Scaffolding Commands**](wiki--commands--package-commands): `solix new`, `solix new native`, `solix install`, `solix uninstall`, and `solix list`.

### 4. [Language Keywords Dictionary (`keywords/`)](wiki--keywords--README)
Alphabetical reference for all 58 reserved language and primitive type keywords across control flow, declarations, modifiers, and expressions.

### 5. [Lexical Cheat Sheet](wiki--lexical)
Tokenization, numeric literals, escape sequences, operators, and comment rules.

### 6. [`manifest.yaml` Project Manifest Reference](wiki--manifest)
Declarative `manifest.yaml` schema, reusable `vars:` YAML anchors/merge keys, zero-inheritance profiles, OS-to-all-architectures `platforms` expansion, `pre_compile`/`post_compile` hooks, and auto-detected `natives`.

### 7. [Foreign Function Interface (FFI) SDKs (`ffi/`)](wiki--ffi--README)
Complete C-ABI, struct, macro, and dual-mode native library wiki:
* [**FFI Overview & ABI Types**](wiki--ffi--README): `SolixCValue`, type tags, array element tags, `SolixVmContext` magic, and dual-mode compilation flags.
* [**C & C++ SDK Reference (`ffi/c`, `solix::ffi`)**](wiki--ffi--c-cpp-sdk): `solix_ffi.h`, `solix_cvalue_*`, `solix_vm_*`, `solix_vm_set_error`, `SOLIX_REGISTER_MODULE`, and `SOLIX_EXPORT_NATIVES_*`.
* [**Rust SDK Reference (`ffi/rust`, `solix-ffi`)**](wiki--ffi--rust-sdk): `SolixCValue`, `SolixVmContext`, `NativeRegistry`, and `solix_export!`.
