# handstand.in

Landing page for **HANDSTAND Gym & Power Fitness™** (Goa). Single static page — `index.html` with Tailwind via CDN. No build step.

## Local preview
Open `index.html` in a browser, or:
```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Add your assets
- **Logo** → drop your file at `images/logo.png` (PNG with transparent bg looks best). Hero + favicon use it. If missing, the hero falls back to the text wordmark automatically.
- **Photos** → add to `images/` and reference in `index.html` wherever you want.

## Things you can edit in `index.html`
- **About copy** — the paragraph under "Train Hard. Stand Strong." (marked with `TODO`).
- **Phone / WhatsApp** — currently:
  - Vasco: `+91 97642 37990`
  - Margao: `+91 95118 17495`
  - (swap if the location mapping is reversed)
- **Map embeds & directions** — use the live Google Maps place links; no API key needed.

## Deploy to GitHub Pages
1. Push to GitHub: `git push origin main`
2. Repo → **Settings → Pages → Source: Deploy from a branch → `main` / `root`**.
3. The `CNAME` file already points to `handstand.in`.

### DNS (at your domain registrar)
For the apex domain `handstand.in`, add four **A** records pointing to GitHub Pages:
```
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```
Optionally add a **CNAME** record for `www` → `prajyotpro.github.io`.

After DNS propagates, enable **Enforce HTTPS** in Settings → Pages.

> Note: this repo's default branch is currently `master`. Either push a `main` branch, or set the Pages source branch to `master` to match.
