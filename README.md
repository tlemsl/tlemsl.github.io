# tlemsl.github.io

Personal homepage — built with Jekyll on GitHub Pages (no plugins, no theme).

## Editing content

Almost everything lives in data files; you rarely need to touch HTML.

| What | File |
| --- | --- |
| Name, role, bio, photo, interests, contact links | `_config.yml` |
| Projects (one page each: front matter = card data, body = page text) | `_projects/*.md` |
| Experience / Education | `_data/experience.yml`, `_data/education.yml` |
| Publications | `_data/publications.yml` |
| News | `_data/news.yml` |

Projects are ordered by `order`, and `featured: true` shows a project as a large card.
Each page can also list `videos` (YouTube ids) and a `gallery` of images.

Put images under `assets/img/projects/` and reference them as `/assets/img/projects/...`.
Links with an empty `url` are hidden automatically.

## Local preview

```bash
gem install --user-install jekyll:'~>3.10' webrick kramdown-parser-gfm
jekyll serve
```

Then open http://localhost:4000.
