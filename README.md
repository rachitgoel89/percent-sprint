# Desk Zero

A 5-question daily percentages game for phones. Everything runs in the browser; progress is saved on the phone.

## Put it on GitHub Pages

1. Create a new public repository on GitHub (for example `desk-zero`).
2. Upload these files to the repository root: index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png.
3. In the repository, open Settings, then Pages. Under "Build and deployment", pick "Deploy from a branch", branch `main`, folder `/ (root)`, and save.
4. After a minute the site is live at `https://<your-username>.github.io/desk-zero/`.
5. Open that link in Chrome on Android and choose Install app (or Add to Home screen) from the menu.

## Updating

Edit index.html and push. If players see an old version, change `deskzero-v1` in sw.js to `deskzero-v2` so phones refresh their offline copy.

Settings (the three dots, top right) can preview any chapter or reset progress.
