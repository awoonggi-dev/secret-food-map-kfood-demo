# Secret Food Map — K-Food Seoul Demo v4

This version completely removes Leaflet and its external CSS/JS dependencies to avoid the broken map layout in v2/v3. It uses a small, self-contained map renderer and OSM map tile images. No Firebase, API key or build is required.

Upload `index.html` and `places.json` to the root of the existing GitHub repository; commit changes. Vercel will deploy automatically. Hard-refresh with Ctrl+Shift+R after deployment.

Four original venue links include Plus Codes from which coordinates were decoded. One (Doenjang gwa Yesul) has no verified coordinate and is deliberately not pinned; use its Google Maps place link. Menu/prices are from the user input and might change. The public demo is read-only and is not access-controlled.
