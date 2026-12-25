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

## How saving works today
- Everything saves **in the browser**: localStorage plus IndexedDB, and the app calls `navigator.storage.persist()`. Nothing is uploaded anywhere.
- Data is per device and per browser, with no sync. It survives reloads, but not clearing site data, private windows, or a change of site address.
- Backups: **Add / Import drawer → Backup tab** → Save backup / **Restore / Segment Upload**. Restore accepts `.json` / `.txt` only. A backup holds the pages, album, stickers, sticker book and plants, with photos embedded.
- Changing storage keys or the backup format is a breaking change. Keep old backups restorable.

## Privacy — this repo is PUBLIC
- **Never commit a backup or "shared" export** (they hold personal notes and photos). `.gitignore` blocks `*backup*`, `*-shared-*` and `*.json`; keep it that way.
- Never put personal names, emails, addresses or private photos in code, commits or PRs.
- `index.html` has `<meta name="robots" content="noindex, nofollow">` so search engines don't list the site. Keep it.
- What anyone with the link sees: an empty app plus the built-in content (plant nicknames + dates in `ACQ_DEF`, plant and tool pictures). Never the owner's diary.
- A private repo does not hide a GitHub Pages site (on a free account, Pages turns off entirely). GitHub Pro ($4/mo) only hides the code.

## Planned next: sign-in + cloud save (the owner's OWN Firebase project)
Goal: only the owner can open the diary, and pages + photos sync across devices with automatic backup.
1. The owner creates a Firebase project with their Google account:
   - Authentication → Google → Enable; Authorized domains → add `syrenaroxie.github.io`.
   - Firestore or Realtime Database.
   - Storage: needs the Blaze plan with a card on file. Expected cost at this size is about $0; add a $1 budget alert.
   - Web app → `firebaseConfig`. It is public config, not a secret.
2. The app adds:
   - a Google sign-in screen that allows only the owner's account;
   - saving pages / plants / stickers to the database and photos to Storage, in readable folder names (no bare IDs);
   - security rules so only that account can read or write;
   - a one-time import of the existing backup (about 40 pages, about 350 photos, about 50 MB) into the cloud;
   - the local save kept as an offline copy.
3. Build it in steps, one PR each, and test on a copy of the real diary before it's relied on.
- Secrets (if any are ever needed) never go in this repo — `firebaseConfig` is fine, service-account keys are not.

## Ownership
- The repo is owned by the app's owner (`SyrenaRoxie/PlantDiary`), transferred from `siglerventures` on 2026-12-25. `siglerventures` may be added back as a collaborator to help.
- The old address (`siglerventures.github.io/PlantDiary`) no longer serves the app. Browser-saved diaries don't follow an address change: restore from a backup at the new address.
- If the address ever changes again (a rename, a transfer or a custom domain), update the Firebase Authorized domains, the links here and `README.md`, and restore the diary once at the new address.
