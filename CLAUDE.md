# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Source for "Tech Shorts" (https://ddpruitt.github.io/), a Hugo blog using the Blowfish theme. Content is edited in Obsidian; there is no application code, test suite, or linter. A clean production build is the only check.

## Commands

```bash
git submodule update --init                  # required after clone: themes/blowfish is a submodule
hugo server -D                               # local preview, including drafts
hugo --gc --minify                           # production build into public/ (same flags as CI)
hugo new content posts/blog/2024/2024-03-09-some-title.md   # new post from archetypes/default.md
```

CI builds with **Hugo extended 0.122.0** (`HUGO_VERSION` in `.github/workflows/hugo.yaml`). Use that version locally: the pinned Blowfish (v2.63.0) declares support only up to Hugo 0.124.1, and the config uses the older `paginate` key, which later versions deprecate. Upgrade Hugo and the theme together.

## Deployment

Every push to `main` builds and deploys to GitHub Pages. There is no staging step, so anything on `main` with `draft: false` goes live. `buildFuture` is off, so future-dated posts are skipped until a build runs after their date.

## Architecture

- **Config** is split across `config/_default/`; there is no root `hugo.toml`. `params.toml` holds the Blowfish options, `languages.en.toml` the site title and author, `menus.en.toml` the navigation. `triple-hyde-config.toml.bak` is left over from a removed theme.
- **Theme**: don't edit files in `themes/blowfish`; they belong to the upstream repo. Override by adding a file at the same relative path in the root `layouts/` or `assets/` (no `layouts/` exists yet).
- **Images**: `assets/img/` holds site-level images such as the author photo. Article images live beside the content.

## Content conventions

- Three sections under `content/posts/`: `blog/<year>/`, `arduino/`, and `research/<topic>/`. Each has a main menu entry, so a new top-level section also needs one in `menus.en.toml`. Each section, year, and research topic folder has its own `_index.md`; add one when starting a new year or topic.
- Posts are either a single `YYYY-MM-DD-slug.md` file or, when they have images or downloads, a page bundle (`<slug>/index.md` with the files alongside).
- A `feature.png` or `feature.jpg` in a bundle or section folder is picked up by Blowfish as the card/hero image.
- Front matter is YAML with `title`, `date`, `draft`, `tags`. `hugo new` instead produces TOML with `draft = true` from the archetype; convert it to match existing posts.
- `xurlx` in the 2004–2013 posts records the original URL from the previous blog. Hugo does not use it. Many of those posts also contain leftover markup from the import.
- Blowfish shortcodes such as `{{< github repo="..." >}}` and `{{< alert "github" >}}` are available in posts.

## Obsidian

`content/` is the Obsidian vault root, and `content/.obsidian/` is committed, so settings and `workspace.json` changes show up in diffs; keep them out of content commits. The vault is set to write standard Markdown links rather than wikilinks. `content/system/templates/` holds Obsidian note templates, not articles; `ignoreFiles` in `config.toml` keeps it out of the build.
