# Stash

A quiet place for your money.

A minimal personal budget tracker. No accounts, no servers, no analytics — your data stays in your browser. Installable to the home screen as a PWA on iOS and Android.

**Live:** [zirakpourazar-png.github.io/stash](https://zirakpourazar-png.github.io/stash/)

---

## What it does

- Set a monthly budget across three categories: **Fixed**, **Variable**, **Savings**
- Log spending in seconds — amount, category, optional note, date
- Watch the budget bars fill as the month goes on
- See trends: daily spending across the last 30 days, weekly across the last 8 weeks
- Pick a currency: ₺, $, €, £, ¥
- Roll the period forward when a new month starts

## Why

Most budget apps want your bank credentials, send notifications, and try to monetize your attention. Stash is the opposite: a single HTML file you can audit, no network calls except the font CDN, and the UI gets out of the way.

## Stack

- Vanilla HTML, CSS, and JavaScript — no build step, no dependencies
- `localStorage` for persistence
- Service worker for offline use and home-screen install
- SVG charts drawn by hand
- Outfit (UI) + JetBrains Mono (numerals)

## Install

Open the live URL on your phone:

- **iOS:** Safari → Share → Add to Home Screen
- **Android:** Chrome → menu → Install app

The app then runs full-screen, offline-capable, like a native app.

## Run locally

```bash
git clone https://github.com/zirakpourazar-png/stash.git
cd stash
python3 -m http.server 8000
```

Open `http://localhost:8000` in the browser. A static server is required (not `file://`) because of the service worker.

## Data

Everything lives in `localStorage` under the key `stash:v1`. To export, paste this in the browser console:

```js
copy(localStorage.getItem('stash:v1'))
```

To wipe, use the in-app **Clear all data** button under Settings.

## Author

Built by [Dr. Amir Reza Zirakpourazar](https://github.com/zirakpourazar-png) — emergency medicine, side projects, İzmir.

## License

MIT
