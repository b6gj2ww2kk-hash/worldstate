WORLDSTATE PWA — DEPLOYMENT

This is a static Progressive Web App bundle. It needs HTTPS hosting for service-worker/offline support and Add to Home Screen.

DEPLOY WITH GITHUB PAGES
1. Create/sign in to a GitHub account.
2. Create a new public repository named worldstate.
3. Upload the contents of this folder (index.html, manifest.webmanifest, sw.js, icon.svg) to the repository root.
4. In the repository, open Settings > Pages.
5. Under Build and deployment, select Deploy from a branch, choose main and /(root), then Save.
6. Wait for GitHub Pages to publish. Your site URL will be shown in Settings > Pages.

ADD TO IPHONE HOME SCREEN
1. Open the published HTTPS site in Safari.
2. Tap Share.
3. Tap Add to Home Screen.
4. Enable Open as Web App if shown, then tap Add.

GAME LIMITATIONS
- Current prototype runs locally in the browser and stores progress in localStorage.
- This does not yet include a remote database, account login, multiplayer, or live AI model integration.
- Local saves are tied to the browser/device and do not automatically sync across devices.
