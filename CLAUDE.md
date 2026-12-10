# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A personal portfolio site (`konradsimlinger.dev`) built on **Quartz v5**, a static site generator for Markdown notes. The repo is a fork of upstream `jackyzha0/quartz`, so most files (`quartz/`, `docs/`, `.github/workflows/`, `CHANGELOG.md`, `.changeset/`) are upstream framework code. The site's own content and config are small:

- `content/`: the site's Markdown pages (Obsidian-flavored; `index.md` is the homepage). Paths matching `private`, `templates`, `.obsidian` are ignored.
- `quartz.config.yaml`: the site's configuration (site settings, theme, plugin list, layout). It is a full config, not one using `extends`, so it fully replaces `quartz.config.default.yaml`. Diff the two to see what the site customizes.

Prefer changing `content/` and `quartz.config.yaml` over editing framework code in `quartz/`; upstream changes arrive via `npx quartz upgrade`.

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
- **Plugins are external packages**: nearly all features (explorer, graph, search, markdown flavors, emitters, page types, excalidraw, encrypted pages, etc.) are `@quartz-community/*` plugins referenced by `source` in the YAML. They are installed into `.quartz/plugins/` (gitignored), not bundled in `quartz/`. Each entry has `enabled`, `options`, `order` (run order among transformers/filters/emitters) and, for UI components, `layout` (`position`, `priority`, `display`). Plugin docs live in `docs/plugins/<Name>.md`.
- **Build pipeline** (`quartz/build.ts`, `quartz/processors/`): parse Markdown → transformer plugins (remark/rehype) → filter plugins → emitter plugins write HTML/assets to `public/`.
- **Layout**: the top-level `layout:` section of the YAML plus each plugin's `layout` block decide where components render; see `docs/layout.md`.
- `docs/` is the upstream Quartz documentation (itself a Quartz site, buildable with `npm run docs`) and the best reference for configuration and plugin options.
