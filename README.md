# GraceOnlyEstates — Map Prototype

This repository is a lightweight front-end prototype for the GraceOnlyEstates interactive map. It demonstrates:
- MapLibre GL JS map with OpenStreetMap tiles as the basemap
- Sample GeoJSON of plots (10 features)
- Click a plot to view details and open a simple booking form (client-side demo)
- Admin toggle shows bookings stored in browser localStorage

This is an MVP UI scaffold only — no backend, no payments, no authentication yet. It's designed so the next step is wiring Supabase/Stripe and server webhooks.

## How to run (locally)

Prerequisites:
- Node.js 18+ and npm

Steps:
1. Install:
   npm install

2. Run dev server:
   npm run dev

3. Open http://localhost:5173 in your browser.

## What is included
- src/ — React app using MapLibre GL
- public/data/plots.geojson — sample plot polygons
- Simple booking flow that stores bookings in localStorage for demo purposes
- Admin view toggle to inspect created bookings

## Next steps you can ask me to do:
- Wire Supabase (Auth + Postgres + Storage) for persistent bookings and user accounts
- Add Stripe Checkout / PaymentIntents integration and backend webhook handler
- Import your real GeoJSON (exported from QGIS) and switch to a PostGIS table
- Add scanned map raster overlay and a toggle to show/hide it
- Create a GitHub repo and push these files, or I can generate a zip of the project content for you

## Notes
- OSM tile usage for demos is fine; for production choose a tile provider or host tiles yourself.
- Bookings are demo-only in localStorage; they will not sync between devices.

Enjoy — tell me which next compartment you'd like (backend wiring, Stripe integration, scanned raster overlay, or push to GitHub).