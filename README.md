# Adventures of Rohit and Onam (`ronam.us`)

Source repository for **[ronam.us](https://ronam.us)** — our personal site, travel dashboard, project workshop, and blog, hosted on GitHub Pages using [Jekyll](https://jekyllrb.com/) and the [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/) remote theme.

## Site Sections
- **[Home](https://ronam.us/):** Welcome page and recent posts feed ([`index.md`](index.md))
- **[About](https://ronam.us/about):** About us ([`about.md`](about.md))
- **[Travels](https://ronam.us/travels/):** Interactive travel stats, Leaflet map, and trip log ([`travels.md`](travels.md) & [`_includes/`](_includes/))
- **[Hobbies & Projects](https://ronam.us/projects):** Overview of ongoing projects ([`projects.md`](projects.md)) and [Barebow Archery log](https://ronam.us/archery) ([`archery.md`](archery.md))
- **[Life & Updates](https://ronam.us/blog):** Blog posts ([`blog.md`](blog.md) & [`_posts/`](_posts/))

## Web Applications ([`/apps/`](https://ronam.us/apps/))
Standalone client-side tools stored in [`apps/`](apps/):

### Archery
- [Barebow String Walk Calculator](https://ronam.us/apps/Archery_stringwalk_cal.html)
- [Acoustic Arrow Chronograph](https://ronam.us/apps/arrowspeed.html)

### Fitness & Focus
- [Box Breathing](https://ronam.us/apps/boxbreathing.html)
- [Cardio Interval Timer](https://ronam.us/apps/one-min-cardio.html)
- [Lights Out Reaction Time Game](https://ronam.us/apps/reaction_time.html)
- [Cognitive Canvases: Playable Edition](https://ronam.us/apps/braingames.html)

### Music, Learning & Exploration
- [GrooveLoop — Mobile Dance Class Audio Looper](https://ronam.us/apps/grooveloop.html)
- [The Generative Pursuit: An Interactive Guide](https://ronam.us/apps/generative_hobbies.html)
- [WikiDive — Serendipitous Wikipedia Explorer](https://ronam.us/apps/wikidive.html)

## Repository Structure & Automation
- `_config.yml` & `_data/navigation.yml` — Jekyll configuration, Minimal Mistakes theme settings, and top navigation links
- `_posts/` & `_drafts/` — Published Markdown posts and local work-in-progress drafts
- `assets/` — Custom SCSS entry point (`assets/css/main.scss`) and site images (`assets/images/`)
- `.github/workflows/resize-images.yml` — GitHub Actions workflow that automatically resizes and compresses images pushed to `assets/images/`

## Local Development
With Ruby `3.4.1` (`chruby`) and Bundler dependencies installed (`bundle install`):

```sh
chruby-exec ruby-3.4.1 -- bundle exec jekyll serve --livereload --drafts
```

Preview at `http://127.0.0.1:4000/`.
