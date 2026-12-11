# Secret Food Map — Seoul K-Food Public Demo

## Contents
- `index.html` — complete static website; no build step and no keys required.
- `places.json` — English translation of the five restaurants supplied in the workbook.
- `GUMROAD_DEMO_TEXT.txt` — sales-page copy and link placeholder.

## Deploy with GitHub + Vercel
1. Create a **new** public GitHub repository `secret-food-map-kfood-demo`. Do not modify your existing personal app repo.
2. Unzip the download and upload `index.html` and the other files to the root of the repository (not the ZIP itself).
3. On Vercel, Add New > Project, import the new repo, choose Framework Preset `Other`, leave build command empty, and Deploy.
4. Open the newly assigned `.vercel.app` URL on desktop and mobile. Check that the Google Maps iframe appears and that clicking a food spot changes the selected location.
5. Paste your Vercel URL into the Gumroad product description and test the link in a private/incognito browser.

## Map display and accuracy
- The preview uses **Google Maps query embeds** (selected restaurant only), and the supplied original Google Maps URL for its "Open Maps" link. This avoids falsely positioning markers with guessed coordinates.
- Some browsers, networks, or privacy add-ons block embedded Google Maps. "Open Maps" still leads to the supplied Google Maps listing.
- This demo intentionally does NOT show five simultaneous geolocated pins because source data contains no verified coordinates.
- Store/price details come from the supplied workbook; confirm them independently before making live claims.
- This preview has no login or Firebase connection, and supports no editing. **Share link is public, not password-gated.**
- This demo is a simplified promotional preview, not a pixel-identical reproduction of the paid Google Maps + Firebase source template.

## Editing place data
The `places.json` file is a human-readable backup for the 5 entries. To update the live webpage, replace the inline `const places=` array in `index.html` with matching JSON. Do not add personal keys or data.
