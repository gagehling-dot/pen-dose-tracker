# Pen dose tracker (Mounjaro tracker)

Personal phone web app (PWA) to log injection pen clicks, doses, what's left in each pen, and how the
days after each injection went. Single user, no programming experience: explain in plain English.

## Stack
- One file: `index.html` (HTML, CSS and JavaScript together). No framework, no build step.
- Data stays in the phone's browser (`localStorage`); there is a backup export/restore in the app.
  No server, no network calls with the user's data.
- `sw.js`: offline support, network first. **Bump `CACHE` (now `pen-doses-v10` → v11 …) when files change**
  so the installed app picks up the new version.
- `manifest.webmanifest` + icons: home-screen app.
- Repo: github.com/gagehling-dot/pen-dose-tracker (branch `main`). GitHub Pages is on: pushing to `main`
  updates the live app at https://gagehling-dot.github.io/pen-dose-tracker/ (checked 2026-12-18).

## Run
- `python3 -m http.server 8765` in this folder → http://localhost:8765. No tests; check in the browser
  at phone width, in light and dark mode.

## Rules
- Health data stays on the device. No analytics, no external scripts or fonts.
- Saved data shape: if it changes, old saved entries must still load (add a small upgrade step), and
  backups made with the old version must still restore.
- The level chart is an estimate from published figures (half-life about 5 days, peak about 24 h):
  label it as an estimate. The app records doses; it doesn't recommend them.
- Keep the Auto/Light/Dark setting working for every new element (tag colours in dark mode).
- Session routine: read progress.md first; at the end update progress.md, commit and push.
