# European Banks – Earnings Calendar (Vercel-ready)

A lightweight React (Vite) app that shows upcoming earnings/press-release dates for major European banks. Includes:
- Month calendar (local keys to avoid UTC/DST day shifts)
- Event cards with official IR link
- One-click `.ics` per event and per selected day

## Running locally
```bash
npm install
npm run dev
```

## Build
```bash
npm run build
npm run preview
```

## Deploy to Vercel
1. Create a new Git repo and push this folder.
2. In Vercel: **New Project → Import** the repo.
3. Framework preset: **Vite** (auto-detected). Build command: `vite build`. Output dir: `dist`.
4. Deploy. You’ll get a public URL you can paste into your 08:30 alert footer.

## Editing data
Open `src/events.js` and update the `EVENTS` array (or point the app to your JSON API when ready).
