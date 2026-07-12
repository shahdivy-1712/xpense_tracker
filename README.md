# Deploying Ledger

Two parts: a free Supabase backend (your data), and free GitHub Pages hosting (the app itself).

## 1. Supabase — your database

1. Go to supabase.com → sign up → **New project**. Any name/region, set a DB password, wait ~1 min.
2. Left sidebar → **SQL Editor** → **New query**. Paste and run:

```sql
create table public.expenses (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null default auth.uid(),
  date date not null,
  category text not null,
  amount numeric not null,
  note text,
  created_at timestamptz not null default now()
);

create table public.incomes (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null default auth.uid(),
  month text not null,
  amount numeric not null,
  note text,
  created_at timestamptz not null default now()
);

create table public.settings (
  user_id uuid primary key default auth.uid(),
  currency text not null default '₹'
);

alter table public.expenses enable row level security;
alter table public.incomes enable row level security;
alter table public.settings enable row level security;

create policy "own expenses" on public.expenses for all using (auth.uid() = user_id) with check (auth.uid() = user_id);
create policy "own incomes" on public.incomes for all using (auth.uid() = user_id) with check (auth.uid() = user_id);
create policy "own settings" on public.settings for all using (auth.uid() = user_id) with check (auth.uid() = user_id);
```

3. **Project Settings → API** → copy the **Project URL** and the **anon public** key.
4. Open `index.html` in this folder, find near the top of the `<script>` block:

```js
const SUPABASE_URL = 'YOUR_SUPABASE_PROJECT_URL';
const SUPABASE_ANON_KEY = 'YOUR_SUPABASE_ANON_KEY';
```

   Replace both placeholder strings with the values you copied. Save the file.

5. **Authentication → URL Configuration** in Supabase: add the GitHub Pages URL you'll get in step 2 below (e.g. `https://yourname.github.io/ledger/`) to **Redirect URLs**, so the magic-link email sends people back to the right place. You can add this after step 2 once you know the URL, then re-save.

## 2. GitHub Pages — hosting

1. Create a new **public** repo on GitHub, e.g. `ledger`.
2. Upload all files from this folder (`index.html`, `manifest.json`, `service-worker.js`, `icon-192.png`, `icon-512.png`) to the repo root — either drag-and-drop in the GitHub web UI ("Add file → Upload files") or via git.
3. Repo → **Settings → Pages** → under "Build and deployment", set **Source: Deploy from a branch**, **Branch: main**, folder **/ (root)** → Save.
4. Wait ~1 minute, then your app is live at `https://yourusername.github.io/ledger/`.
5. Go back to Supabase → **Authentication → URL Configuration** and add that exact URL to **Redirect URLs** (and as the **Site URL**), so magic-link sign-in redirects correctly.

## 3. Install it on your Android phone

1. Open the GitHub Pages URL in Chrome on your phone.
2. Sign in with your email (you'll get a magic link — tap it from your inbox on the same phone).
3. Chrome menu (⋮) → **Add to Home screen** / **Install app**. It'll launch full-screen, icon and all, like a native app.

## Notes

- Your data lives in your own Supabase project — only you can read it (enforced by the Row Level Security policies above), and it syncs across any device you sign into.
- The `anon` key is meant to be public in client code; it has no power on its own without a signed-in session and the RLS policies.
- If you ever want to reset all data, you can truncate the tables from the Supabase SQL Editor: `truncate public.expenses, public.incomes, public.settings;`
