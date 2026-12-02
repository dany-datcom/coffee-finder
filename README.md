# Code & Coffee Finder

Coffee Finder is a location-based web app for discovering coffee shops on an interactive map. Search for a city or place, explore nearby results, compare distance estimates, and save favorites.

<p align="center">
  <img src="https://img.shields.io/badge/JavaScript-ES%20Modules-F7DF1E?logo=javascript&logoColor=111" alt="JavaScript ES modules" />
  <img src="https://img.shields.io/badge/Vite-Frontend%20tooling-646CFF?logo=vite&logoColor=white" alt="Built with Vite" />
  <img src="https://img.shields.io/badge/Maps-Google%20Maps-4285F4?logo=googlemaps&logoColor=white" alt="Google Maps integration" />
  <img src="https://img.shields.io/badge/Places-Geoapify-6B4EFF" alt="Geoapify Places and Geocoding" />
</p>

<p align="center">
  <a href="https://coffee-finder-mylk.onrender.com/"><strong>Open the live demo</strong></a>
</p>

## Preview

![Coffee Finder showing search results and an interactive map](./public/assets/coffee-finder-home.png)

![Discover screen with café results, distance estimates, and the interactive map](./public/assets/coffee-finder-home.png)

Coffee Finder is a single-page application built with HTML, CSS, and vanilla JavaScript ES modules. A hash-based router switches between the Discover, Favorites, and About views without a full page reload.

The Discover view combines coffee shop result cards with a Google Map. Search for a location or use the browser's location, then select a card or marker to focus the corresponding place.

## Features

- Search for a city or place using Geoapify geocoding.
- Use browser geolocation, with an IP-based location estimate as a fallback.
- Explore coffee shops around the visible map area as the map is moved or zoomed.
- View places as result cards and custom Google Maps markers, with map info windows.
- Sort results by nearest, farthest, or name.
- Compare straight-line distance estimates and approximate walking times.
- Save and remove favorites using browser Local Storage.
- Open directions in Google Maps.
- Share a place with the Web Share API or copy a share message when available.

## Architecture

- `src/main.js` handles hash-based navigation and application startup.
- `src/pages/` contains the Discover, Favorites, and About views.
- `src/api.js` handles Geoapify requests and browser/IP location lookup.
- `src/map.js` manages Google Maps, markers, and viewport-triggered searches.
- `src/state/appState.js` stores shared application state.
- `src/components/` contains reusable interface components.
- `src/ui.js` renders search results and map status.
- `src/storage.js` reads and writes favorite places in Local Storage.
- `src/services/` and `src/utils/` contain sharing and common helper logic.
- `src/styles/` contains the application stylesheets.

## Technology

| Area | Technologies |
| --- | --- |
| Frontend | HTML, CSS, vanilla JavaScript (ES modules) |
| Development and build | Vite |
| Maps | Google Maps JavaScript API |
| Places and geocoding | Geoapify Places, Geocoding, and IP location APIs |
| Location | Browser Geolocation API |
| Persistence | Browser Local Storage |
| Sharing | Web Share API and Clipboard API |
| Icons | Lucide |

## Project structure

```text
.
├── public/
│   └── assets/           Screenshots, map markers, and technology icons
├── src/
│   ├── components/       Reusable interface components
│   ├── icons/            Icon helpers
│   ├── pages/            Discover, Favorites, and About views
│   ├── services/         Sharing service
│   ├── state/            Shared application state
│   ├── styles/           CSS stylesheets
│   ├── utils/            Distance, sorting, loading, and search helpers
│   ├── api.js            Geoapify and location services
│   ├── main.js           Application entry point and router
│   ├── map.js            Google Maps integration
│   ├── mapTheme.js       Map styling
│   ├── storage.js        Favorite persistence
│   └── ui.js             Search-result rendering
├── .env.example          Environment variable template
├── eslint.config.js      ESLint configuration
├── index.html            HTML entry point
├── package.json          Scripts and dependencies
└── vite.config.js        Vite configuration
```

## Run locally

### Requirements

- Node.js and npm
- A Geoapify API key
- A Google Maps JavaScript API key with the Maps JavaScript API enabled

### Setup

1. Install the dependencies:

   ```bash
   npm install
   ```

2. Copy `.env.example` to `.env` and provide your keys:

   ```env
   VITE_GEOAPIFY_KEY=your_geoapify_api_key
   VITE_GOOGLE_MAPS_KEY=your_google_maps_browser_key
   ```

   Vite includes `VITE_` variables in the client-side app, so these keys are visible to visitors. Restrict them in their provider dashboards by website/referrer, API, and quota. Do not use unrestricted credentials or commit `.env`.

3. Start the development server:

   ```bash
   npm run dev
   ```

Vite prints the local development URL in the terminal.

## Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |
| `npm run lint:fix` | Run ESLint and apply automatic fixes |

There is currently no automated test script or test suite in the repository.

## Limitations

- Distances are straight-line estimates. Walking times are approximate and are not calculated from a navigation route.
- Search results and place details depend on Geoapify data and request limits.
- Amenity filters for WiFi, outlets, noise, and seating are not implemented.
- Favorites are stored in the current browser and are not synced across devices.
- The main discovery layout has limited viewport-specific styling and needs further small-screen validation.
- The repository does not currently include a license.

## Planned improvements

- Add automated tests for key search, state, and location behavior.
- Refine and validate the layout on smaller screens.
- Consider amenity filters if reliable amenity data becomes available.

## Deployment

The existing live demo is hosted at [coffee-finder-mylk.onrender.com](https://coffee-finder-mylk.onrender.com/). No deployment configuration or workflow is checked into this repository. A deployment needs both API keys provided as build-time environment variables; browser keys remain visible in the published client and should be restricted at their providers.

## Author

[Dany Datcom](https://github.com/dany-datcom)
