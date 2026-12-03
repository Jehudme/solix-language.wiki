> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/cicd/benchmarks/comparison.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Cross-Language & PR Baseline Reporting

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `cicd` |
| **Status** | Normative Reference |
| **Source Scope** | `scripts/bench/solix_bench.py` |
| **Last Verified** | `2026-12-03` |

## Summary
Compares Solix VM/JIT against C (`-O3`), LuaJIT, `luac`-precompiled Lua, Python 3, Java OpenJDK, and the `origin/dev` baseline or previous stable tag (`Prev`/`Curr` deltas + hardware noise advisory).

## Benchmark Contract
* Compares Solix VM/JIT against C (`-O3`), LuaJIT, `luac`-precompiled Lua, Python 3, Java OpenJDK, and the `origin/dev` baseline or previous stable tag (`Prev`/`Curr` deltas + hardware noise advisory).

---

## References

### Uses / Redirects To
- [Benchmarks Index](spec--cicd--benchmarks--README) — Parent benchmarks group.

### Used By / Referenced From
- [Benchmarks Index](spec--cicd--benchmarks--README) — Parent benchmarks group.
