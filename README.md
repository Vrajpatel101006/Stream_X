# StreamX

A static video streaming dashboard built with HTML5, CSS3, and Vanilla JavaScript. Features include dynamic catalog rendering for movies and anime, client-side search, a detailed information modal, profile personalization, and an integrated player page supporting keyboard shortcuts and local storage settings.

Live demo: [https://progammer24052025-png.github.io/streamx-platform/Index](https://progammer24052025-png.github.io/streamx-platform/Index)

## Features

- **Dynamic Catalog:** Renders movie and anime listings on the fly from `data/catalog.js` and detailed info from `data/movie-db.js`.
- **Live Search:** Fast client-side search filtering that highlights matching titles and dims non-matches in real-time.
- **Embedded Player Page:** Integrated player (`player.html`) with support for YouTube streams, volume presets, and shortcut navigation.
- **Theme & Accent Customization:** Full customization settings for Dark Mode, Light Mode, System theme defaults, and accent color styles.
- **Profile Customization:** Guest profile personalization using username settings and custom emoji selection.
- **Responsive Layout:** Responsive flexbox/grid layout optimized for both desktop and mobile viewports.
- **Safe Fallbacks:** Dynamic image fallback system that displays placeholder graphics if media posters or banners fail to load.

## Project Structure

- `Index.html` - Loading/Splash screen redirecting to home.
- `home.html` - Core dashboard browsing interface.
- `player.html` / `player.js` / `player.css` - Media player integration and interface.
- `settings.html` / `settings.js` / `settings.css` - Preferences/Themes setup.
- `data/catalog.js` - central list of titles.
- `data/movie-db.js` - title descriptions and ratings.
- `assets/fallback/` - backup vector graphics.

## How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/Vrajpatel101006/Stream_X.git
   ```
2. Open `Index.html` directly in any web browser, or serve it using a local static HTTP server (e.g., Live Server in VS Code, `npx serve`, or Python's `http.server`).
