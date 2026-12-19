---
layout: single
title: "First post using Antigravity"
author_profile: true
date: 2026-12-18
categories:
  - tech
tags:
  - antigravity
  - jekyll
excerpt: "A high-level look at how I streamlined my blogging workflow by pairing Antigravity with GitHub Pages and a local Jekyll preview setup."
---

Previously, updating this site meant editing Markdown files, pushing commits to GitHub, and waiting for GitHub Pages to rebuild just to see how a post looked. To make writing and iterating faster, I set up a streamlined local workflow combining **Antigravity**, **GitHub**, and **Jekyll**.

Here is a high-level summary of the setup.

### 1. Connecting Antigravity to the GitHub Repo
My site (`ronam.us`) is hosted from the `rohitdas.github.io` GitHub repository using GitHub Pages and the [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/) remote theme. By opening the local clone of the repo inside **Antigravity**, I can draft posts, tweak layout and configuration files, run terminal commands, and keep everything synced with GitHub from a single workspace.

### 2. Setting Up a Modern Ruby Environment
macOS ships with an older system Ruby (2.6), which conflicts with the gems and Bundler version required by modern GitHub Pages setups. To keep things clean and isolated, I installed:

- **`ruby-install`** and **`chruby`** via Homebrew
- **Ruby 3.4.1** under `~/.rubies/ruby-3.4.1`

With `chruby`, switching to the right Ruby version for this project is reliable without touching the system installation.

### 3. Installing Jekyll and Dependencies
With Ruby 3.4.1 active, I installed the project's dependencies through Bundler using the repository's `Gemfile`, which includes:

- `github-pages` (to match GitHub Pages' Jekyll build environment and plugins)
- Compatibility gems required on newer Ruby versions (`webrick`, `csv`, `base64`, `bigdecimal`, and `logger`)

### 4. Local Preview with LiveReload and Drafts
Instead of pushing every small tweak to GitHub, I now preview changes locally at `http://127.0.0.1:4000/`:

```sh
chruby-exec ruby-3.4.1 -- bundle exec jekyll serve --livereload --drafts
```

- **`--livereload`** automatically refreshes the browser whenever a file is saved.
- **`--drafts`** renders posts stored in `_drafts/` locally so I can review them without publishing them to the live site.

### The Streamlined Workflow
1. Ask Antigravity to create or edit a draft in `_drafts/` using the site's Minimal Mistakes front matter.
2. Preview and refine the post instantly on `localhost:4000` with LiveReload.
3. When ready to publish, move the file into `_posts/` with a date prefix and push to GitHub.
