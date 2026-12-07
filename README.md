# Chimney Check

A small, playful, single-page app that estimates the carbon dioxide equivalent (CO2e) of Santa's visit to a home, before and after the improvements in the 2026 Santa Goes Green story. Just for fun.

- `index.html` is the whole app (HTML, CSS, JavaScript).
- `data/countries-110m.topo.json` holds simplified country outlines (Natural Earth via the world-atlas package, public domain) for the globe.
- No backend, accounts, cookies or analytics. Location stays in the browser.
- Address search sends typed text to Photon (OpenStreetMap data). Map tiles come from OpenStreetMap. Leaflet loads from unpkg.

All constants are in the `CONFIG` object at the top of the script in `index.html`. The self-check in the browser console should read: "Chimney Check self-check: all 6 cases pass".
