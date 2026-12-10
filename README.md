# BeeMap Kazakhstan v1.8 — public deployment build

A static website for Vercel. The Phantom image/logo has been removed completely.

## 1) Remove the map API-key placeholder

The map now uses the public OpenStreetMap tile endpoint:

`https://tile.openstreetmap.org/{z}/{x}/{y}.png`

It does not require an API key. CARTO tile URLs have been removed from the application. The attribution link is visible on the map. Please respect the OpenStreetMap tile usage policy and do not bulk-download tiles.

The dark theme recolors the map tile pane locally; it does not switch to a separate tile provider.

## 2) Configure Supabase

Open `config.js` and The supplied project URL and publishable key are already filled in `config.js`. Do not replace them unless you change Supabase projects.

Do **not** use `service_role`, secret, or private keys in browser code.

Then open Supabase → SQL Editor and run the complete `supabase_schema.sql` file.

In Supabase Authentication settings:

1. Enable Email provider.
2. Set Site URL to your deployed Vercel URL.
3. Add the Vercel URL to Redirect URLs.
4. Decide whether email confirmation should be required.

Public visitors can read approved observations and approved community posts. Registration is open through the account panel. Authenticated users can submit observations and stories for moderation. The existing RLS rules prevent anonymous users from writing to protected tables.

For real-world launch, create a moderator/admin policy or approve entries through the Supabase dashboard. Do not disable RLS to make the site appear to work.

## 3) Deploy to Vercel

This project is a static site; no build command is needed.

### Dashboard deployment

1. Sign in to Vercel.
2. Choose **Add New → Project** and import the Git repository containing this folder, or use Vercel CLI from the folder.
3. Framework Preset: **Other**.
4. Build Command: leave empty.
5. Output Directory: `.` (project root).
6. Deploy.

### CLI deployment

Install Node.js, then run:

```bash
npm i -g vercel
vercel login
vercel --prod
```

Run the command from this folder. After deployment, add the resulting URL to Supabase Auth → URL Configuration.

## Files

- `index.html` — website.
- `config.js` — Supabase URL and public anon/publishable key placeholders.
- `supabase_schema.sql` — database tables, storage bucket, and RLS policies.
- `vercel.json` — static hosting headers.

## Important limitations

I cannot publish to your Vercel account from this chat because no Vercel account authorization/deployment connection is available here. The project is prepared for one-click import or `vercel --prod`; a real live URL will exist only after you authenticate and deploy it.
