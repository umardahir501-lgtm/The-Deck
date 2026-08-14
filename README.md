# The Deck — deploying it as your own app

This folder is a complete, self-contained web app (no server code, no build step).
It now saves its data with the browser's own storage instead of anything Claude-specific,
so it will work exactly the same wherever you host it.

You have three good options. All are free and take under 10 minutes.

---

## Option A — Netlify Drop (fastest, no account needed to try it)

1. Go to https://app.netlify.com/drop
2. Drag this whole folder (the one with `index.html`, `manifest.json`, `sw.js`, `icons/`) onto the page.
3. Netlify gives you a live URL immediately (e.g. `random-name-123.netlify.app`).
4. Create a free Netlify account if you want the URL to stay permanent and get a nicer name.

## Option B — GitHub Pages (best if you want to keep editing it over time)

1. Create a free GitHub account if you don't have one: https://github.com/signup
2. Create a new repository, e.g. `the-deck`.
3. Upload all the files in this folder to that repository (GitHub's web UI has an "Add file → Upload files" button — drag them in).
4. Go to the repo's **Settings → Pages**, set the source branch to `main` and folder to `/ (root)`, then save.
5. GitHub gives you a URL like `https://yourname.github.io/the-deck/`.

## Option C — Vercel

1. Create a free account at https://vercel.com
2. "Add New Project" → "Deploy" → drag and drop this folder (or connect it from a GitHub repo if you used Option B).
3. Vercel gives you a URL like `the-deck.vercel.app`.

---

## Installing it like a real app

Once it's hosted (any of the above), open the URL on your phone:

- **iPhone (Safari):** tap the Share icon → "Add to Home Screen." It gets its own icon and opens full-screen, no browser bar.
- **Android (Chrome):** tap the ⋮ menu → "Install app" or "Add to Home Screen."
- **Desktop (Chrome/Edge):** click the install icon (⊕) in the address bar.

This works because the app includes a `manifest.json` and a service worker (`sw.js`), which is
what makes browsers treat it as an installable, offline-capable app (a "PWA") instead of just
a bookmark.

## The app is password-locked

Cloud sync means the app now uses a real account (email + password) through Supabase
instead of a local device password. Log in once per device; your cards, favorites, and
reflections sync automatically everywhere you're signed in.

Use "Forgot password?" on the login screen, or "Reset" in Settings → Account once signed in,
to get a password reset link emailed to you — recovery is handled by Supabase, not stored locally.

## Where your data lives

Your cards live in a Supabase database tied to your account, protected by row-level security
so only you can ever read or write your own rows. A local copy is cached in the browser too,
so the app opens instantly and still shows your last-synced data if you're briefly offline —
but Supabase is the source of truth. Log into the same account on your phone and your laptop
and you'll see the same deck on both, updated automatically.
