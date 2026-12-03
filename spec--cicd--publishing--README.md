> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/cicd/publishing/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Release & Publishing Scripts Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `cicd` |
| **Status** | Normative Reference |
| **Source Scope** | [`scripts/release/`](../../../../../scripts/release/), [`scripts/docs/`](../../../../../scripts/docs/) |
| **Last Verified** | `2026-12-03` |

## Summary
Specifies release-train scripts building bundled packages, bumping workspace versions, assembling release notes, generating offline HTML docs, and syncing GitHub Wiki.

## Publishing Scripts

- [Default Library Cross-Builder (`build_default_libraries.py`)](spec--cicd--publishing--library_builder) — Builds universal cross-platform `solixlib` `.slxp` archives across Linux, Windows, and macOS triples insi
- [Bundled Packages Merger (`merge_bundled_packages.py`)](spec--cicd--publishing--bundle_merger) — Merges platform-specific native libraries produced across CI runners into unified multi-platform `.slxp` 
- [Solix Package Version Bumper (`bump_solix_projects.py`)](spec--cicd--publishing--version_bump) — Reads Conventional Commits affecting `libraries/*` and `examples/*`, bumps `manifest.yaml` versions clean
- [Release Train Automator (`prepare_release_train.py`)](spec--cicd--publishing--release_train) — Calculates SemVer bump from `origin/master..HEAD` commits, synchronizes root/crate/VS Code/C/Rust FFI ver
- [Dev Pre-Release Notes Assembler (`assemble_dev_release_notes.py`)](spec--cicd--publishing--dev_release_notes) — Renders rolling `dev` Pre-Release Markdown featuring UTC update timestamp (`--updated-at`), latest trigge
- [Offline HTML Documentation Builder (`build_docs_site.py`)](spec--cicd--publishing--docs_site_builder) — Generates self-contained static HTML, navigation tree (`app.js`), and client-side search index (`search_i
- [GitHub Wiki One-Way Mirror (`sync_github_wiki.py`)](spec--cicd--publishing--wiki_sync) — Flattens `docs/` user pages (`README`, `guide/`, `architecture/`, `spec/`) into GitHub Wiki Markdown file

---

## References

### Uses / Redirects To
- [Default Library Cross-Builder (`build_default_libraries.py`)](spec--cicd--publishing--library_builder) — Builds universal cross-platform `solixlib` `.slxp` archives across Linux, Windows, and mac
- [Bundled Packages Merger (`merge_bundled_packages.py`)](spec--cicd--publishing--bundle_merger) — Merges platform-specific native libraries produced across CI runners into unified multi-pl
- [Solix Package Version Bumper (`bump_solix_projects.py`)](spec--cicd--publishing--version_bump) — Reads Conventional Commits affecting `libraries/*` and `examples/*`, bumps `manifest.yaml`
- [Release Train Automator (`prepare_release_train.py`)](spec--cicd--publishing--release_train) — Calculates SemVer bump from `origin/master..HEAD` commits, synchronizes root/crate/VS Code
- [Dev Pre-Release Notes Assembler (`assemble_dev_release_notes.py`)](spec--cicd--publishing--dev_release_notes) — Renders rolling `dev` Pre-Release Markdown featuring UTC update timestamp (`--updated-at`)
- [Offline HTML Documentation Builder (`build_docs_site.py`)](spec--cicd--publishing--docs_site_builder) — Generates self-contained static HTML, navigation tree (`app.js`), and client-side search i
- [GitHub Wiki One-Way Mirror (`sync_github_wiki.py`)](spec--cicd--publishing--wiki_sync) — Flattens `docs/` user pages (`README`, `guide/`, `architecture/`, `spec/`) into GitHub Wik
- [Bundling Index](spec--compilation--bundling--README) — `.slxp` archive packaging.
- [Solixlib Packaging](spec--solixlib--packaging--README) — Bundled stdlib outputs.
- [Wiki Generator Tool](spec--toolchain--tools--wiki_generator) — Offline `solix wiki` bundle.

### Used By / Referenced From
- [CICD Index](spec--cicd--README) — Parent CICD tree.
- [Dev Release Workflow](spec--cicd--workflows--dev_release) — Calls notes & library builders.
- [Production Release Workflow](spec--cicd--workflows--production_release) — Calls release train, docs & wiki sync.
