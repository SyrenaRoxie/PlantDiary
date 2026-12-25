# The Plant Diary — notes for Claude (read before editing)

## What this is
- A personal plant journal: diary pages, photos, stickers, plant profiles, care tools, calendar.
- The whole app is ONE file: **`index.html`** (about 17 MB; most of that is built-in pictures and fonts as `data:` URLs).
- Live site (GitHub Pages, from `main` / root): https://syrenaroxie.github.io/PlantDiary/
- The owner usually asks for changes in plain English, often from an Android phone. Keep replies short and plain, and say how to see the change.

## The GitHub copy is the master copy
- The app was first built in a Claude chat and exported. From now on **edit `index.html` in this repo**. Never replace it with a fresh whole-file export from a chat, or changes made here are lost.
- Every change goes through a **branch + pull request**, which the owner merges. Pages republishes in 1–2 minutes; then hard-refresh (Ctrl+F5 on a computer; pull down to refresh on a phone).
- The file is huge. Make small, targeted edits (find a unique anchor, replace it). Never rewrite or re-paste the whole file, and never print the `data:` blobs.
- After editing, extract the `<script>` blocks and run `node --check` on each, so a syntax error can't blank the app. Test anything on screen in a browser at phone width.

## 📲 Installable app (PWA)
- `manifest.webmanifest` (name, colors `#2f5b38` / `#fcf6ee`, icons in `icons/`) + `sw.js` (the offline helper) + the `<link rel="manifest">` / icon tags in `index.html`'s head + a small registration `<script>` at the end of `index.html` (only on `https://*.github.io`, never in a downloaded copy).
- `sw.js`: pages are **network first** (a merged update shows up on the next open), with the saved copy when offline; icons / manifest are cache first. App updates need no change to `sw.js`. If `sw.js` itself or the list of saved files changes, bump `CACHE` (`plant-diary-v1` → `v2`).
- 📲 Install app button in the Data Manager row: it appears only when the browser offers installing (`beforeinstallprompt`). Otherwise Chrome's ⋮ → Install app / Add to Home screen.
- The diary is NOT in the service worker: it stays in the browser's own storage, which the installed app shares with the website.

## How saving works today
- Everything saves **in the browser**: localStorage plus IndexedDB, and the app calls `navigator.storage.persist()`. Nothing is uploaded anywhere.
- Data is per device and per browser, with no sync. It survives reloads, but not clearing site data, private windows, or a change of site address.
- Backups: **Add / Import drawer → Backup tab** → Save backup / **Restore / Segment Upload**. Restore accepts `.json` / `.txt` only. A backup holds the pages, album, stickers, sticker book and plants, with photos embedded.
- Changing storage keys or the backup format is a breaking change. Keep old backups restorable.
- **📦 Data Manager** (Backup tab, under Restore; code next to `bfBuildParts`, all `dm*`): 📷 every photo as a .zip (`Entries/<plant>/<date>_<title>.jpg`, `Photo Album/`, `Plants/` main photos, `Stickers/`; a stored zip, no library), 📊 entries CSV, 🌱 plants CSV (use `plants()` + `profile(name)`, not `state.profiles`, which only holds edits), 💾 storage check (counts, last backup, `navigator.storage.estimate` / `persisted`). Read-only: it never changes the book.

## Privacy — this repo is PUBLIC
- **Never commit a backup or "shared" export** (they hold personal notes and photos). `.gitignore` blocks `*backup*`, `*-shared-*` and `*.json`; keep it that way.
- Never put personal names, emails, addresses or private photos in code, commits or PRs.
- `index.html` has `<meta name="robots" content="noindex, nofollow">` so search engines don't list the site. Keep it.
- What anyone with the link sees: an empty app plus the built-in content (plant nicknames + dates in `ACQ_DEF`, plant and tool pictures). Never the owner's diary.
- A private repo does not hide a GitHub Pages site (on a free account, Pages turns off entirely). GitHub Pro ($4/mo) only hides the code.

## Next project: sign-in + cloud save (the owner's OWN Firebase project)
Goal: only the owner can open the diary; pages, plants, stickers and photos live in the cloud, sync across phone + computer, and are backed up automatically.

