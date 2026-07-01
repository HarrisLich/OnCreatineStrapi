# OnCreatine Strapi

Headless CMS for the [OnCreatine](https://gitlab.com/victorymenshealth/oncreatine) storefront.

## Stack

- **Strapi** 5.x (TypeScript)
- **SQLite** for local development (`.tmp/data.db`)
- **Remote**: `https://gitlab.com/victorymenshealth/oncreatinestrapi.git`

## Getting started

```bash
cp .env.example .env
npm install
npm run develop
```

Open the admin panel at [http://localhost:1337/admin](http://localhost:1337/admin) and create your first admin user on first run.

## Scripts

| Command | Description |
|---------|-------------|
| `npm run develop` | Start Strapi with auto-reload |
| `npm run start` | Start Strapi (production mode) |
| `npm run build` | Build the admin panel |
| `npm run strapi` | Strapi CLI |

## Environment

Copy `.env.example` to `.env` before running locally. Never commit `.env` — it is gitignored.

For production, use PostgreSQL or MySQL and set the database variables in your host environment (Vercel/Railway/Render/etc.).

## Related repos

- **Storefront**: `oncreatine` (SvelteKit + Stripe)
- **CMS**: `oncreatinestrapi` (this repo)
