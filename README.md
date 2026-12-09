# Moin's Style Studio: backend

The API shared by the Moin's Style Studio website ([Moinstyle](https://github.com/thisalkekirideniya-ui/Moinstyle)) and admin panel ([Moinstyle-admin](https://github.com/thisalkekirideniya-ui/Moinstyle-admin)): site content, booking requests, photos and admin accounts. Node 20.12+ and Express.

- Data is stored in **Supabase** (table `admin_documents`, created by [supabase.sql](supabase.sql)). Without Supabase settings it falls back to files in `storage/`.
- Photo uploads go to **Cloudinary**. Without Cloudinary settings they are saved in `storage/uploads` and served at `/images/u/`.

## Setup

```bash
npm install
cp .env.example .env    # then fill in the values; .env is never committed
npm run dev             # http://localhost:4000
```

Run `supabase.sql` once in the Supabase SQL Editor before the first start.

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Start with auto-restart on changes |
| `npm start` | Start for production |
| `npm run reset-password` | Reset an admin user's password |
| `npm run sync-images -- <website>/public/images` | Refresh the list of the website's built-in photos |

See `.env.example` for every setting (`CORS_ORIGINS`, `SESSION_SECRET`, `COOKIE_SAMESITE`, `TRUST_PROXY`, ...).

## Deploy to Vercel

Set the Vercel project's **Root Directory** to `Moinstyle-backend`. The root `index.js`
exports the Express app for Vercel; the API paths remain `/api/...` (for example,
`/api/colour-records`).

Vercel's filesystem is not persistent, so configure these project environment variables:

- `SUPABASE_URL` and `SUPABASE_SECRET_KEY` for data and admin accounts. Run `supabase.sql`
  in the Supabase SQL Editor first.
- `SESSION_SECRET` to sign admin session cookies.
- `ADMIN_PASSWORD` to create the first admin account when the database has no users.
- `CLOUDINARY_URL` for persistent photo uploads.
- `CORS_ORIGINS` with the exact deployed website and admin-panel origins. For cross-site
  deployments, set `COOKIE_SAMESITE=None`; also set `TRUST_PROXY=1`.

The backend fails at startup on Vercel if Supabase or `SESSION_SECRET` is missing, rather
than silently falling back to temporary local files. Photo uploads return an explicit error
if Cloudinary is not configured. After deployment, check `/` for the API health response
and `/api/content` for the site content.
