# Literasi Ceria — Games Only

This folder contains a standalone browser version of the educational games found in the original Flutter app.

## Included games
- **Taman Huruf** — identify letters and match them with illustrated objects.
- **Petualangan Angka** — match a target number with a group containing that many objects.

## Run
Open `index.html` in a browser, or publish the contents of this folder with GitHub Pages.

## Notes
- This version is independent of the original Strapi backend: no login, student profiles, dashboards, reports, or database are included.
- Questions and illustrations are bundled in `game.js` so the games can run without a server API.
- Speech uses the browser's Indonesian text-to-speech voice when available. The actual voice depends on the device/browser and installed voices. Sound effects are generated locally.
- The original Flutter source and backend are left unchanged.
- This is an initial standalone adaptation of the two game modules present in the repository; it does not claim to include additional game modules that were not found in the source tree.
