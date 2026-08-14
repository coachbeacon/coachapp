# Coach apps (PWA wrappers)

One folder per coach. Each folder is a tiny installable wrapper around
that coach's Apps Script workout logger. GitHub Pages serves this repo,
so each folder is its own app with its own icon, name and splash:

    https://coachbeacon.github.io/coach-apps/repbook/

This repo holds NO client data and NO sheet logic. Only icons and a
frame pointing at the coach's Google /exec link. The app keeps working
via the direct Google link even if this repo disappears.

## Add a coach

1. Copy the `repbook` folder, name it after the coach (lowercase, no spaces).
2. In the new folder edit:
   - `index.html`: `<title>`, the two name metas, `CFG.name`, `CFG.appUrl` (their /exec link)
   - `manifest.webmanifest`: `name`, `short_name`, `description`
   - `sw.js`: set `CACHE` and the cleanup prefix to the folder name
   - the 5 png icons, if they want their own logo (any square image, sizes in the filenames)
3. Push to main. Live a minute later at `/coach-apps/<folder>/`.

## The coach's Apps Script must allow framing

Their `doGet` needs:

    .setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL)

and optionally a favicon:

    .setFaviconUrl("https://coachbeacon.github.io/coach-apps/<folder>/icon-192.png")

Both are already in the master project's Workout Logger.js.
