# Stussy Jackets Blog (GitHub Pages)

Satellite blog for [stussyjackets.com](https://stussyjackets.com) — buying guides and styling articles for Stussy jackets, hoodies, bombers and streetwear, mirroring the knightriderspraypk.github.io model.

**Live site (GitHub Pages user site):** https://stussyjackets.github.io/

## Structure

- `index.html` — blog homepage
- `blog.html` — article index (live + scheduled articles)
- `blog/` — live article pages (#1–#3, first week)
- `_drafts/` — queued articles (#4–#70); move a file to `blog/` and add it to `blog.html` + `sitemap.xml` when its publish slot arrives
- `sitemap.xml` — live pages only

## Publishing

3 articles per week, Mon / Wed / Fri, 10:00 AM Pacific. Queue runs Mon Nov 30, 2026 → Mon May 10, 2027 (70 articles).

## Note

No GitHub Actions workflow is included: the GitHub App cannot create `.github/workflows/` files via the API, so publishing is manual (copy a draft from `_drafts/` to `blog/`, update `blog.html` and `sitemap.xml`).
