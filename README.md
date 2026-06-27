# Defence Orbit — Website (Vite + React)

This is the Defence Orbit homepage, packaged as a standalone Vite + React project.

## Run locally

```bash
npm install
npm run dev
```

Open the URL Vite prints (usually http://localhost:5173).

## Build for production

```bash
npm run build
```

This creates a `dist/` folder with optimized static files (HTML, CSS, JS) ready to deploy anywhere.

## Deploy — fastest options

### Option A: Vercel (recommended)
1. Go to https://vercel.com and sign up (free).
2. Click "Add New Project" → "Upload" (or push this folder to a GitHub repo and import it).
3. Vercel auto-detects Vite. Click Deploy.
4. You'll get a live URL like `defence-orbit.vercel.app` in under a minute.
5. To use your own domain, go to Project → Settings → Domains and add it.

### Option B: Netlify
1. Go to https://app.netlify.com/drop
2. Run `npm run build` locally first.
3. Drag the generated `dist` folder into the Netlify Drop page.
4. You get an instant live link. Add a custom domain under Site Settings → Domain management.

### Option C: GitHub Pages
1. Push this project to a GitHub repo.
2. Run `npm run build`.
3. Deploy the `dist` folder using the `gh-pages` package or GitHub Actions.

## Project structure

```
defence-orbit/
├── index.html          # HTML entry point, meta tags, SEO basics
├── package.json        # Dependencies and scripts
├── vite.config.js       # Vite + React plugin config
├── public/
│   └── favicon.svg
└── src/
    ├── main.jsx          # React root render
    ├── App.jsx           # Full homepage (hero, news, sections, footer)
    └── index.css         # Global reset styles
```

## Notes

- Fonts (Source Serif 4, Inter, IBM Plex Mono) load from Google Fonts at runtime — no local font files needed.
- Icons come from `lucide-react`, included in `package.json`.
- This is currently a single homepage. Additional pages (NDA syllabus, weapon detail, etc.) can be added as new components and wired up with a router (e.g. `react-router-dom`) when ready.
