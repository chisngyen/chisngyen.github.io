# chisngyen.github.io

Personal website of Chi-Nguyen Tran: https://chisngyen.github.io

Jekyll site built by GitHub Pages from `master` (Jon Barron layout adapted from Academic Pages, MIT license). Preview locally with `bundle exec jekyll serve`.

## Layout

| Path | Role |
|---|---|
| `_pages/` | Top-level pages (`about.md`, `publications.html`, `lab.md`, `cv.md`, `404.md`) |
| `_publications/` | Individual paper entries (`YYYY-MM-DD-*.md`) |
| `_data/` | Structured site data (`timeline.yml`, `people.yml`, `lab.yml`, `navigation.yml`, `ui-text.yml`, `authors.yml`) |
| `_layouts/`, `_includes/` | Active Jekyll layouts (`default`, `single`, `compress`) and partial templates |
| `_sass/`, `assets/` | Stylesheets (`main.scss` + default light/dark theme), bundled JS (`main.min.js`, `cv-panel.js`, `photo-zoom.js`), Font Awesome webfonts |
| `_jsbuild/` | `esbuild` entry script to rebuild `assets/js/main.min.js` |
| `images/` | Portrait, favicon, paper thumbnails, and people photos |
| `files/` | Public CV PDF (`cv.pdf`) |
