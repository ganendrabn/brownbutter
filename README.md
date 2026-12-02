# Brown Butter — website

Static site (one `index.html` + `assets/`). No build step.

## Before going live
- Menu lives in the `products` array in `index.html` (name, description, price, image, card colours). Update it each season.
- Product cutouts: `assets/products/*.webp` (transparent). Photos: `assets/photos/`.
- WhatsApp number: `const WA` in `index.html`.

## Deploy (Cloudflare)
Push this folder to GitHub → Cloudflare Workers & Pages → Create → Pages → connect repo.
Build command: none · Output directory: `/`
