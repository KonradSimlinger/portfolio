# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A personal portfolio site (`konradsimlinger.dev`) built on **Quartz v5**, a static site generator for Markdown notes. The repo is a fork of upstream `jackyzha0/quartz`, so most files (`quartz/`, `docs/`, `.github/workflows/`, `CHANGELOG.md`, `.changeset/`) are upstream framework code. The site's own content and config are small:

- `content/`: the site's Markdown pages (Obsidian-flavored; `index.md` is the homepage). Paths matching `private`, `templates`, `.obsidian` are ignored.
- `quartz.config.yaml`: the site's configuration (site settings, theme, plugin list, layout). It is a full config, not one using `extends`, so it fully replaces `quartz.config.default.yaml`. Diff the two to see what the site customizes.

Prefer changing `content/` and `quartz.config.yaml` over editing framework code in `quartz/`; upstream changes arrive via `npx quartz upgrade`. Two files under `quartz/` are deliberately customized, so make sure an upgrade doesn't reset them:

- `quartz/styles/custom.scss`: all site styling.
- `quartz/static/icon.png`: the site logo; the tab icon and `favicon.ico` both come from it.

## Commands

Node >= 22.22, npm >= 10.9.2.

```bash
npm install
npx quartz plugin install        # fetch plugins from quartz.config.yaml into .quartz/plugins
npx quartz build --serve         # build content/ into public/ and serve with live reload (localhost:8080)
npx quartz build                 # one-off build into public/
npm run check                    # tsc --noEmit + prettier --check
npm run format                   # prettier --write
npm test                         # all tests (tsx --test)
npx tsx --test quartz/util/path.test.ts   # a single test file
```

`npx quartz plugin list|status|doctor|enable|disable|config` manage plugins and edit `quartz.config.yaml` for you.

## Architecture

- **Config loading**: `quartz.ts` calls `loadQuartzConfig()` / `loadQuartzLayout()` from `quartz/plugins/loader/config-loader.ts`, which reads `quartz.config.yaml` (validated against `quartz/plugins/quartz-plugins.schema.json`).
- **Plugins are external packages**: nearly all features (explorer, graph, search, markdown flavors, emitters, page types, excalidraw, encrypted pages, etc.) are `@quartz-community/*` plugins referenced by `source` in the YAML. Most are npm dependencies in `node_modules/@quartz-community/` (their READMEs are useful); plugins not in `package.json` are installed into `.quartz/plugins/` (gitignored). None are bundled in `quartz/`. Each entry has `enabled`, `options`, `order` (run order among transformers/filters/emitters) and, for UI components, `layout` (`position`, `priority`, `display`). Plugin docs live in `docs/plugins/<Name>.md`.
- **Build pipeline** (`quartz/build.ts`, `quartz/processors/`): parse Markdown → transformer plugins (remark/rehype) → filter plugins → emitter plugins write HTML/assets to `public/`.
- **Layout**: the top-level `layout:` section of the YAML plus each plugin's `layout` block decide where components render; see `docs/layout.md`.
- `docs/` is the upstream Quartz documentation (itself a Quartz site, buildable with `npm run docs`) and the best reference for configuration and plugin options.

## Site design

The look follows devbook.zip (green palette, dotted grid background, accent gradient) and the homepage layout follows mwolf.dev (name on top, then about-me sections).

- Colors are set in `quartz.config.yaml` under `theme.colors`. Keep `@quartz-themes/core` disabled; it would override them. In `custom.scss`, use the theme variables (`--light`, `--lightgray`, `--secondary`, ...) so both light and dark mode work; check both after visual changes.
- The homepage is raw HTML inside `<div class="landing">` in `content/index.md`. Sidebar and page-chrome components are hidden there with `condition: not-index` in `quartz.config.yaml`.
- Tech stack panel: one `.stack-row` per category, one `<span class="chip">` per technology; `chip learning` (dashed) means still learning.
- Project cards: `<a class="card">`, or `<div class="card card-with-image">` when the card needs an image or several links (links can't nest).
- Homepage section labels have no `//` prefix (removed by the owner).

## Content

- `content/projects/<name>/`: documentation pages per project, e.g. `squavy/`.
- `content/books/`: one note per book with `author`, `rating` (0-5), `status` (`read`/`reading`), `finished` and `comment` in the frontmatter; the filename is the title. `Reading list.base` renders the table embedded in `index.md`. A blank entry is in `content/templates/book.md`.
- The owner edits content between requests, so re-read a file before changing it. Don't invent facts about the owner or their projects; leave a `TODO`.

## Gotchas

- A non-Markdown file named like its folder (`squavy/squavy.png`, `books/Books.base`) is treated as the folder's index page and gets renamed. Give it another name.
- Frontmatter values containing a colon must be quoted, or the build fails.
- Raw HTML links get Quartz's link styling: internal ones a highlight background and padding, external ones an icon. `custom.scss` resets these within `.landing`.
- Other non-Markdown files in `content/` are copied to the same path in `public/` (so `content/robots.txt` lands at the site root). Files in the repo root are not published.
