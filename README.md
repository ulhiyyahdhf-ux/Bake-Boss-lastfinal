# Bake Boss (Private)

Single-user, offline, PIN-encrypted accounts app. No server, no sign-up.
Data is encrypted on the device (AES-256-GCM, key derived from your PIN with PBKDF2, 310,000 rounds). Forgotten PIN = data cannot be recovered; use Settings > Encrypted backup regularly.

## Install via GitHub Pages / GitHub Pages மூலம் இன்ஸ்டால் செய்ய
1. github.com > New repository > name: `bake-boss` (Public) > Create.
2. "uploading an existing file" > upload ALL files from this folder (index.html, sw.js, manifest.webmanifest, icons, .nojekyll) > Commit.
3. Settings > Pages > Source: "Deploy from a branch" > Branch: `main` / `(root)` > Save.
4. After ~1 minute open `https://<your-username>.github.io/bake-boss/` on your phone in Chrome.
5. Chrome menu (3 dots) > Add to Home screen / Install app.

Tip: the repository is public but contains only the app, never your data. Your data stays in your phone's browser, encrypted.
(.nojekyll கோப்பு மறைந்திருந்தால் பிரச்சனை இல்லை; பதிவேற்றம் செய்யப்படாவிட்டாலும் வேலை செய்யும்.)
