# 1RM Calculator

A mobile-first, offline-capable one-rep max calculator.

**Live:** https://frankwhoee.com/orm/

Enter a weight and the number of reps you lifted it for. The page estimates your one-rep max and shows the expected weight for every rep count from 1 to 20, along with its percentage of your 1RM.

<p align="center">
  <img src="screenshots/dark.jpg" width="250" alt="Dark mode: 100 kg for 5 reps gives an estimated 1RM of 115 kg">
  <img src="screenshots/light.jpg" width="250" alt="Light mode: 225 lb for 8 reps with the Epley formula gives an estimated 1RM of 285 lb">
  <img src="screenshots/table.jpg" width="250" alt="Rep table for 6 to 20 reps, with the 8-rep row highlighted">
</p>

## Features

- **Units:** kg or lb. Switching units converts the weight you entered.
- **Rounding:** round results to a plate increment (0.5 / 1 / 1.25 / 2.5 / 5 kg, or 1 / 2.5 / 5 / 10 lb) or show them unrounded.
- **Formulas:** Epley, Brzycki, Lombardi, or the average of all three (default).
- **Remembers your inputs:** your last weight, reps and settings are saved in the browser.
- **Works offline:** after one visit with an internet connection, a service worker serves the page with no network.
- **Installable:** can be added to the home screen on iOS and Android, where it opens like an app.
- Follows the system light or dark theme.

## Formulas

With `w` = weight lifted and `r` = reps:

| Formula  | Estimated 1RM          |
|----------|------------------------|
| Epley    | `w × (1 + r / 30)`     |
| Brzycki  | `w × 36 / (37 − r)`    |
| Lombardi | `w × r^0.10`           |

The rep table inverts the chosen formula to get the weight for each rep count. Estimates get less reliable above about 10 reps.

## Files

| File                    | Purpose                                         |
|-------------------------|-------------------------------------------------|
| `index.html`            | The whole app: markup, styles and script        |
| `sw.js`                 | Service worker that caches the app for offline use |
| `manifest.webmanifest`  | Web app manifest for home-screen install        |
| `icon.svg`, `icon-*.png`| App icons                                       |

There is no build step. The site is served as-is by GitHub Pages from the `main` branch.

## Development

Serve the folder locally (service workers need `http://localhost` or HTTPS, not `file://`):

```bash
python3 -m http.server 8765
```

Then open http://localhost:8765.

## Updating

The service worker serves cached files first. **Whenever you change any cached file, bump `VERSION` in `sw.js`** (e.g. `orm-v1` → `orm-v2`). Otherwise devices that already visited will keep showing the old version.

Push to `main` to deploy.
