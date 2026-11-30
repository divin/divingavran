# 🏠 divingavran.com

**divingavran.com is my personal website** — a portfolio and blog built with [Zola](https://www.getzola.org) and published at <https://www.divingavran.com> via GitHub Pages. It hosts an about page, blog posts, my apps and games, music, media lists, and a journey timeline.

## 🗂️ Structure

- `content/` — Markdown sections and posts (about, blog, apps, games, music, media, journey)
- `templates/` — Zola templates: `base.html`, reusable `components/` (navbar, header, footer, project cards), `macros/`, and `pages/`
- `sass/` — stylesheets, compiled by Zola into a single `main.css`; colors and fonts come from CSS custom properties defined in `sass/base/_variables.scss`
- `static/` — icons, web manifest, and client-side scripts

## 🚀 Local development

Prerequisite: [Zola 0.23.6](https://www.getzola.org) (installed via your package manager or `brew install zola`).

From the repository root:

```sh
just serve    # dev server with live reload, reachable on the LAN (port 1111)
just check    # build + verify all pages are present in public/
just build    # production build into public/
just preview  # serve the already-built site
just clean    # remove build artifacts
```

## 🚢 Deployment

The site is built and published automatically: on every push to `main`, GitHub Actions builds with Zola (`.github/workflows/deploy-site.yaml`) and deploys `public/` to GitHub Pages.

## 📄 License

Licensed under the [GNU Affero General Public License v3.0](LICENSE) — you may use, modify, and distribute this codebase, and anything building on it must share its source. See the license file for complete details.

## 📬 Contact

Questions or suggestions? Open an issue in this repository or reach me through the contact page on the website.
