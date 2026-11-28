# Quantum Ecosystem App Directory

This public JSON file is read by the Quantum Rewards app:

- Live file: https://heavenwrld.github.io/quantum-ecosystem/apps.json
- Source: `quantum-ecosystem/apps.json`

## Make Quantum Marketplace visible

Edit the Quantum Marketplace entry in `apps.json`.

Keep it hidden until the Marketplace app is published:

- `status`: `unavailable`
- `visible`: `false`

When the app is published, update the entry:

- `status`: `available`
- `visible`: `true`
- Add the real HTTPS links under `stores.google_play`, `stores.amazon_appstore`, and/or `stores.apkpure`.
- Optionally set `icon_url` to a public HTTPS app-icon image.

Only configured store links are displayed. Quantum Rewards hides the complete app-directory section if no entries qualify.

This file contains public app listing information only. Never put credentials, user information, or API secrets here.
