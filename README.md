# Priya Singh Portfolio — Fixed Complete Asset Pack

## Important: use the complete package

The HTML expects the `assets/` folder to remain beside it. Do not move the HTML out of the folder or open an HTML-only copy without its assets.

## Run locally

1. Extract this ZIP.
2. Open the extracted `Priya-Portfolio-Full-Assets` folder.
3. Run `python -m http.server 8080` from that folder.
4. Open `http://localhost:8080/Priya-Singh-Portfolio.html`.

A network connection is required for Three.js, GSAP, Lenis and web fonts loaded from CDNs. If a CDN/module or WebGL fails, the page now dismisses the loading screen and displays a readable, scrollable static fallback instead of remaining blank.

## v3.3 (current)

`Priya-Singh-Portfolio.html` is now v3.3. Its images, which the original v3.3 file embedded as base64, were extracted into `assets/v3/` (46 files) and are loaded by relative path, so serve the folder over HTTP as described above. The previous version is kept as `Priya-Singh-Portfolio.v2-backup.html`; it still uses the original assets listed below.

## Included assets (v2)

- Whole pear and two sliced halves.
- Dewy leaf, blossom cluster and orchard branch cutouts.
- Soft/warm transparent cloud sprites.
- Hero dusk, orchard path, sky/cloud and contact dusk scene plates.
- Cream marble, natural bark, plum velvet and velvet relief maps.
- Pear skin microtexture.

The constellation, camera path, HUD and scroll transitions remain procedural Three.js/GSAP elements.

## Standalone HTML

`Priya-Singh-Portfolio-Standalone.html` is also provided separately in the parent download directory. It embeds the image assets directly into the HTML, so there are no relative image paths to break. The animated mode still uses CDN libraries; the static fallback works without them.
