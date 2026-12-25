WORLDSTATE PWA — BUILD 0.2

DEPLOY UPDATE TO GITHUB PAGES
1. Open your existing GitHub repository: worldstate.
2. Choose Add file > Upload files.
3. Upload and replace the existing files with the files in this folder:
   index.html, manifest.webmanifest, sw.js, icon.svg, README.txt.
4. Commit directly to the main branch.
5. GitHub Pages should redeploy automatically from main /(root).
6. Open https://b6gj2ww2kk-hash.github.io/worldstate/ in Safari and refresh.

WHAT CHANGED IN BUILD 0.2
- Added a more structured local simulation engine for employment, business planning, finance, learning, social contact and health actions.
- Added application history and staged employment logic: applications, follow-ups, interview invitations and conditional simulated outcomes.
- Added deterministic seeded uncertainty for NPC responses and interview outcomes.
- Added time progression, skill progression, monthly expense handling and debt consequences when expenses are recorded.
- Preserved the existing interface and local save. Existing saves are migrated with defaults for new fields.
- Updated the service-worker cache version so the new build can replace the cached version.

IMPORTANT LIMITATIONS
This is a stronger rules-based simulation engine, not yet a connected large-language-model AI. GitHub Pages only hosts static files; it cannot safely hold an AI provider secret or run a private backend. Real AI-generated reasoning and persistent cloud state require a separate backend service and a server-side API key. Do not put an API key in index.html or any public GitHub repository.

The game is fictional. Simulated employment offers, costs and events are not real-world services or guarantees. Progress is saved in this browser on this device.
