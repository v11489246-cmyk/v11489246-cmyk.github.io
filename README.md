# Aperture Revolution

Play in the browser: https://v11489246-cmyk.github.io/

This site hosts the web app version of Aperture Revolution, a first-person portal puzzle game
(329 chambers, online co-op, VR). It is also what the Quest app opens.

- `index.html`: the whole game in one file
- `manifest.webmanifest`, `sw.js`, `icon-*.png`: installable web app with offline play
- `.well-known/assetlinks.json`: lets the Quest app open this site without a browser bar
- `.nojekyll`: serve the files as they are

The files are generated from the game's source repository (`npm run build:single`, then
`node tools/make-webapp.mjs`). Replace them with a fresh build to update the game.
