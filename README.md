# Brown Butter — website

Static site in `public/` (one `index.html` + `assets/`), served by Cloudflare Workers static assets (`wrangler.jsonc`). No build step.

## Before going live
- Menu lives in the `products` array in `public/index.html` (name, description, price, image, card colours). Update it each season.
- Product cutouts: `public/assets/products/*.webp` (transparent). Photos: `public/assets/photos/`.
- WhatsApp number: `const WA` in `public/index.html`.

## Deploy (Cloudflare)
Connected to Cloudflare via Git: every push to `main` runs `npx wrangler deploy` and goes live at https://brownbutter.ganendrabn.workers.dev
