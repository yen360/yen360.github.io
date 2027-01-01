# yen360.github.io

Personal portfolio site for Steven Tan — senior engineer, industrial automation, Singapore.
Live at https://yen360.github.io/ (GitHub Pages, served from the `master` branch).

## Structure

- `index.html` — the whole portfolio page. Single static file, inline CSS, no build step.
- `404.html` — not-found page in the same style.
- `images/avatar.png` — memoji avatar (244×244, displayed at 122px).
- `images/bg.jpg` — background photo under the peach/cyan gradient.
- `assets/` — legacy template assets (HTML5 UP "Identity", CCA 3.0; see `LICENSE.txt` and
  `README.txt`). The current page no longer loads them; they are kept for rollback/reference
  and can be removed in a follow-up cleanup.

## Editing

Edit `index.html` directly and push to `master`; GitHub Pages redeploys automatically.
There is no build step, no JavaScript framework, and no dependency to install.
The only third-party requests are Google Fonts (Source Sans Pro) and Google Analytics.

## Notes

- Contact is LinkedIn-only by design; no public email or CV.
- Canonical and Open Graph tags point at https://yen360.github.io/ — update them if a
  custom domain is ever attached.
