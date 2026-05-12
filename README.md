# castrosignals.github.io

Tiny redirect site. The bare domain <https://castrosignals.github.io/> forwards visitors to my portfolio at <https://gabcas28.github.io/portfolio/>.

## How it works

`index.html` performs three redundant redirects so every browser scenario lands somewhere useful:

1. **JavaScript** — `window.location.replace(...)` fires immediately when JS is enabled.
2. **Meta refresh** — `<meta http-equiv="refresh" content="0; url=...">` covers the no-JS case.
3. **Visible link** — a paragraph with an anchor as the last-resort fallback.

`<link rel="canonical">` tells search engines the canonical destination so this repo doesn't dilute portfolio SEO.

## Deploy

GitHub Pages serves `index.html` at the root of the `castrosignals` user account. Enable Pages on this repo (Settings → Pages → Deploy from a branch → `main` / `/`).

## Update the destination

If the portfolio ever moves, change the URL in three places inside `index.html`:

- `<meta http-equiv="refresh" content="0; url=...">`
- `<link rel="canonical" href="...">`
- `window.location.replace('...')`
- (Optional) the anchor `<a href="...">` in the body fallback.

## License

MIT.
