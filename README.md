# coden880-ship-it.github.io

Personal homepage of **Wafiq Zakaria**, a final-year Software Engineering student at Sungkyunkwan University (SKKU).

**Live site:** https://coden880-ship-it.github.io

## Sections

- About
- Education
- Projects
- Interests
- Contact

## Tech

A single static page (`index.html`) written in plain HTML and CSS, with no framework, build step, or template. The page has a responsive layout, supports dark mode through `prefers-color-scheme`, and uses an inline SVG favicon.

## Run locally

```bash
git clone https://github.com/coden880-ship-it/coden880-ship-it.github.io.git
cd coden880-ship-it.github.io
python3 -m http.server 8000
# open http://localhost:8000
```

Or just open `index.html` in a browser.

## Edit

All content and styles are in `index.html`:

- **Text:** each section is a `<section id="...">` block (`about`, `education`, `projects`, `interests`, `contact`).
- **Projects:** copy an `<article class="card">` block to add a project.
- **Colors:** change the CSS variables at the top of the `<style>` block (`--accent`, `--bg`, etc.).

## Deploy

GitHub Pages deploys from the `main` branch root (Settings → Pages → Source: *Deploy from a branch*, `main` / `/ (root)`). Every push to `main` redeploys the site.

## Contributing

Issues and pull requests that improve how the site works or looks are welcome. Please open an issue for anything that touches personal content (bio, education, projects, interests).

## Credits

Written from scratch, without a template. Drafted with help from Claude (Anthropic), an AI assistant.
