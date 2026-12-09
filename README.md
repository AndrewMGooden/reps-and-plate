# Reps & Plate

A workout schedule and food log in one page. Opens on today's session, tracks sets,
runs the rest timers, and counts calories and macros against a daily target.

Made by **Andrew Gooden, BSc, MSc Candidate** — October 2026.

## What it does

**Train**
- Opens on today's workout from a fixed Monday–Friday split
- Tap to tick off each set; a rest timer starts on its own
- Timed holds for planks and side planks instead of rep counts
- Countdown timers for the StairMaster and treadmill blocks
- Weight box per exercise that remembers what you lifted last time
- Saturday and Sunday show a rest screen

**Food**
- Calorie ring and protein / carbs / fat bars against your target
- Meals split into breakfast, lunch, dinner and snacks
- Built-in list of ~110 foods in real portions, Jamaican staples included
- Barcode scanning from a photo; unknown codes ask for the label once, then remember it
- Custom foods you add once and reuse

**Progress**
- Seven-day calorie and set charts
- Working weights per exercise
- Calorie, protein, rest-timer and hold-length settings

## Install it on a phone

Open the hosted page, then:

- **Android (Chrome):** menu → *Install app*
- **iPhone (Safari only):** Share → *Add to Home Screen*

It then runs full screen with no address bar, and works with no signal.

## Where the data lives

Everything is stored in the browser on your own phone (`localStorage`). Nothing is
uploaded, there is no account, and no server sees it. Clearing your browser data
clears the log, so treat it as a phone-local app.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app — markup, styles, logic, food database |
| `manifest.webmanifest` | App name, icons, colours, standalone display |
| `sw.js` | Service worker — offline cache of the app shell |
| `icon-*.png` | Launcher and home-screen icons |

## Local development

No build step. Service workers need `http://`, not `file://`, so serve the folder:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

After changing `index.html`, bump `CACHE` in `sw.js` (e.g. `reps-plate-v2`) so phones
that already installed it pick up the new version instead of the cached one.
