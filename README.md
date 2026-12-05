# World Map Learner

A no-build static web app for accessible country-location practice. It uses browser speech synthesis, generated audio feedback, and a high-contrast SVG world map.

## Run locally

Open `dist/index.html` through a static web server (for example, `npx serve dist`). All map geometry is bundled with the app, so it works without runtime data requests.

## Deploy

For GitHub Pages, select **Settings → Pages → Deploy from a branch**, then choose **main** and **/docs**. The `docs/` directory contains the ready-to-publish static copy of `dist/` for branch-based Pages hosting.

When updating the app, copy the current contents of `dist/` into `docs/` before pushing so GitHub Pages receives the same version.

For Heroku, use any static-site buildpack and set the published directory to `dist`.
