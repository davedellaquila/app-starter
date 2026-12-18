# 🧩 App Starter

A copyable skeleton for Dave's app ideas, built to Buddy-system fleet
standards. Copy the folder, rename it, and the boring parts are already
done: the shell, the list UX, the (optional) Firestore database layer,
admin sign-in, starter security rules, and the spin-up checklist below.

**Lean by design** — one `index.html` (shell + data layer), one vendored
component (`buddy-admin.js`), one `firestore.rules`, this README. No
build step, no framework. It runs in **demo mode** (data in the browser)
with zero configuration, and goes live when you paste in a Firebase
config.

## What's in the box

| File | What it is |
|---|---|
| `index.html` | The whole app: theme-aware shell, demo list, data layer, self-update check. The Firebase config block sits at the top of the script, fenced with ★ marks. |
| `buddy-admin.js` | Vendored copy of the shared BuddyAdmin component (Google sign-in + admin-only reveal). Refresh it from `buddy-system/s/buddy-admin.js` when the pattern updates. |
| `firestore.rules` | Starter rules: shared `isAdmin()` (Dave's email, one named value), public read of published + not-deleted records, signed-in writes, admin-only hard delete, one worked example collection (`items`). |
| `version.txt` | The BUILD stamp's twin — bump both together on every ship. |
| `.firebaserc` | Pins the repo's Firebase project. Replace `YOUR-PROJECT-ID` once. |
| `favicon.*`, `apple-touch-icon.png`, `icon-512.png` | The standard six-file favicon set (🧩 on cream). Regenerate with your app's emoji at branding time. |

Inherited standards, already wired: favicon set + link tags ·
self-update check (BUILD stamp, bumped on every sync) · theme-aware
(light/dark) styling · search at ≥16px with a bordered-circle ✕ that
clears only the search · **Cmd-F / Ctrl-F focuses the text filter**
(instead of the browser's native find) · **Enter in the text filter
scrolls to the top of the results** (typing and the ✕ never scroll) · a **hash-routed detail view**
per record — tap a card for the full record, Back returns to the list
with search, pills, and scroll exactly as left, the open detail
survives the self-update reload, and admin **Edit** (the wrapper's
`update()`) and **Delete** (soft-delete) live in the detail view ·
pill filters with faceted counts where
deselecting a pill reselects that group's **All** pill · "Showing X
of Y" · empty states that name the blocker with a one-tap escape.

The data layer (`DB` in `index.html`) speaks one contract in both
modes — `list()` (public view: `status == 'published'` and
`deleted_at == null`; admin view: everything), `add()`, `update()`,
`remove()` (soft-delete: stamps `deleted_at`, never destroys). Records
carry `status` and `deleted_at` from birth, per fleet convention.

## Spin-up checklist

1. **Copy it.**
   ```
   gh repo create YOUR-APP --template davedellaquila/app-starter --public --clone
   cd YOUR-APP
   ```
   (Or clone this repo and push it somewhere new — it's just files.)
   Turn on GitHub Pages for the repo (Settings → Pages → main branch,
   root) when you want it on the web.

2. **Pick a Firebase project** (see the guide below). New app, new
   data? A **fresh project** is the default. In the
   [Firebase Console](https://console.firebase.google.com): add the
   project → create a **Firestore Database** → **Authentication** →
   Sign-in method → **enable Google** → Settings → **Authorized
   domains** → add `davedellaquila.github.io` (and keep `localhost`).

3. **Paste the config.** Console → Project settings → Your apps →
   register a **Web app** → copy its config values into the ★-fenced
   `FIREBASE_CONFIG` block in `index.html` (`apiKey`, `authDomain`,
   `projectId`, `appId`). Rename `COLLECTION` there if your app calls
   its records something else, and the matching collection name in
   `firestore.rules`.

4. **Deploy the rules — from your Mac** (deploys always run from
   Dave's Firebase-authed machine, never from a VM):
   ```
   cd ~/projects/YOUR-APP
   ```
   First replace `YOUR-PROJECT-ID` in `.firebaserc`, then:
   ```
   firebase deploy --project YOUR-PROJECT-ID --only firestore:rules
   ```
   The `.firebaserc` pin + the explicit `--project` flag together make
   the wrong-project deploy from Dec 16, 2026 impossible to repeat.

5. **Brand it.** `<title>`, header name + tagline, the 🧩 mark, theme
   colors in the `:root` tokens, a fresh favicon set with your app's
   emoji, your categories in `CATEGORIES` / `CATEGORY_LABEL`, and your
   record shape in the data layer + rules.

6. **First BUILD bump, then ship.** Set `BUILD` in `index.html` and
   `version.txt` to the same new stamp (`YYYYMMDD.HHMM`), commit,
   push. Every later sync bumps both again — a change shipped without
   a bump is invisible to installed copies.

## Which Firebase project?

Dave already runs three. Borrow deliberately, or start fresh:

| Project | Belongs to | Use it when… |
|---|---|---|
| `fiddletown-events` | The Fiddletown Gazette world — events, places, polls | The new app is part of that world and its data belongs beside events/locations. |
| `buddy-server-40a5a` | Buddy-system backends (Cabin Checklist, the githubWrite function) | The app is really a buddy tool, or needs the Cloud Functions that live there. |
| `expense-tracker-510000` | Money Buddy | **Never borrow this one.** It holds Dave's financial data; its rules are owner-only by design. |
| **A fresh project** | The new app | Default for anything standalone: its own users, data lifecycle, and rules, on the free Spark tier. |

Whichever you choose: one app, one repo, one `.firebaserc` pin, and
the admin email lives in exactly two places that must agree —
`isAdmin()` in `firestore.rules` and `DEFAULT_ADMIN_EMAIL` in
`buddy-admin.js` (both ship as `dave@dellaquila.com`).

## Demo mode

With the config block empty, the app seeds six sample items into the
browser's localStorage and everything works — search, pills, admin
writes once a config exists — except sign-in, which politely reports
that it activates with a Firebase config. Demo data is per-browser and
disposable; going live doesn't migrate it.
