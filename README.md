# sortant.com

Marketing site for **Sortant** — vision AI for poultry sorting (formerly Parvada).

Static one-page site served by **GitHub Pages** at https://sortant.com.

## Structure
- `index.html` — the landing page (self-contained: inline CSS, no build step, no dependencies).
- `CNAME` — custom domain (`sortant.com`) for GitHub Pages.
- `.nojekyll` — skip Jekyll processing; serve files as-is.
- `assets/`
  - `hero.mp4` / `hero.gif` — hero loop: chicks being detected as they fall (cropped 10% each side).
  - `hero_poster.jpg` — poster/placeholder frame for the hero video.
  - `social_square.mp4` / `social_square_poster.jpg` — 1:1 crops for social.
  - `mark.png` — brand mark (carried over from Parvada; symbol only, no wordmark).
  - `favicon.png` — chick glyph favicon.

## Local preview
```
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy
Pushing to `main` auto-publishes via GitHub Pages (deploy from branch → root).

## TODO
- Replace placeholder `hello@sortant.com` once the mailbox exists.
- Swap the Parvada-era mark for a finalized Sortant logo/wordmark when ready.
