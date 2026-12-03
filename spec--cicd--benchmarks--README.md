> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/cicd/benchmarks/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Performance Benchmarks Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `cicd` |
| **Status** | Normative Reference |
| **Source Scope** | [`scripts/bench/solix_bench.py`](../../../../../scripts/bench/solix_bench.py) |
| **Last Verified** | `2026-12-03` |

## Summary
Specifies the Solix automated benchmark runner, telemetry sampling, workloads, and Markdown comparison generators.

## Benchmark Modules

- [Benchmark Runner Harness (`solix_bench.py`)](spec--cicd--benchmarks--harness) — Executes isolated child-process benchmarks measuring compilation latency, VM/JIT execution throughput, an
- [Benchmark Workloads & Scenarios](spec--cicd--benchmarks--workloads) — Defines micro- and macro-workloads spanning numeric loops, recursion, virtual/interface dispatch, object/
- [Cross-Language & PR Baseline Reporting](spec--cicd--benchmarks--comparison) — Compares Solix VM/JIT against C (`-O3`), LuaJIT, `luac`-precompiled Lua, Python 3, Java OpenJDK, and the

---

## References

### Uses / Redirects To
- [Benchmark Runner Harness (`solix_bench.py`)](spec--cicd--benchmarks--harness) — Executes isolated child-process benchmarks measuring compilation latency, VM/JIT execution
- [Benchmark Workloads & Scenarios](spec--cicd--benchmarks--workloads) — Defines micro- and macro-workloads spanning numeric loops, recursion, virtual/interface di
- [Cross-Language & PR Baseline Reporting](spec--cicd--benchmarks--comparison) — Compares Solix VM/JIT against C (`-O3`), LuaJIT, `luac`-precompiled Lua, Python 3, Java Op
- [Compilation Architecture](architecture--compilation) — Compiler latency measured.
- [Runtime Architecture](architecture--runtime) — VM & JIT execution measured.

### Used By / Referenced From
- [CICD Index](spec--cicd--README) — Parent CICD tree.
- [CI Workflow](spec--cicd--workflows--ci) — Executes `pr-benchmark` job.
- [Dev Release Workflow](spec--cicd--workflows--dev_release) — Publishes dev comparison tables.
