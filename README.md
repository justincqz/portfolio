# Justin Chong — Portfolio

Personal site for Justin Chong, a technical lead working across backend, platform and AI/data products.

**Live site:** <https://justincqz.com/>

## Contents

- **Experience** (straight after the introduction): Aival first, then independent contract work, Emotech, Netcraft and Imperial. Each entry carries its span on a shared 2017–2026 track.
- **Work**: Metalynx Scatter (a small interactive re-creation of its 3D view on synthetic data) and Kikan (activity-feed screenshot with a short reading of two issues).
- **Skills and contact**.

The visual motif is a point on a hairline: the portrait is drawn as a dot field from `portrait.jpg` (canvas at 2x or more, with the blue background keyed out and a greyscale image fallback), sections open with a dotted rule, and the experience tracks use the same dots.
- **Résumé**: `assets/Justin_Chong_CV.pdf`.

## Project structure

- `index.html`: the whole site. Static HTML, CSS and a small inline script; no build step.
- `assets/fonts/`: self-hosted IBM Plex Sans and Mono (latin subset, SIL Open Font License; see `OFL.txt`).
- `assets/images/`: portrait and Kikan screenshot (full and a narrow crop for small screens).
- `assets/favicon.svg`, `assets/apple-touch-icon.png`: icons.
- `planning/`: early design and content notes (not deployed).
- `.github/workflows/pages.yml`: GitHub Pages deployment.

## Run locally

```bash
python3 -m http.server 4175 --bind 127.0.0.1
```

Open <http://127.0.0.1:4175/>.

## Deploy

The workflow copies only `index.html`, `assets/`, `CNAME` and `.nojekyll` into `_site/` and deploys that to GitHub Pages whenever `main` changes. In **Settings → Pages**, set **Source** to **GitHub Actions**.

## Checks before publishing

- Layout at 1440 × 900 and 390 × 844.
- Keyboard navigation, visible focus and reduced motion.
