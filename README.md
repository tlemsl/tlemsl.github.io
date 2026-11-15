# tlemsl.github.io

Personal homepage — built with Jekyll on GitHub Pages (no plugins, no theme).

## Editing content

Almost everything lives in data files; you rarely need to touch HTML.

| What | File |
| --- | --- |
| Name, role, bio, photo, interests, contact links | `_config.yml` |
| Robots (cards) | `_data/robots.yml` |
| Research topics | `_data/research.yml` |
| Publications | `_data/publications.yml` |
| News | `_data/news.yml` |

Put images under `assets/img/` (e.g. `assets/img/robots/robot-a.jpg`) and reference them as
`/assets/img/robots/robot-a.jpg`. Links with an empty `url` are hidden automatically.

## Local preview

```bash
gem install --user-install jekyll:'~>3.10' webrick kramdown-parser-gfm
jekyll serve
```

Then open http://localhost:4000.
