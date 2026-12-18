# Human Wisdom — made simple

A renewed, maintainable continuation of Ioan Tenner's *Wisdom Sleeping*,
migrated from Weebly and prepared for publication at `wisdom.tenner.org`.

## Contributing

**No website change without Ioan Tenner’s direct approval.** All human
and AI contributors must follow the [contribution guidelines](CONTRIBUTING.md)
before editing. Pushing to `main` publishes the site.

## Editing content

The writing lives in `src/content/` as Markdown files with a short metadata
header. An agent or human editor can change a page with any text editor:

```md
---
title: What is Wisdom?
permalink: /what-is-wisdom.html
layout: page.njk
---

The page text begins here.
```

Keep the `permalink` unchanged unless you deliberately want to change a public
URL. Images live under `src/assets/uploads/`.

Thoughts are stored under `src/content/blog/` and continue to use `/blog.html`
as their index URL, although the public navigation label is **Thoughts**.

## Local preview

```sh
npm install
npm run serve
```

Eleventy prints the local preview address, normally `http://localhost:8080/`.

## Re-importing from Weebly

The importer is retained for provenance and repeatability:

```sh
python3 -m pip install -r requirements-import.txt
npm run import
```

It reads the public sitemap and does not require a Weebly password. Re-importing
overwrites imported content, so commit editorial changes first.

## Refreshing the Nasreddin stories

The complete 111-story collection uses the later Blogspot compilation as its
canonical source:

```sh
python3 -m pip install -r requirements-import.txt
python3 scripts/import_nasredin.py
```

The importer preserves established story permalinks and lead images, updates
the canonical text, and assigns explicit `story_number` metadata. It is safe to
run repeatedly, but—as with any bulk content operation—review and commit local
editorial work first.

## Verification

```sh
npm run build
npm run check
```

The checker validates expected pages, internal links, and local assets in the
built site.

## Deployment

Every push to `main` runs `.github/workflows/pages.yml` and deploys the built
site to GitHub Pages at <https://wisdom.tenner.org/> (custom domain set in the
repository's Pages settings; DNS is a `wisdom` CNAME to `swombat.github.io` at
Porkbun). The site builds at the root path; set `SITE_PREFIX` only for a
sub-path preview build.
