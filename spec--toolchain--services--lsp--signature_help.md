> **Documentation Snapshot:** Published for **Solix v3.11.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.11.0/docs/spec/toolchain/services/lsp/signature_help.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Call Parameter Signature Help (`signature_help.rs`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-lsp/src/signature_help.rs`](https://github.com/Jehudme/solix-language/blob/v3.11.0/crates/solix-lsp/src/signature_help.rs) |
| **Last Verified** | `2026-12-03` |

## Summary

The signature help provider in `signature_help.rs` implements `textDocument/signatureHelp`, displaying overload-aware parameter signatures, return types, active parameter highlighting, and `@param` documentation as the developer types inside a function, method, or constructor argument list. `SolixLanguageServer::initialize` registers `(`, `,`, and `<` as trigger characters so editors request updated parameter hints immediately upon opening a call or advancing past a comma.

To remain responsive while arguments are still incomplete or syntactically invalid, `signature_help` combines AST traversal with a resilient lexical fallback. It first searches `snapshot.ast` for the innermost `Expression::MethodCall` enclosing the cursor; if the parser could not form a call node (or if the AST node lacks a qualifier), `find_enclosing_call_lexical` scans backward through `source_text` tracking balanced parentheses and top-level commas to recover the callee name, optional `.` or `::` qualifier, and zero-based active parameter index.

> [!NOTE]
> `SolixLanguageServer::signature_help` reads from `workspace.get_live_snapshot(uri)` so newly typed commas and unclosed parentheses are visible immediately during the `250ms` diagnostic debounce window. See [Workspace & Manifest Resolution](spec--toolchain--services--lsp--workspace) for live snapshot mechanics.

## Enclosing Call Detection & Active Parameter Tracking

When `signature_help(snapshot, position)` runs, it converts `position` to a byte offset via `position_to_byte_offset` and requires `snapshot.last_good_semantic` to be present. Call detection proceeds in two stages:

1. **AST Search (`find_enclosing_call_in_ast`)**: Walks top-level `Declaration::Method` and `Declaration::Class` member bodies recursively across expression statements and nested blocks, looking for `Expression::MethodCall { span, callee, arguments, .. }` where `span.start <= target_offset <= span.end`. It selects the smallest enclosing call span so nested calls (such as `outer(inner(x))`) resolve to the innermost active call. The `active_parameter` index is computed by counting how many parsed arguments end strictly before `target_offset` (`target_offset > arg.span().end`).
2. **Lexical Fallback (`find_enclosing_call_lexical`)**: When `snapshot.ast` has no enclosing `MethodCall` (common while typing an unclosed `foo(arg1, `), or when the AST node has no qualifier, the lexical scanner clamps `target_offset` to a UTF-8 char boundary and scans backward. It tracks `paren_depth` for nested `)`/`(` pairs, counts `,` characters at `paren_depth == 0` to determine `comma_count`, and stops if it hits `;`, `{`, or `}` at `paren_depth == 0`. Once it locates the unmatched `(`, it extracts the preceding identifier as `callee_name` and checks for a trailing `::` or `.` to extract an optional `qualifier_name`.

## Overload Resolution & `@param` Documentation

Once `(callee_name, qualifier_name, active_parameter_index)` is determined, `signature_help` collects all matching `SignatureInformation` entries from `semantic.symbol_table`:

- **Qualified Lookup**: If `qualifier_name` is `Some(qualifier)`, it first searches `symbol_table.symbols` for a `Type::Class` whose `name == qualifier` and inspects its `members` for `Type::FunctionPointer` entries matching `callee_name`.
- **Unqualified & Constructor Fallback**: If qualified lookup yields no signatures, it scans `symbol_table.symbols` (filtering out non-public symbols from other `source_id` files) for either `Type::FunctionPointer` symbols with `symbol.name == callee_name` or `symbol.name == "constructor"` whose `parent_symbol` class has `parent_class.name == callee_name`.

For each matching symbol, `build_signature_info` extracts doc comments via `snapshot.extract_doc_comment_for_span(symbol.span)` and parses `@param <name> <description>` lines into per-parameter documentation. Each parameter in `parameter_types` is formatted as `<parameter_type> <parameter_name>` (defaulting to `"arg"` if unnamed) and wrapped in `ParameterInformation` with `ParameterLabel::Simple`. Constructors format as `<display_name>(<params>)`, while functions and methods format as `<return_type> <display_name>(<params>)`. The returned `SignatureHelp` sets `active_signature: Some(0)` and `active_parameter: Some(active_parameter_index as u32)`.

---

## References

### Uses / Redirects To
- [LSP Index](spec--toolchain--services--lsp--README) — Parent category index for `solix-lsp`.
- [Workspace & Manifest Resolution](spec--toolchain--services--lsp--workspace) — Provides `AnalysisSnapshot`, `BoundSemanticSnapshot::symbol_table`, and `extract_doc_comment_for_span`.
- [Diagnostic Mapping & Doc Anchors](spec--toolchain--services--lsp--diagnostics) — Provides `position_to_byte_offset` for UTF-16 cursor translation.

### Used By / Referenced From
- [LSP Index](spec--toolchain--services--lsp--README) — Indexes `signature_help.md` as the specification for `textDocument/signatureHelp`.
- [LSP Server Protocol & Lifecycle](spec--toolchain--services--lsp--protocol) — Registers `(`, `,`, `<` trigger characters and dispatches `signature_help` requests.
