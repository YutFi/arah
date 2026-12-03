<div align="center">

<img src="docs/assets/banner.png" alt="Arah: Navigate Malaysia, privately." width="100%" />

<br />

# Arah

**A privacy-first, open-source navigation app for Malaysia that runs in your phone's browser (PWA), on both iPhone and Android.**
No accounts, no login, no saved trips. Routes, voice directions, prayer times, toll and speed-camera hints, in Bahasa Melayu and English.

<br />

[![Live app](https://img.shields.io/badge/Live_app-yutfi.github.io%2Farah-2f7bff?style=for-the-badge&logo=googlechrome&logoColor=white)](https://yutfi.github.io/arah/)
[![CI](https://img.shields.io/github/actions/workflow/status/YutFi/arah/ci.yml?branch=main&style=for-the-badge&label=CI&logo=githubactions&logoColor=white)](https://github.com/YutFi/arah/actions/workflows/ci.yml)
[![Status](https://img.shields.io/badge/Status-early_preview-f59e0b?style=for-the-badge)](#limits)
[![License: MIT](https://img.shields.io/badge/License-MIT-16a34a?style=for-the-badge)](LICENSE)

![React](https://img.shields.io/badge/React_19-20232a?style=flat-square&logo=react&logoColor=61dafb)
![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646cff?style=flat-square&logo=vite&logoColor=white)
![MapLibre](https://img.shields.io/badge/MapLibre_GL-396cb2?style=flat-square&logo=maplibre&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-5a0fc8?style=flat-square&logo=pwa&logoColor=white)
![OpenStreetMap](https://img.shields.io/badge/OpenStreetMap-7ebc6f?style=flat-square&logo=openstreetmap&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6e9f18?style=flat-square&logo=vitest&logoColor=white)

[Screenshots](#screenshots) · [Features](#features) · [How it works](#how-it-works) · [Get started](#get-started) · [Limits](#limits) · [Tech stack](#tech-stack) · [Privacy](#privacy)

<sub>iPhone: open the live app in Safari, then Share → Add to Home Screen. Android: open it in Chrome, then menu → Install app. Allow location when asked.</sub>

</div>

<br />

> **Status: early preview.** Navigation basics work. Live traffic, complete toll prices, official speed-camera data and speed limits do **not** exist yet, and the app says so on screen instead of guessing. See [Limits](#limits).

## Screenshots

These are taken from the real app running in a headless browser. The public map, routing and search servers are not reachable from where they were taken, so a stand-in map with **invented roads** and a made-up route to KLCC is used. The screens, text and buttons are the real ones. The turn-by-turn screens use the app's own *Simulate drive* mode.

<table>
  <tr>
    <th>Opening screen</th><th>Search</th><th>Route options</th><th>Driving</th><th>Driving in Bahasa Melayu</th>
  </tr>
  <tr>
    <td><img src="docs/assets/screens/splash.png" width="170" alt="Opening screen" /></td>
    <td><img src="docs/assets/screens/search.png" width="170" alt="Search results for KLCC" /></td>
    <td><img src="docs/assets/screens/route.png" width="170" alt="Route options with car, motorcycle and truck choices" /></td>
    <td><img src="docs/assets/screens/drive.png" width="170" alt="Turn-by-turn driving screen" /></td>
    <td><img src="docs/assets/screens/drive-ms.png" width="170" alt="Driving screen in Bahasa Melayu" /></td>
  </tr>
</table>

## Features

| | |
| --- | --- |
| 🗺️ **Search and map** | Search by place name, street address (falls back to the nearest area and says so) or coordinates. Long-press the map to drop your own pin. Share links (`?to=lat,lng&n=Name`) and *Open in Waze / Google Maps / Apple Maps*. |
| 🛣️ **Routes you can compare** | Always tries to offer **three different routes**, each with arrival time, mapped traffic lights, mapped speed cameras and toll plazas counted from OpenStreetMap, plus an *avoid tolls* option. |
| 🧭 **Turn-by-turn with voice** | Written and spoken directions, current speed, rerouting when you leave the route, earlier warnings for exits and forks, screen kept awake, a smooth animated driving view, and a **Simulate drive** mode to test without driving. |
| 🇲🇾 **Bahasa Melayu and English** | Every screen, the written turn instructions and the spoken voice. Follows the phone's language on first use; switch with the BM/EN button. |
| 🏍️ **Car, motorcycle or truck** | Each vehicle uses its own routing. Truck limits (axles, height, width, length, weight) are sent as routing limits. Motorcycle routes show where a known motorcycle lane runs. Tolls are priced for the chosen class. |
| 🕌 **Prayer times** | Worked out on the phone with the MIT-licensed `adhan` library (Singapore method), no internet needed. Can differ from the official JAKIM e-Solat times by a few minutes. |
| 📍 **Nearby places** | Petrol, places of worship, restaurants, EV charging, hospitals, ATMs, supermarkets, parking and more within 5 km, from a pre-built OpenStreetMap snapshot refreshed weekly. |
| 🧳 **Multi-stop trips** | Add up to 10 stops, reorder, sort nearest first, and start. A popup asks before moving on to the next stop. |
| 🚦 **Stuck in slow traffic?** | Notices from *your own movement* that you have barely moved for a few minutes and offers *Find another road*. Arah has no live traffic data, and says so. |
| 🔒 **Private by design** | No account, no tracking. Your position stays in memory only. Saved places and language choice stay on the phone. |

The complete list, with every rule and caveat, is in [docs/FEATURES.md](docs/FEATURES.md).

## How it works

```mermaid
flowchart LR
  A["Your phone<br/>(browser or installed PWA)"] --> B["Arah web app<br/>React + MapLibre"]
  B -- "start and end points" --> C["Valhalla routing server"]
  B -- "what you type" --> D["Photon and Nominatim search"]
  B -- "map tiles" --> E["OpenFreeMap"]
  B -- "nearby and route extras" --> F["Static OSM snapshot<br/>+ Overpass servers"]
  B --> G["packages/core<br/>route parsing, turn tracking,<br/>AwAS matching, tolls, jam detection"]
  G --> H["Prayer times, saved places<br/>kept on the phone only"]
```

1. You search for a place or tap the map. The result is pinned first, with a **Directions** button.
2. The app asks the routing server for up to three routes and counts mapped lights, cameras and toll plazas along each.
3. While you drive, the navigation logic in `packages/core` tracks your progress, speaks the next turn in your language and re-routes if you leave the route.
4. Everything you choose to keep (saved places, language, vehicle, a planned trip) stays on the phone.

> **Honest about the web:** a web app cannot keep navigating in the background, because phones stop it. That needs native apps later.

## Get started

**Using the live app**
1. Open **<https://yutfi.github.io/arah/>** on your phone.
2. Allow location when asked, then search for a place and tap **Directions**.
3. Add it to your Home Screen (iPhone: Share → Add to Home Screen. Android: menu → Install app).

**Running your own copy**

```bash
npm install
npm run dev          # local server
npm run check        # typecheck + tests + data check + production build
```

To try it on a real phone you need an HTTPS address. See [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) (a GitHub Pages workflow is included).

## Limits

| Feature | State |
| --- | --- |
| Live traffic | Not available, so Arah cannot show jams on a map or know whether another road is also jammed. It only notices that *you* are stuck. See [docs/LIVE-TRAFFIC.md](docs/LIVE-TRAFFIC.md). |
| Toll prices | Partial. About a dozen flat-rate plazas (Class 1 car) are priced, each from two public rate lists that agree. The PLUS North-South Expressway is an **estimate** (km driven on it × 11.15 sen/km, shown with "≈"). Other distance-charged highways (ELITE, LPT...) are not priced. |
| AwAS camera locations | 20 of 46 JPJ entries pinned (red pins, banner and spoken alert, approximate positions). The other 26 are not placed. Cameras mapped on OpenStreetMap are orange pins. The JPJ list (file dated 15.07.2024) may be out of date. |
| Lane-by-lane guidance at flyovers and split junctions | Not started. Only earlier exit warnings exist. |
| Booth-by-booth toll lanes | Only what volunteers tagged on OpenStreetMap. |
| Sheltered or crosswind-free riding | Not available. Shelters are listed; wind is not in any free data we know of. |
| Speed limits | Not started. |
| Background navigation | Not possible in a web app. Needs native apps later. |
| CarPlay / Android Auto | Not started. Not claimed. |

## Tech stack

| Layer | Choice |
| --- | --- |
| App | React 19, TypeScript, [Vite](https://vite.dev), installable PWA (`vite-plugin-pwa`) |
| Map | [MapLibre GL](https://maplibre.org) with the free [OpenFreeMap](https://openfreemap.org) style |
| Routing | [Valhalla](https://github.com/valhalla/valhalla), public demo server run by FOSSGIS e.V. (no key, no account) |
| Search | [Photon](https://photon.komoot.io) first, [Nominatim](https://nominatim.org) for full street addresses |
| Nearby and route extras | Pre-built OpenStreetMap snapshot, plus the free Overpass servers for live lookups |
| Prayer times | [`adhan`](https://github.com/batoulapps/adhan-js), calculated on the phone |
| Navigation logic | `packages/core`: plain TypeScript, no UI, reusable by future native apps |
| Styling | Plain CSS, to keep the app small and simple for now |
| Tests and CI | [Vitest](https://vitest.dev), data validation gate, GitHub Actions, GitHub Pages deploy |

Routing, search and tiles use free public demo servers so it works on day one. For a public launch, host your own and set them in a `.env` file (see [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md)). Nothing in the repository is a secret or an API key.

## Project structure

```text
apps/web/             # The phone app (React, TypeScript, MapLibre)
├── src/components/   # Search, place card, route preview, driving HUD, sheets, map view
└── src/lib/          # Routing, geocoding, i18n (BM/EN), prayer times, saved places, nearby data
packages/core/        # Navigation logic with no UI: distance maths, route parsing, turn tracking,
│                     # AwAS matching, tolls, Malay turn text, jam detection, trip lists (tested)
data/                 # Reference datasets (AwAS cameras) with a source-and-date rule
scripts/              # Data validation and the OpenStreetMap data pipeline
docs/                 # Full feature list, live traffic research, deployment, banner and screenshots
```

## Privacy

- Your position is held in memory only and discarded when the app closes. Saved places and your language choice are stored on the phone only and never uploaded. Prayer times are calculated on the phone and send nothing.
- Starting a route sends the start and end points to the routing server. Search sends what you type, plus a nearby point, to the search server. Tiles are fetched from the map server.
- By default those are public demo servers run by others, so they see your network address like any website does.

## Data rules

Nothing is invented. A speed-camera record is used only if it has a source URL and a verification date. Run `npm run validate-data` to check, and CI does the same on every change.

## Testing notes

- `packages/core` has 114 automated tests (geometry, route parsing, progress tracking, off-route detection, AWAS matching and data gate, toll estimate rules, nearby categories, Malay turn text, slow-traffic detection, avoid-ahead area, route overlap, traffic light counting, trip stop lists).
- The app was also exercised in a headless browser with the network calls faked: search, route options, simulated drive to arrival, camera alert, about screen. That test used made-up roads and a made-up camera, only inside the test.
- The Malay screens, Malay turn text and voice language (`ms-MY`), prayer sheet, saved places, share link and open-in links were exercised the same way (made-up place and route, network faked).
- The slow-traffic prompt, reroute sheet and traffic links were exercised with a test build that shortens the wait from 150 s to 20 s (`VITE_JAM_WINDOW_S`), and a faked routing server. Whether the real public routing server accepts `exclude_polygons` was **not** confirmed (if it refuses, the sheet just shows the ordinary alternatives). The Google Maps `layer=traffic` and Waze `z=` link formats are from memory of their documentation and were not opened.
- **Not yet tested:** real GPS on a real phone, the real public servers, iOS Safari voice and wake-lock behaviour, whether a phone has a Malay voice installed (without one the phone may read Malay text with an English voice or stay silent), prayer times against the official JAKIM e-Solat table, and the Malay wording by a native speaker (please report anything that sounds wrong).

## Choices made for you (change them if you disagree)

- **Licence: MIT.** A placeholder picked as the permissive default; GPL-3.0 is the alternative. Decide before the first public release.
- **Working name "Arah"** (Malay for "direction"). Rename freely.

## Licence

MIT, see [LICENSE](LICENSE). Map data © OpenStreetMap contributors (ODbL).
