> **Documentation Snapshot:** Published for **Solix v3.9.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.9.0/docs/spec/cicd/publishing/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Release & Publishing Scripts Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `cicd` |
| **Status** | Normative Reference |
| **Source Scope** | [`scripts/release/`](https://github.com/Jehudme/solix-language/blob/v3.9.0/scripts/release), [`scripts/docs/`](https://github.com/Jehudme/solix-language/blob/v3.9.0/scripts/docs) |
| **Last Verified** | `2026-12-03` |

## Summary

The Release & Publishing Scripts category specifies the deterministic Python automation under [`scripts/release/`](https://github.com/Jehudme/solix-language/blob/v3.9.0/scripts/release) and [`scripts/docs/`](https://github.com/Jehudme/solix-language/blob/v3.9.0/scripts/docs) that governs how Solix packages, versions, release notes, offline documentation portals, and GitHub Wiki mirrors are produced and synchronized. Rather than embedding complex version arithmetic, archive assembly, or HTML generation inside inline GitHub Actions YAML steps, Solix isolates each publishing concern into a standalone, testable CLI script that runs identically in CI workflows and local maintainer environments.

Across the integration and release lifecycle, these tools coordinate two distinct delivery tracks. On every verified push to `dev`, [Dev Pre-Release Notes Assembler (`assemble_dev_release_notes.py`)](spec--cicd--publishing--dev_release_notes) combines benchmark, coverage, and risk-audit telemetry into rolling nightly notes, while [Default Library Cross-Builder (`build_default_libraries.py`)](spec--cicd--publishing--library_builder) compiles first-party `libraries/*` packages into universal `.slxarc` archives staged inside `crates/solix-toolchain/assets/packages/`. When changes graduate from `dev` to `master`, [Release Train Automator (`prepare_release_train.py`)](spec--cicd--publishing--release_train) computes Conventional Commit SemVer bumps, synchronizes workspace, FFI, and VS Code versions, and invokes [Solix Package Version Bumper (`bump_solix_projects.py`)](spec--cicd--publishing--version_bump) to advance independent library and example manifests.

> [!NOTE]
> Documentation artifacts follow the same repository-first discipline: [Offline HTML Documentation Builder (`build_docs_site.py`)](spec--cicd--publishing--docs_site_builder) compiles user-facing Markdown into the self-contained portal embedded by [`solix wiki`](spec--toolchain--tools--wiki_generator), while [GitHub Wiki One-Way Mirror (`sync_github_wiki.py`)](spec--cicd--publishing--wiki_sync) stages flattened Markdown pages for the public GitHub Wiki without ever accepting reverse edits.

## Publishing Scripts

| Script | Specification | Primary Responsibility |
| :--- | :--- | :--- |
| `scripts/release/prepare_release_train.py` | [Release Train Automator](spec--cicd--publishing--release_train) | Computes `dev -> master` SemVer bumps, syncs workspace/FFI/VS Code versions and changelogs, and emits PR metadata. |
| `scripts/release/bump_solix_projects.py` | [Solix Package Version Bumper](spec--cicd--publishing--version_bump) | Bumps `libraries/*` and `examples/*` `manifest.yaml` versions from path-scoped commits and cascades dependency updates. |
| `scripts/release/assemble_dev_release_notes.py` | [Dev Pre-Release Notes Assembler](spec--cicd--publishing--dev_release_notes) | Assembles rolling `dev` Pre-Release Markdown with UTC timestamps, merge titles, benchmarks, coverage, and risk audits. |
| `scripts/release/build_default_libraries.py` | [Default Library Cross-Builder](spec--cicd--publishing--library_builder) | Topologically builds first-party `libraries/*` into `.slxarc` archives and writes `bundled_manifest.json`. |
| `scripts/release/merge_bundled_packages.py` | [Bundled Packages Merger](spec--cicd--publishing--bundle_merger) | Deprecated multi-runner `.slxarc` merger retained for backward compatibility and archival merge testing. |
| `scripts/docs/build_docs_site.py` | [Offline HTML Documentation Builder](spec--cicd--publishing--docs_site_builder) | Renders `docs/` user pages into standalone offline HTML, `app.js`, and `search_index.js` for `solix wiki`. |
| `scripts/docs/sync_github_wiki.py` | [GitHub Wiki One-Way Mirror](spec--cicd--publishing--wiki_sync) | Flattens `docs/` user pages into GitHub Wiki filenames (`Home.md`, `_Sidebar.md`) with release banners. |

---

## References

### Uses / Redirects To
- [Release Train Automator (`prepare_release_train.py`)](spec--cicd--publishing--release_train) — Specifies `origin/master..HEAD` SemVer calculation, lockstep workspace/FFI/VS Code synchronization, and release-train PR generation.
- [Solix Package Version Bumper (`bump_solix_projects.py`)](spec--cicd--publishing--version_bump) — Specifies path-scoped Conventional Commit bumping, dependency cascading, and per-package `CHANGELOG.md` updates.
- [Dev Pre-Release Notes Assembler (`assemble_dev_release_notes.py`)](spec--cicd--publishing--dev_release_notes) — Specifies rolling `dev` Pre-Release Markdown composition from CI telemetry artifacts.
- [Default Library Cross-Builder (`build_default_libraries.py`)](spec--cicd--publishing--library_builder) — Specifies topological discovery, cross-target building, and staging of first-party `.slxarc` archives.
- [Bundled Packages Merger (`merge_bundled_packages.py`)](spec--cicd--publishing--bundle_merger) — Specifies the deprecated multi-runner `.slxarc` archive merger and native checksum recomputation logic.
- [Offline HTML Documentation Builder (`build_docs_site.py`)](spec--cicd--publishing--docs_site_builder) — Specifies static HTML generation, relative link rewriting, and `file://` search indexing for `solix wiki`.
- [GitHub Wiki One-Way Mirror (`sync_github_wiki.py`)](spec--cicd--publishing--wiki_sync) — Specifies filename flattening, `_Sidebar.md` construction, and version-banner injection for GitHub Wiki staging.
- [Bundling Index](spec--compilation--bundling--README) — Defines the underlying `.slxp` and `.slxarc` archive formats produced by the compiler and consumed by library builders.
- [Solixlib Packaging](spec--solixlib--packaging--README) — Defines the first-party `solixlib` package layout and multi-profile build rules staged into toolchain assets.
- [Wiki Generator Tool](spec--toolchain--tools--wiki_generator) — Specifies how the `solix wiki` CLI command extracts and launches the HTML bundle built by `build_docs_site.py`.

### Used By / Referenced From
- [CICD Architecture](architecture--cicd) — Integrates all publishing scripts into the end-to-end Solix CI/CD pipeline architecture.
- [CICD Index](spec--cicd--README) — Indexes this publishing category alongside workflows, verification gates, and benchmark harnesses.
- [Dev Release Workflow](spec--cicd--workflows--dev_release) — Invokes `build_default_libraries.py` and `assemble_dev_release_notes.py` on verified `dev` trunk builds.
- [Production Release Workflow](spec--cicd--workflows--production_release) — Invokes `prepare_release_train.py`, `build_default_libraries.py`, `build_docs_site.py`, and `sync_github_wiki.py` for `master` releases.
