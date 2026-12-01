# Fishing Simulator Engine — Build 0.1.2

A mobile-responsive static prototype of the Fishing Simulator Venue & Peg Interpreter.

## Included files
- `index.html`: app entry point
- `css/style.css`: responsive styling
- `js/engine.js`: image rendering, polygon overlays, data validation, location query and depth IDW interpolation
- `data/venue.json`: supplied venue export
- `data/peg.json`: supplied peg export (includes embedded JPEG image)

## Run on GitHub Pages
1. Upload **all files and folders in this package** to the root of your GitHub repository. Keep the folder structure intact.
2. In GitHub repository Settings → Pages, choose **Deploy from a branch**, branch `main`, folder `/ (root)` and save.
3. Open the Pages website after deployment finishes.
4. Tap **Load included test data**.
5. Tap/click locations on the peg image to inspect the environment and depth estimate.

## Local use
Because the bundled JSON files are loaded via `fetch`, open through a local web server rather than directly as a `file://` page.

## Prototype limitations
- Depth interpolation uses basic inverse-distance weighting (power 2), and has not yet been calibrated or validated.
- Environmental polygons are displayed and queried, but no fish movement or bite simulation is implemented.
- Raw exported depth points are preserved.
- Venue and peg are rejected if their `venue_id` values do not match.
