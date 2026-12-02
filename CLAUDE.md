# CLAUDE.md — Semiconductor Physics Course

Project-level instructions for AI assistants working in this repository.

## Content Generation

All rules for generating chapter text, equations, mascot admonitions, and
writing style are in:

**[CONTENT-GENERATION-GUIDE.md](CONTENT-GENERATION-GUIDE.md)**

Read that file before generating or editing any chapter content.

## General Project Conventions

- Local development URL: http://127.0.0.1:8000/semiconductor-physics-course/

## Build and serve

This book builds with both MkDocs Material and **Zensical** (`zensical
build`/`serve`), the Rust-based successor to MkDocs from the Material team —
it reads the same `mkdocs.yml`. Deployment (`.github/workflows/docs.yml`)
uses `zensical build --clean`.

- Use the `zensical` conda env for `zensical build`/`serve`
  (`pymdown-extensions` version requirements conflict with the shared
  `mkdocs` env). Use the `mkdocs` conda env for `mkdocs build`/`serve`.
- **Never start or kill `mkdocs serve` or `zensical serve`.** The author runs
  these in their own terminal.
- `mkdocs build --strict` remains the authoritative check — it still catches
  nav/link breaks Zensical doesn't flag. `zensical build -s` is useful for a
  faster iteration check but is not a substitute.
- `hooks/mkdocs_serve_warning.py` is a MkDocs-only guard that warns on
  `mkdocs serve` (MkDocs doesn't rewrite relative `<iframe src>` paths the
  way Zensical does). It stays silent on `mkdocs build`, so
  `mkdocs build --strict` still passes clean. Zensical never loads `hooks:`
  at all. Remove this hook once MkDocs is retired.
- Per-page social preview meta tags (`og:image`/`twitter:image`) are
  implemented as a theme override at `overrides/main.html` (extends
  `base.html`'s `extrahead` block), not a `hooks:` entry — `hooks:` (Python
  post-processing) is unsupported under Zensical, but template overrides are
  plain Jinja and work on both builders.
