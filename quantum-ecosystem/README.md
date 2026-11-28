# Quantum Ecosystem App Directory

This public JSON file is read by the Quantum Rewards Android/web app directly from GitHub's raw-file host:

- Raw JSON URL: https://raw.githubusercontent.com/HEAVENWRLD/heavenwrld.github.io/main/quantum-ecosystem/apps.json
- Editable source: this repository, file `quantum-ecosystem/apps.json`

No GitHub Actions workflow, GitHub Pages configuration, Cloudflare Worker, Cloudflare Pages project, or API secret is required. Edit and commit the JSON file directly on GitHub.

## Make Quantum Marketplace visible

Keep it hidden until the Marketplace app is published:

- `status`: `unavailable`
- `visible`: `false`

When the app is published:

- Set `status` to `available`.
- Set `visible` to `true`.
- Add the actual HTTPS store links under `stores.google_play`, `stores.amazon_appstore`, and/or `stores.apkpure`.
- Optionally set `icon_url` to a public HTTPS app-icon image.

Quantum Rewards displays only valid configured store links. If no app qualifies, the entire section is hidden.

The client has a 60-second in-memory cache and refreshes the directory when the Profile opens or the app regains focus. GitHub's raw-file CDN may take a short time to propagate a commit.

This file contains public app listing information only. Never put credentials, user information, or API secrets here.
