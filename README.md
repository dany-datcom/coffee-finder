# Code & Coffee Finder

<p align="center">
  <img src="./code%20%26%20coffe.jpg" alt="Code & Coffee logo" width="180" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/JavaScript-ES%20Modules-F7DF1E?logo=javascript&logoColor=111" alt="JavaScript ES modules" />
  <img src="https://img.shields.io/badge/Vite-Frontend%20tooling-646CFF?logo=vite&logoColor=white" alt="Built with Vite" />
  <img src="https://img.shields.io/badge/Maps-Google%20Maps-4285F4?logo=googlemaps&logoColor=white" alt="Google Maps integration" />
  <img src="https://img.shields.io/badge/Places-Geoapify-6B4EFF" alt="Geoapify Places and Geocoding" />
</p>

> A location-based coffee shop finder for people looking for a place to work, study, or take a break.

<p align="center">
  <a href="https://coffee-finder-mylk.onrender.com/"><strong>Open the live demo</strong></a>
</p>

## Product preview

The Discover screen keeps the search results and interactive map together. Select a result to focus its map marker, or move the map to explore another area.

![Discover screen with café results, distance estimates, and the interactive map](./public/assets/coffee-finder-home.png)

## What the app does

### Find coffee shops

- Search by city or place name using Geoapify geocoding.
- Start from the device's location when permission is available; fall back to an IP-based estimate when it is not.
- Discover cafés within the visible map area, then pan or zoom to search a different area.

### Explore and compare results

- See cafés as both result cards and custom markers on Google Maps.
- Select a card or marker to focus the corresponding place in both views.
- Sort by nearest, farthest, or name.
- View straight-line distance estimates and approximate walking times.

### Save and share places

- Save favorites in browser storage and revisit them on the Favorites page.
- Open directions in Google Maps.
- Share a place with the browser's native share sheet, or copy a share message when sharing is unavailable.

## How it works

The app is a small single-page application built with native JavaScript modules. Hash-based routes switch between Discover, Favorites, and About without a page reload.

1. The location and search services resolve a place or user location.
2. Geoapify returns café data, which the app normalizes into a consistent place shape.
3. The map module renders markers and searches again when the map viewport changes.
4. The UI renders result cards, loading placeholders, and empty states.
5. Shared application state keeps search results, sorting, and selected-place focus in sync.

Favorites are stored locally in the browser; they are not synced to an account or across devices.

## Technology

| Area | Tools |
| --- | --- |
| UI | HTML, CSS, vanilla JavaScript (ES modules) |
| Development and build | Vite |
| Maps | Google Maps JavaScript API |
| Places and geocoding | Geoapify Places and Geocoding APIs |
| Location | Browser Geolocation API and Geoapify IP location |
| Persistence | Browser Local Storage |
| Sharing | Web Share API with clipboard fallback |
| Icons | Lucide |

## Run locally

### Requirements

- Node.js and npm
- A Geoapify API key
- A Google Maps JavaScript API key with the Maps JavaScript API enabled

### Setup

1. Install dependencies:

   ```bash
   npm install
   ```

2. Copy `.env.example` to `.env` and set both provider keys:

   ```env
   VITE_GEOAPIFY_KEY=your_geoapify_api_key
   VITE_GOOGLE_MAPS_KEY=your_google_maps_browser_key
   ```

   Both values are included in the client-side app at build time and are visible to visitors. Restrict each key in its provider dashboard (including allowed websites, APIs, and quotas); do not use unrestricted credentials.

3. Start the development server:

   ```bash
   npm run dev
   ```

Vite prints the local URL in the terminal.

## Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |

## Codebase map

```text
src/
├── components/   Reusable interface components
├── icons/        Icon helpers
├── pages/        Discover, favorites, and about views
├── services/     Sharing service
├── state/        Application state
├── styles/       CSS modules and design tokens
├── utils/        Sorting, distance, travel-time, and loading helpers
├── api.js        Geoapify and location services
├── main.js       Hash-based navigation and app entry point
├── map.js        Google Maps integration
├── mapTheme.js   Map styling
├── storage.js    Favorite persistence
└── ui.js         Search-result rendering
```

## Current scope and limitations

- Distance is calculated as a straight line. Walking time is an estimate based on distance, not a route from a navigation service.
- Café details and availability depend on the Geoapify data returned for each location.
- WiFi, outlet, noise, and seating filters are not currently implemented.
- Favorites are local to the current browser.
- The main discovery layout has limited viewport-specific styling; mobile behavior needs further validation and refinement.
- There is no automated test script or test suite in the repository.
- A license has not yet been added. Add one before granting permission for others to reuse the project.

## Planned improvements

- Add focused automated tests for search, state, and location utilities.
- Improve small-screen layout behavior and validate it across common viewport sizes.
- Consider amenity filters if reliable café amenity data becomes available.

## Deployment

The existing live demo is hosted at [coffee-finder-mylk.onrender.com](https://coffee-finder-mylk.onrender.com/). It responded with HTTP 200 during this repository review. No deployment configuration or workflow is checked into this repository. A separate deployment must provide both API keys as build-time environment variables; browser keys remain visible in the published client and should be restricted at their providers.
