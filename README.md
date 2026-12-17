# Accessible Map Library

A no-build static web app for accessible place-location practice. It includes world countries, U.S. states, and continent-focused maps for Africa, Antarctica, Asia, Europe, North America, Oceania, and South America. It uses browser speech synthesis, generated audio feedback, and high-contrast SVG maps.

## Run locally

Open `dist/index.html` through a static web server (for example, `npx serve dist`). The map geometry is bundled with the app, including the U.S. states topology stored under `dist/vendor/`.

## Deploy

For GitHub Pages, select **Settings → Pages → Deploy from a branch**, then choose **main** and **/docs**. The `docs/` directory contains the ready-to-publish static copy of `dist/` for branch-based Pages hosting.

When updating the app, copy the current contents of `dist/` into `docs/` before pushing so GitHub Pages receives the same version.

For Heroku, use any static-site buildpack and set the published directory to `dist`.
