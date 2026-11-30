# Justin Chong — Portfolio

Personal site for Justin Chong, a technical lead working across backend, platform and AI/data products.

**Live site:** <https://justincqz.com/>

## Contents

- **Introduction**: name, role, summary and résumé link, with a short facts column (availability, location, education, research).
- **Experience**: Aival, the most recent and main role.
- **Work**: Metalynx Scatter (a small interactive re-creation of its 3D view on synthetic data) and Kikan (a gallery of real screenshots: a lead plan review, then drafts, a build session, checks and results; each opens in an accessible lightbox).
- **Other experience**: independent contract work, Emotech and Netcraft.
- **Skills and contact**.

The visual motif is a point on a hairline: the portrait is drawn as a dot field from `portrait.jpg` (canvas at 2x or more, with the blue background keyed out, skin mid-tones cleared and a greyscale image fallback), and sections, experience entries, the facts column and the Kikan captions use the same point.
- **Résumé**: `assets/Justin_Chong_CV.pdf`.

## Project structure

- `index.html`: the whole site. Static HTML, CSS and a small inline script; no build step.
- `assets/fonts/`: self-hosted IBM Plex Sans and Mono (latin subset, SIL Open Font License; see `OFL.txt`).
- `assets/images/`: portrait and Kikan screenshots as WebP (`kikan-*.webp` at 1600px wide for desktop, `kikan-*-m.webp` captured from Kikan’s own mobile layout at 780px wide).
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

- Layout at 1440 × 900, 390 × 844 and 320 wide, with no horizontal scroll.
- Scatter: hidden classes stay hidden across colour modes; only Reset clears them.
- Keyboard navigation, visible focus and reduced motion.
