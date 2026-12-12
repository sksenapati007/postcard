# Postcard (offline PWA)

Static files only: no build step and no server code.

Deploy: upload this folder to any HTTPS static host (GitHub Pages, Cloudflare Pages, Netlify, Vercel, Fly.io).
Run locally: `npx serve .`, then open http://localhost:3000. Service workers need https or localhost.

After you change a file, bump `V` in sw.js (postcard-v2, …) so installed copies pick up the update.
Fonts: Caveat, Dancing Script, Great Vibes, Kalam and La Belle Aurore are SIL OFL. Homemade Apple is Apache 2.0. All are bundled from @fontsource.
