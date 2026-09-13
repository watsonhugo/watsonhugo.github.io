# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A personal hub built with Hugo and the hugo-book theme, deployed to GitHub Pages at https://watsonhugo.github.io/. It combines two distinct experiences:

- **The blog** ("華生的珈琲館", `content/posts/`) — dated personal essays in Traditional Chinese (zh-TW) covering history, geography, and typography. Serif reading view with a sidebar (hugo-book's native look).
- **A professional shell** (home, `content/projects/`, `content/writing/`, `content/skills/`, `content/about/`) — a type-forward career portfolio in a sans-serif system, scoped via the `$pro-*` styles in `assets/_custom.scss`.

Blog and Writing are **not** the same section: the blog is dated tag-driven essays; Writing is an undated, `weight`-ordered portfolio of technical-writing content types, each with a downloadable sample.

## Commands

- **Dev server:** `hugo server -D` (includes drafts)
- **Build:** `hugo` (output goes to `public/`)
- **New post:** `hugo new posts/YYYY-MM-DD-slug/index.md` — note the `/index.md`, which scaffolds the post as a page bundle (folder) with complete YAML front matter from `archetypes/posts.md`
- **Install theme:** `git submodule update --init --recursive` (hugo-book is a git submodule)

Hugo must be installed separately (`brew install hugo`).

## Architecture

- **hugo.toml** — All site configuration: metadata, menu structure, theme params, markup settings
- **themes/hugo-book** — Git submodule, do not edit directly
- **content/posts/** — Blog posts as page bundles (`<slug>/index.md` + co-located images), YAML front matter (`title`, `date`, `lastmod`, `tags`, `cover`, `summary`)
- **content/projects/**, **content/writing/**, **content/skills/** — Professional-shell sections; entries use `type`, `weight`, `summary` (+ `sample`/`discipline`) and render via the matching `layouts/<section>/` overrides
- **content/about/**, **content/archives/** — Static pages using `single` and `archives` layouts
- **assets/_custom.scss** — All custom styling: blog typography (serif) and the professional shell (`$pro-*`, sans-serif)
- **archetypes/posts.md** — Bundle archetype for new blog posts (overrides the theme's `posts.md`)
- **static/** — Global assets (avatar, fonts, CV PDF)
- **layouts/**, **assets/**, **data/**, **i18n/** — Override directories (used to customize hugo-book without modifying the submodule)

## Content Conventions

- New posts are page bundles: `content/posts/YYYY-MM-DD-slug/index.md`, scaffolded via `hugo new posts/YYYY-MM-DD-slug/index.md`
- Front matter uses YAML delimiters (`---`), includes: `title`, `date`, `lastmod`, `tags`, `cover.image`, `cover.alt`, `summary`
- Images live in the post bundle, referenced by bundle-relative filename (`cover.jpg`, inline `![alt](img.jpg)`); optimize with `sips -Z 1600 -s formatOptions 82`; add a `thumbnail.jpg` copy for the list view. No external hosting, no Git LFS.
- `.gitignore` blanket-ignores `*.jpg`/`*.png` with `content/**` and `static/**` negations — verify new images are tracked with `git add --dry-run`
- Goldmark renderer is set to `unsafe = true` (raw HTML allowed in Markdown)
- `<!--more-->` marks the summary/content split point
