# spooler-v2.github.io

The website for the Spooler organisation: https://spooler-v2.github.io/

- `index.html`: the front page, with Spooler and the projects built around it.
- `spooler/`: Spooler's own page (features, install, printers, questions). Keep it in step with the [Spooler README](https://github.com/spooler-v2/spooler-v2#readme).
- `assets/site.css`: the look. The colours are the tokens from Spooler's `web/src/routes/layout.css`; see its [design guide](https://github.com/spooler-v2/spooler-v2/blob/dev/docs/design.md).
- `images/`: screenshots of the web demo, light and dark, and `og.png` for link previews.

A new project gets a card under **Projects** on the front page and, if it needs one, its own folder like `spooler/`. Add new pages to `sitemap.xml`.

The user guide is built from `guide/` on the Spooler repository's `v3` branch by `.github/workflows/pages.yml` and served at `/guide/` (daily, on every push here, or by hand).

The web demo stays at https://spooler-v2.github.io/spooler-v2/demo/ (built from the Spooler repo).