### A. What the owner sets up in the Firebase console (guide them step by step; easiest on a computer, signed in with THEIR Google account)
1. **Project:** https://console.firebase.google.com → Create a project → name `plant-diary` → Google Analytics OFF → Create.
2. **Sign-in:** Build → Authentication → Get started.
   - Sign-in method: **Google → Enable** (support email = theirs) → Save; **Email/Password → Enable** (the first switch only) → Save.
   - Settings → Authorized domains → **Add `syrenaroxie.github.io`**.
   - Settings → User actions → **untick "Enable create (sign-up)"** so strangers can't make accounts.
   - Users → **Add user**: their email + a strong password (saved in a password manager). That's the email login.
3. **Database:** Build → **Firestore Database** → Create → location **us-central1 / nam5 (United States)** → **production mode** (locked). Never "test mode".
4. **Photos:** Build → **Storage** → Get started → upgrade to **Blaze** (card on file; at about 50 MB expect $0) → same US region → production mode.
   - Then https://console.cloud.google.com/billing → Budgets & alerts → **$1 budget** with email alerts.
5. **Web app:** Project settings ⚙ → Your apps → **</>** → nickname `Plant Diary` → Hosting UNticked → Register → copy **`firebaseConfig`**.
   - It's public config, not a secret, and it's fine in `index.html`.
6. **Never ask for or accept:** their Google / Firebase password, or a service-account key. Neither is needed.

### B. What Claude builds (one PR per step; the owner merges each)
1. **Sign-in screen.**
   - Firebase JS SDK (modular, from `https://www.gstatic.com/firebasejs/…`) with the pasted `firebaseConfig`.
   - Google sign-in (popup; redirect fallback on phones) + email/password + "Forgot password" (`sendPasswordResetEmail`) + Sign out.
   - **Allowlist:** a constant `OWNER_UIDS` or `OWNER_EMAILS` — anyone else is signed out with a friendly message.
   - The app is hidden until signed in.
2. **Cloud save.**
   - Firestore: `users/{uid}/pages/{pageId}`, `users/{uid}/plants/{plantId}`, `users/{uid}/meta/{doc}` (album, stickers, sticker book, settings).
   - Storage: photos at `users/{uid}/photos/{plant-name-slug}/{date}_{pageId}_{n}.jpg`, using readable names, not bare IDs. Save the download URL + path on the page.
   - Compress photos before upload (the app's own image helpers; long edge about 1600 px, JPEG about 0.8).
   - Turn on Firestore offline persistence. Keep the existing local save as an offline cache.
   - On conflicts, the newest `updatedAt` per item wins. Never let a stale copy overwrite newer data.
3. **One-time import of the existing backup.**
   - The same Restore file (`.json`, about 40 pages, about 350 photos, about 50 MB) → upload the photos, write the docs.
   - Show progress, make it resumable, and skip what is already there, so running it twice doesn't duplicate anything.
4. **Security rules** — give the owner the exact text to paste: Firestore → Rules → Publish, and Storage → Rules → Publish.
   - Firestore: `match /users/{uid}/{document=**} { allow read, write: if request.auth != null && request.auth.uid == uid; }`, and nothing else readable.
   - Storage: the same `users/{uid}/**` match, plus `request.resource.size < 10 * 1024 * 1024 && request.resource.contentType.matches('image/.*')` on writes.
   - Keep the rules in this repo as `firestore.rules` / `storage.rules`, so they're versioned.
5. **Test before relying on it.**
   - Use a second test project or a test account first.
   - Mock Firebase in a Node / Playwright test at phone width.
   - Check: signing out hides everything; a non-owner account is refused; an import run twice doesn't duplicate; deleting a page removes its photos only when no other page uses them.
   - Tell the owner what was and wasn't tested.
6. **Afterwards:** keep Backup → Save backup working (export from the cloud) as an extra safety copy. Update this file and `README.md` with how it works.
- Cost watch: Firestore + Storage at this size fit the free amounts; the $1 budget alert is the safety net.

## Ownership
- The repo is owned by the app's owner (`SyrenaRoxie/PlantDiary`), transferred from `siglerventures` on 2026-12-25. `siglerventures` may be added back as a collaborator to help.
- The old address (`siglerventures.github.io/PlantDiary`) no longer serves the app. Browser-saved diaries don't follow an address change: restore from a backup at the new address.
- If the address ever changes again (a rename, a transfer or a custom domain), update the Firebase Authorized domains, the links here and `README.md`, and restore the diary once at the new address.
