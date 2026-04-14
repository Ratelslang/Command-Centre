# Philip's Command Centre PWA

A personal security operations command centre for Soft-Ice Catering Equipment.

## Setup on GitHub Pages

1. Create a new GitHub repo (e.g. `command-centre`)
2. Upload all files from this folder to the repo
3. Go to **Settings → Pages → Source → Deploy from branch → main → / (root)**
4. Save — your app will be live at `https://[your-username].github.io/command-centre/`

## Install as PWA on your phone

1. Open the GitHub Pages URL in Chrome (Android) or Safari (iPhone)
2. **Android:** Tap ⋮ → Add to Home Screen
3. **iPhone:** Tap Share → Add to Home Screen
4. Done — works offline after first load!

## Files

| File | Purpose |
|------|---------|
| `index.html` | The full app (self-contained) |
| `manifest.json` | PWA install config |
| `sw.js` | Service worker for offline use |
| `icon-192.png` | App icon (replace with your own) |
| `icon-512.png` | App icon large (replace with your own) |

> **Icons:** Replace `icon-192.png` and `icon-512.png` with your own icon images.
> Until then the app will still work but use a default browser icon.
