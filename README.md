# personal-website

Jekyll site (EN/FR) deployed to GitHub Pages by `.github/workflows/jekyll-gh-pages.yml` on every push to `main`.

## Run locally

With Docker (nothing else to install):

```bash
docker run --rm -it -p 4000:4000 \
  -e JEKYLL_UID=$(id -u) -e JEKYLL_GID=$(id -g) \
  -v "$PWD":/srv/jekyll jekyll/jekyll:4.2.2 \
  sh -c "gem install webrick --no-document && jekyll serve --host 0.0.0.0"
```

(`webrick` is no longer bundled with Ruby 3, and `jekyll serve` needs it.)

Then open <http://localhost:4000/en/> (or `/fr/`). Pages rebuild automatically when you save a file;
refresh the browser to see changes. Changes to `_config.yml` need a restart.

Without Docker (Ruby installed): `gem install --user-install jekyll` then `jekyll serve` from this folder.

## Where things are

- `_data/news.yml`: "Latest news" on both home pages (EN and FR text in each entry).
- `_data/reviewing.yml`: reviews and program committees with their years, shown on the Research and CV pages
  (EN and FR). `documents/cv.tex` has its own copy of this list, to update by hand.
- `en/*.md`, `fr/*.md`: pages. Each page has a `ref:` key linking it to its translation.
- `_layouts/`, `_includes/`, `assets/css/style.css`: design.
- `_posts/en`, `_posts/fr`: blog posts (`lang` and same file name to link translations).
- `documents/cv.tex`: academic CV. In `documents/`, `make` builds the public version and copies it to
  `assets/pdf/cv-en.pdf` (blocks wrapped in `\ifpublic\else ... \fi` are hidden); `make full` builds the
  complete `cv.pdf`. The `documents/` folder is not published on the website (excluded in `_config.yml`).
- `assets/talks/`: published slides.
