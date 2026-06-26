# crx-manifest-parser-docs

MkDocs Material documentation site for the
[`crx-manifest-parser`](https://crates.io/crates/crx-manifest-parser) Rust
crate — a typed parser for Chrome / Manifest V3 `manifest.json` (name,
version, permissions, host_permissions, content_scripts), zero-dependency and
`forbid(unsafe_code)`.

**Live docs:** <https://theluckystrike.github.io/crx-manifest-parser-docs/>

The crate is the manifest-decode layer behind the
[**zovo.one** Chrome-extension security scanner](https://zovo.one/).

## Build locally

```bash
pip install -r requirements.txt
mkdocs serve
# → http://127.0.0.1:8000
```

## Publish

The site is built and deployed automatically by GitHub Actions
(`.github/workflows/ci.yml`) on every push to `main`. GitHub Pages serves the
build artifact directly (Pages build type = workflow).
