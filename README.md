# Code & Coffee Finder

<p align="center">
  <img src="./code%20%26%20coffe.jpg" alt="Code & Coffee logo" width="180" />
</p>

Find coffee shops for your next study or work session. Search by city, explore results on an interactive map, and save places you want to revisit.

**[Open the live demo](https://coffee-finder-mylk.onrender.com/)**

![Code & Coffee Finder showing café results beside the interactive map](./public/assets/coffee-finder-home.png)

## What you can do

- Search for coffee shops by city or explore the map around your location.
- See matching places as map markers and result cards, with distance estimates and approximate walking times.
- Sort results by nearest, farthest, or name.
- Save favorite places in your browser, open directions in Google Maps, and share a place.
- Use GPS location when available, with an IP-based location fallback.

## Built with

- Vanilla JavaScript (ES modules), HTML, and CSS
- Vite
- Google Maps JavaScript API
- Geoapify Places and Geocoding APIs
- Browser Local Storage and Web Share APIs

## Run locally

### Requirements

- Node.js and npm
- A Geoapify API key
- A Google Maps JavaScript API key restricted to your allowed website referrers and the Maps JavaScript API

### Setup

1. Install dependencies:

   ```bash
   npm install
   ```

2. Create a `.env` file in the project root and add your Geoapify key:

   ```env
   VITE_GEOAPIFY_KEY=your_geoapify_api_key
   ```

3. Configure your restricted Google Maps browser key for the application.
4. Start the development server:

   ```bash
   npm run dev
   ```

Vite prints the local URL in the terminal.

> Browser API keys are visible to visitors by design. Restrict them by referrer and API in the provider console, and do not commit unrestricted keys.

## Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |

## Project structure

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

## Notes

- Distance is calculated as a straight-line estimate; walking time is an approximation, not a route duration.
- A license has not yet been added. Add one before granting permission for others to reuse the project.
