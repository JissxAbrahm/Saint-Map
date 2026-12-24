<p align="center">
  <img src="saint.svg" alt="pulsefetch: live system stats for your terminal" width="100%">
</p>


# Saint-Map
saints all over the world
# Saint Map

An interactive, single-file web application for exploring Christian saints across modern countries, historical regions, and special categories on a rotating 3D orthographic globe.

## Features

* **Rotating 3D Globe:** Built with D3.js (`d3.geoOrthographic`) and TopoJSON (`world-atlas`), featuring hover tooltips, country border highlights, drag-to-rotate, scroll-to-zoom, auto-rotation toggle, and view reset.
* **Light & Geometric Backdrop:** Crisp white canvas accented by slowly drifting compass rings and connected geometric nodes.
* **Cloud Fly-Through & 3D Perspective Corridor:** Clicking a highlighted region or category triggers a cloud transition into a sky-and-land perspective gallery where saints appear as alternating left/right cards as you scroll, swipe, or use arrow keys.
* **Saint Detail Modal & Extra Notes:** Selecting any card opens a focused portrait modal with feast days, roles, origin notes, historical/devotional notes, and dynamic Wikipedia summary portrait lookups (with SVG halo fallbacks).
* **Search, Filters & Bookmarks:** Global live search across saints, regions, and notes; era and sub-region filters inside the sliding drawer; and `localStorage`-backed **Saved Saints** bookmarks.
* **Featured Saint Card:** Highlights a rotating featured saint with a quick jump to their details and a dismiss button.

## Project Structure

* `sanctum_atlas.html` — Self-contained application containing HTML, CSS, Tailwind styling, saint datasets, and client-side JavaScript.

## Running Locally & On Mobile

Because the app fetches external TopoJSON borders and optional Wikipedia portraits, serve it over HTTP rather than relying on restricted file viewers:

1. **GitHub Pages (Recommended for mobile sharing):**
   * Upload `sanctum_atlas.html` (or rename it to `index.html`) to a repository.
   * Enable **Settings → Pages** and open the published URL on your phone.
2. **Local HTTP Server (Same Wi-Fi):**
   * Run `python -m http.server 8000` in the project directory.
   * Open `http://<your-computer-ip>:8000/sanctum_atlas.html` on desktop or mobile.

## Customizing the Dataset

* Edit `RAW_CATEGORIES` in `sanctum_atlas.html` to add saints, feast days, eras, or origin notes.
* Update `COUNTRY_META` to map ISO numeric country codes to display names and camera coordinates.
* Adjust `EXTRA_SAINT_NOTES` to add custom historical or devotional commentary for specific figures.
