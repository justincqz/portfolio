# Justin Chong — Portfolio

Personal site for Justin Chong, a technical lead working across backend, platform and AI/data products.

**Live site:** <https://justincqz.com/>

## Contents

- **Experience**: Aival, independent contract work, Emotech, Netcraft.
- **Projects**: Metalynx Scatter (with a small interactive re-creation of its 3D view on synthetic data) and Kikan (activity-feed screenshot).
- **Skills, education and contact**.
- **Résumé**: `assets/Justin_Chong_CV.pdf`.

## Project structure

- `index.html`: the whole site. Static HTML, CSS and a small inline script; no build step.
- `assets/fonts/`: self-hosted IBM Plex Sans and Mono (latin subset, SIL Open Font License; see `OFL.txt`).
- `assets/images/`: portrait and Kikan screenshot.
- `assets/favicon.svg`, `assets/apple-touch-icon.png`: icons.
- `planning/`: early design and content notes.
- `.github/workflows/pages.yml`: GitHub Pages deployment.

## Run locally

```bash
python3 -m http.server 4175 --bind 127.0.0.1
```

Open <http://127.0.0.1:4175/>.

## Deploy

The workflow deploys the repository root to GitHub Pages whenever `main` changes. In **Settings → Pages**, set **Source** to **GitHub Actions**.

## Checks before publishing

- Layout at 1440 × 900 and 390 × 844.
- Keyboard navigation, visible focus and reduced motion.
