# Yearmark — Annual Goals PWA

A lightweight, reusable annual goals tracker.

## Features
- Switch between years; goals are stored separately by year.
- Add, edit, delete and filter goals by category/status.
- Track progress from 0–100%.
- Dashboard totals, average progress and overdue count.
- Upcoming deadline list.
- Offline app shell via service worker.
- Local browser storage; JSON export/import backups.
- Installable on supported browsers.

## Run locally
PWAs require HTTPS or localhost (opening `index.html` directly with `file://` will not enable service workers).

From this folder, run:
```bash
python -m http.server 8000
```
Then open `http://localhost:8000` in your browser.

## Deploy
Upload the files in this folder to any static HTTPS host (e.g. GitHub Pages, Netlify, Cloudflare Pages). Open the deployed URL once while online, then use the browser menu to install/add to home screen.

## Data
Goals are stored in this browser's localStorage. They do not automatically sync across devices or browsers. Use Export and Import to move backups. Clearing browser/site data can erase goals, so export backups regularly.
