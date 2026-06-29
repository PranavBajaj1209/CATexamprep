# CAT Prep Dashboard + Mobile Logger — Cloud Sync Setup

## What changed
There are now 4 files, ready to deploy as-is:
- `index.html` — the desktop dashboard (deploy this as your homepage)
- `log.html` — the mobile Quick Log tracker
- `setup.sql` — run once in Supabase
- This README

Both pages now link to each other:
- Dashboard sidebar has a **"📱 Quick Log"** link → `log.html`
- Quick Log header has a **"📊 Open full dashboard"** link → `index.html`
- On the dashboard, if it detects a small screen, a dismissible banner suggests opening Quick Log instead

They sync through a shared Supabase backend instead of only `localStorage`. Logging hours/tasks on mobile updates the desktop dashboard in real time (and vice versa), as long as both are signed in with the same email.

Local-only fallback: if you don't paste in Supabase keys, both apps still work
exactly as before (localStorage only, no sync, no login).

## 1. Create your Supabase project (5 min)
1. Go to https://supabase.com → New project (free tier is enough)
2. In **Project Settings → API**, copy:
   - `Project URL`
   - `anon public` key
3. In **SQL Editor**, paste the contents of `setup.sql` and run it. This creates
   the `app_state` table with row-level security so each user only sees their
   own data, and turns on realtime updates.
4. In **Authentication → Providers**, make sure **Email** is enabled (it is by
   default). This setup uses magic-link login (no password) — simplest for a
   small app like this.
5. In **Authentication → URL Configuration**, add the URL(s) you'll host the
   app at (e.g. `https://yourapp.vercel.app`) to "Redirect URLs" — otherwise
   the magic link won't redirect back properly.

## 2. Paste your keys into both files
Open `index.html` and `log.html` and find these two lines near the bottom of the `<script>`:

```js
const SUPABASE_URL = 'PASTE_YOUR_SUPABASE_URL_HERE';
const SUPABASE_ANON_KEY = 'PASTE_YOUR_SUPABASE_ANON_KEY_HERE';
```

Paste in the same values in **both files** — this is what makes them talk to
the same backend/account.

(Note: the anon key is meant to be public/client-side — security comes from
the RLS policies in `setup.sql`, not from hiding this key.)

## 3. Test locally
Just open `cat_dashboard.html` in a browser. You'll see a "Sign in to sync"
screen — enter your email, click the link in your inbox, and you're in.
Do the same on `cat_mobile_logger.html` (e.g. open it on your phone) with the
**same email** — log some hours, and refresh the dashboard to see it appear.

## 4. Host it
Easiest free option:
1. Push both files (plus any future assets) to a GitHub repo
2. Go to https://vercel.com → New Project → import the repo → Deploy
3. You'll get a URL like `yourapp.vercel.app`
4. `index.html` is served at `/` automatically and `log.html` at `/log.html`
   — no renaming needed. Add that deployed URL into Supabase's Redirect URLs
   (step 5 above) once you have it.

## 5. Selling it
Once it's hosted and synced, a simple monetization path:
- Add a `paid` flag to the `app_state.data` JSON (or a separate `subscribers`
  table) and gate dashboard sections behind it
- Use **Stripe Checkout** or **Lemon Squeezy** for payment — on successful
  payment, a webhook flips `paid: true` for that `user_id`
- CAT prep runs on a predictable annual cycle, so a flat one-time price
  ("CAT 2026 Prep Tracker — ₹499") tends to convert better than a subscription
  for this kind of tool, since the urgency is naturally time-boxed

I can help you build the Stripe paywall step next if you want — just say so.
