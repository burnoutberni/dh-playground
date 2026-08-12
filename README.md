# EveryCal Vienna - Spatial Discovery

EveryCal Vienna - Spatial Discovery is a mobile-first research prototype for decentralized event discovery through spatial, cartographic interfaces.

This prototype was created for the course `26VT - 4ME503 - Interactive Technologies for Digital Humanities - 7,5 hp - Växjö - 50%`, assignment 3.

Author: Bernhard Hayden

License: GNU Affero General Public License v3.0 or later (`AGPL-3.0-or-later`). See `LICENSE`.

## Prototype Scope

The project explores how grassroots events can be surfaced through a high-contrast urban map interface, with mock Vienna event data representing pedestrian, cycling, and cultural/community groups.

Features include:

- Leaflet-based dark cartographic interface using CartoDB Dark Matter tiles.
- Mobile-first floating controls for outdoor map use.
- Category filters for event discovery.
- Slide-up event detail card with landmark-oriented descriptions.
- Mock `.ics` calendar download flow.
- Browser geolocation with graceful fallback to central Vienna.

## GitHub Pages

This is a static single-file web prototype. No build step is required.

To serve it via GitHub Pages:

1. Push this repository to GitHub.
2. Open the repository settings on GitHub.
3. Go to `Pages`.
4. Set the source to `Deploy from a branch`.
5. Select the branch containing `index.html`, usually `main`.
6. Select the repository root folder `/`.
7. Save the configuration.

GitHub Pages will serve `index.html` as the site entry point.

## Local Preview

Open `index.html` directly in a browser, or run a small local static server from this directory:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

Geolocation is generally available only on secure origins such as `https://` or on `localhost`.

## Third-Party Libraries

The prototype loads these libraries from public CDNs:

- Leaflet.js
- Tailwind CSS
- Font Awesome
- CartoDB Dark Matter map tiles

Map data and tile attribution are displayed in the map attribution control.
