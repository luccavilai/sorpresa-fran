# Para vos

Sitio estático (PWA) — sin build, sin dependencias.

## Deploy en Vercel

1. Subir este repo a GitHub.
2. En Vercel: **Add New → Project → Import** el repo.
3. Framework preset: **Other**. No tocar nada más. Deploy.

## Estructura

- `index.html` — toda la app
- `manifest.json` — manifest de la PWA
- `sw.js` — service worker (cache offline)
- `icons/` — íconos de la app
