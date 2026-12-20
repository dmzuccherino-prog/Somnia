# Somnia 🌙

A calm, fast dream journal. Speak or type what you dreamed; it saves with the date automatically.

## What it is
A single-page web app you install to your phone's home screen. No account, no server, no tracking.

- **Voice or typing** — the browser mic where supported, or your phone keyboard's dictation.
- **Autosave** — an in-progress dream survives closing the tab.
- **Works offline** — opens with no signal.
- **Your data stays yours** — dreams are stored only in your browser, on your device. Export them any time.
- **Restore** — load a backup file (or old journal notes) back in. Nothing gets duplicated.
- **Night mode** — a dim, distraction-free screen for capturing at 3am.

## Run it locally
Serve the folder over HTTP, then open it:

    python3 -m http.server 8000

Then visit http://localhost:8000. Opening `index.html` directly from disk will not work: the
service worker, persistent storage and microphone all require a secure context.

## Files
- `index.html` — the whole app
- `manifest.webmanifest` — home screen install metadata
- `sw.js` — offline shell
- `icons/` — app icons

## Status
Private testing. Not accepting sign-ups.
