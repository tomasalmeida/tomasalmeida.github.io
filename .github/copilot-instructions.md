# Copilot instructions

Personal technical blog built with Hugo and the PaperMod theme, deployed to GitHub Pages (`https://tomasalmeida.pro/`).

## Build and verify

- Initialize the theme first: `git submodule update --init --recursive` (`themes/hugo-PaperMod` is a submodule).
- Requires the Hugo **extended** build (CI uses 0.165.0 plus Dart Sass).
- Build/verify: `hugo --gc --minify`. Preview: `hugo server`. Drafts: `hugo server -D`.
- There is no package manager, test suite, linter, or typecheck; a clean Hugo build is the only verification.
- `public/` and `resources/` are generated; `public/` is Git-ignored, never commit it.
- `.github/workflows/hugo.yaml` builds on push to `main` (or manual dispatch) and deploys `public/` to Pages, passing `--baseURL` from Pages.

## Architecture

- `config.yaml` is the single site config: theme, menu (Search, Archive, About), `outputs.home` including `JSON` (required by the search page), and `params` for PaperMod. `languages` lists en, pt-br and es (each with its own title, `params` and `menu`). The `module.mounts` entry for `content` uses `sites.matrix.languages: ["**"]` so English content is published in every language as fallback; a translation (e.g. `about.pt-br.md`, `about.es.md`) overrides it for that language. Translated pages must prefix internal absolute links with `/pt-br/` or `/es/`. UI strings and the footer disclaimer live in `i18n/<lang>.yaml`.
- `content/` holds top-level pages (`about.md`, `archive.md`, `books.md`, `presentations.md`, `search.md`) and posts at `content/posts/<year>/<month>/<slug>.md`. `archive.md` and `search.md` rely on PaperMod layouts via `layout:` front matter; keep `layout: "search"` on the search page.
- Site customization lives in root files that override or extend the theme. Check them before touching `themes/`:
  - `layouts/partials/extend_footer.html` (footer disclaimer, styled by `assets/css/extended/footer-disclaimer.css`)
  - `layouts/partials/templates/schema_json.html` and `twitter_cards.html` (override PaperMod SEO templates)
  - `assets/css/extended/` (PaperMod auto-bundles every CSS file in this directory) and `assets/css/zcustom-hugo-paperMod.css`

## Conventions

- Never edit `themes/hugo-PaperMod`; put changes in root `layouts/` or `assets/`.
- New posts: `hugo new posts/<year>/<month>/<slug>.md` uses `archetypes/default.md`, which creates `draft: true`. Set `draft: false` to publish. Front matter pattern used by existing posts:
  ```yaml
  title: "..."
  date: 2026-11-10T12:00:00+01:00
  draft: false
  tags: ["..."]
  categories: ["development"]
  ShowToc: true
  TocOpen: true
  weight: 2
  ```
- Production builds (local and CI) skip `draft: true`, future-dated, and expired content (`buildDrafts`, `buildFuture`, `buildExpired` all false), so a post with a future `date` will silently not appear.
- `markup.goldmark.renderer.unsafe: true` in `config.yaml` is required because posts use inline HTML; do not remove it.
- `.agents/` and `skills-lock.json` are Git-ignored tooling state, not part of the site.
