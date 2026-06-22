# Marketing Forge — Deploy & Share Guide

This folder is a complete installable web app (PWA). Host it once, share the link, and
colleagues can use it in any browser or "install" it like a real app.

**What's in this folder (keep these together, don't rename):**

- `index.html` — the app
- `manifest.webmanifest` — makes it installable
- `sw.js` — service worker (offline support; cache name `marketing-forge-v1`)
- `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` — app icons (blue "M")
- `.nojekyll` — tells GitHub Pages to serve files as-is

---

## Deploy to GitHub Pages (same as Prompt Forge)

1. **github.com/new** → name it `marketing-forge` → set **Public** → Create.
2. On the new repo page → **"uploading an existing file"** → drag in **all the files inside this folder** (so `index.html` is at the repo root) → **Commit changes**.
   - Include the hidden `.nojekyll` file. If Finder hides it, press **Cmd+Shift+.** to show hidden files before dragging.
3. Repo → **Settings → Pages** → Source: **Deploy from a branch** → Branch **main**, folder **/(root)** → **Save**.
4. Wait ~1 minute. Your link appears at the top: `https://YOURNAME.github.io/marketing-forge/`.

Share that link. To update later: re-upload the changed files and bump `marketing-forge-v1`
to `v2` in `sw.js` so browsers fetch the new version.

---

## How colleagues install it

- **Chrome / Edge:** install icon in the address bar → Install.
- **Safari (Mac):** File → Add to Dock.
- **iPhone / iPad (Safari):** Share → Add to Home Screen.

The plain link also works fine in a normal browser tab without installing.

---

## Good to know

- Saved prompts are **per person, per browser** (local only; not shared).
- The optional Test run / Optimize features need each user's own Anthropic API key; most
  people can just use the builder + Copy.
- This is a separate app from Prompt Forge — different repo, different link, different icon
  (blue "M" vs orange "P"), so colleagues can keep both installed without confusion.
