# Namitha Manoj Unnithan — Static Portfolio

A clean, zero-dependency static portfolio website built with HTML, CSS, and vanilla JavaScript.

## Files

- `index.html` — Portfolio content and semantic structure
- `styles.css` — Responsive layout, typography, and light/dark theme styling
- `script.js` — Theme toggle, mobile navigation, scroll-reveal animations, and active section tracking

## Local Preview

Open `index.html` directly in a browser, or run a local static server from this folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploying to Free Static Hosts

Because this site requires no build step, you can upload or deploy this folder directly to static hosting platforms such as:

- **GitHub Pages / GitLab Pages**: Push `index.html`, `styles.css`, and `script.js` to a repository and enable Pages from the repository settings (root `/` directory).
- **Cloudflare Pages / Vercel / Netlify**: Connect your repository or drag-and-drop this folder (leave the build command empty and set the publish/output directory to `.`).
- **Surge.sh**: Run `npx surge .` inside this directory.
- **Firebase Hosting**: Run `firebase init hosting` (public directory: `.`) and `firebase deploy`.
- **Neocities / InfinityFree**: Upload `index.html`, `styles.css`, and `script.js` directly to the site's root/`htdocs` folder.
