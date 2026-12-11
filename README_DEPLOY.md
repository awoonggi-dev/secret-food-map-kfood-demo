# Secret Food Map — K-Food Seoul Demo v2

A standalone static, read-only public demo. Upload **index.html** and **places.json** at your GitHub repository root; Vercel preset **Other**, no build command, no environment variables.

## What changed
- Interactive map with individual restaurant pins, sidebar cards, and detailed price/menu panels.
- Four coordinates decoded from complete Google Maps Plus Codes in the original links (not guessed). One remaining restaurant uses public OpenStreetMap address geocoding at page load and will not show a pin if geocoding fails. Use the **Open exact Google Maps place** button for authoritative business selection.
- Data is sourced from your five-row Excel. Source ranges and menus are provided by the user and are not live menu prices.
- The demo uses Leaflet + OpenStreetMap tiles (no Google Maps/Firebase API keys). The purchased product is a separate Google Maps + Firebase self-hosted template.
- No login, edit, deletion, personal data, or private sites.

## Updating deployed site
In GitHub repository `awoonggi-dev/secret-food-map-kfood-demo`, use Add file → Upload files to replace **index.html** and **places.json**, commit to the `main` branch. Vercel's linked deployment should update automatically. Do not create another Vercel project.

## Data accuracy
Original source provides 5 Google Maps links and names, categories, menus, broad KRW price ranges. Actual place menu prices/hours may change. Jongno Suwonseong address in the provided list is 3 Donui-dong; please verify for business-address consistency.
