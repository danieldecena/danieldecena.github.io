# portfolio

Personal one-page portfolio site — Daniel Decena, Marketing Automation & Operations.

- **Stack:** static HTML/CSS/JS. No build step, no framework, no dependencies.
- **Deploy:** GitHub Pages from `main` (repo `danieldecena/danieldecena.github.io`), served at `danieldecena.com` via `CNAME`.
  `.nojekyll` is present — Pages serves files as-is, no Jekyll processing.
- **Entry point:** `index.html` (self-contained — styles are inlined in a `<style>`
  block; light/dark follows the visitor's device).
- **Images:** `fish-map.jpg` and `fish-site.jpg` are used by the page; `og.png` is the link preview.
- **Resume PDF** (`Daniel_Resume.pdf`) is a linked asset, not generated here.

## Working here

- Edit `index.html` directly; open the file in a browser to verify.
- Keep it dependency-free — do not add a bundler or framework.
- Commit to `main` and push; Pages redeploys automatically.
