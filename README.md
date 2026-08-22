# SICE Command Centre

**SICE Command Centre** is a private, offline-first security operations console for daily task control, site posture, scheduled activity, communications logging, end-of-day reporting, and local data resilience.

The application is deliberately maintained as a **single-file HTML app** with a lightweight PWA shell. It requires no account, server, database, or API key. Operational information is saved in the browser on the device that is using it.

## Operational capabilities

| Area | Capability |
|---|---|
| Control room | Live operational snapshot, priority queue, site posture, daily routine progress, and activity horizon. |
| Tasks | Separate work and personal registers, high/medium/low priority, completion controls, and filtered views. |
| Schedule | Weekly view combining scheduled events with active reminders. |
| Reminders | Dated reminders with work, personal, urgent, and appointment classifications. |
| Comms log | Timestamped, searchable communication record. |
| EOD report | Structured SICE SOC OPS SECURITY BRIEF generator with copy and sharing actions. |
| Notes | Searchable local reference and handover notes. |
| Data resilience | JSON export, validated restore, data summary, and explicit local-data clear control. |

## Privacy and data handling

> **All operational records are stored locally in this browser’s local storage.** No information is sent to a server by the application itself.

Local browser storage can be cleared by browser settings, private-browsing policies, device changes, or an app reset. Use **Data & Backup → Export backup** regularly and retain exports in an approved secure location.

## Run locally

You can open `index.html` directly in a browser for a quick view. To enable the install and offline experience during local testing, serve the folder over HTTP, for example:

```bash
cd command-app-main
python3 -m http.server 8080
```

Then open `http://localhost:8080`.

## Deploy to GitHub Pages

1. Create a GitHub repository, preferably private unless this is specifically approved for public use.
2. Upload the **contents** of this folder to the repository root.
3. In GitHub, open **Settings → Pages**.
4. Select **Deploy from a branch**, then select the deployment branch and `/ (root)` directory.
5. Save and wait for the Pages deployment to complete.
6. Open the published HTTPS URL. The relative PWA configuration supports a project subfolder such as `https://username.github.io/repository-name/`.

## Install as a PWA

After visiting the published HTTPS URL at least once:

| Device | Installation method |
|---|---|
| Android / Chrome | Use the in-app install prompt or Chrome menu → **Install app** / **Add to Home screen**. |
| iPhone / Safari | Tap **Share** → **Add to Home Screen**. |
| Desktop Chrome / Edge | Use the install icon in the address bar, where available. |

The app shell works offline after the first successful visit. External web fonts are cosmetic; the operational interface remains usable if they cannot load.

## Project files

| File | Purpose |
|---|---|
| `index.html` | Full application interface, logic, local-storage model, validation, and report generation. |
| `manifest.json` | PWA installation metadata. |
| `sw.js` | Versioned offline cache worker. |
| `icon-192.svg` | Install icon. |
| `icon-512.svg` | Large install icon. |

## Pre-deployment checklist

Before operational use, verify that the correct site names, routine items, reporting format, and responsible officer details are configured. Export an initial backup after setup and confirm that the EOD report format meets the receiving party’s requirements.
